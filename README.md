# Card Checkout Reliability: From Checkout Creation to Payment Confirmed or Failed

> **Design doc, working draft.** Last updated 18 December 2026.
> Author: Boluwatife Ojolowo

A design review of a production card-checkout service, written as a design doc (RFC style). It traces how a payment moves from checkout creation to a final state, including provider webhooks, finds where correctness can break, and proposes four changes to fix it.

**About this document.** It is based on a real review. Company, provider and partner names, internal route and table names, and other identifying details have been generalized, and figures are rounded. All diagrams render natively on GitHub (Mermaid).

## Contents

1. [Summary](#1-summary)
2. [Context and scope](#2-context-and-scope)
3. [Current flow](#3-current-flow)
4. [State model](#4-state-model)
5. [Failure modes](#5-failure-modes)
6. [Existing protections and gaps](#6-existing-protections-and-gaps)
7. [Proposed improvements](#7-proposed-improvements)
8. [Open questions and verification checklist](#8-open-questions-and-verification-checklist)
9. [Status and roadmap](#9-status-and-roadmap)

## 1. Summary

The service lets merchants take card payments through payment links, processed by an external payment provider, at about 100,000 transactions a day with evening peaks of around 6 QPS. Tracing the card path showed that its correctness rests on guards that are missing or only partly in place:

- a transition map that is defined but never enforced,
- no timeout or attempt record around the provider call,
- side effects committed in separate steps,
- a webhook check that passes when its secret is unset.

This document proposes four changes in build order: harden webhook authentication (**D**), enforce the state machine (**A**), make processing recoverable with provider status lookup and manual review (**B**), and move side effects into one transaction with an outbox (**C**). Each ships behind a flag, with a shadow or report-only phase that measures the problem before behavior changes. Open items are listed in [section 8](#8-open-questions-and-verification-checklist).

## 2. Context and scope

### Context

A hosted checkout service lets merchants create payment links and collect payments by card at high volume. Customers pay through a hosted page. Payments are processed by an external payment provider, and the service relies on the provider's responses and webhooks to confirm outcomes.

### Who depends on it

Merchants (receiving funds), customers (paying), internal accounting, the support team, and the fraud control and compliance teams.

### Scale

About 100,000 transactions per day, rising to around 300,000 on peak days, concentrated in the evenings. That averages roughly 1 to 4 transactions per second across the day, with evening peaks of around 6 QPS.

### Platform facts that shape the design

- PostgreSQL is the only datastore. There is no cache and no message queue.
- Rate limiting and WebSocket rooms are in memory and in process.
- Production runs 1 to 2 API instances. Cron jobs run on every instance.
- Required environment variables are not validated at startup.
- Payment links expire after 90 minutes for standard deposits and 48 hours for partner deposits.

### In scope

The lifecycle of a card payment, from checkout creation to a final state (paid or failed), including provider webhooks and the handling of expired checkout links.

### Out of scope

Refunds, chargebacks, KYC and fraud control.

### Doc status

Describes the system as it works today, identifies gaps, and proposes changes.

## 3. Current flow

![Current card checkout flow](diagrams/zinpay-coinflow-card-checkout-flow-current.png)

### Step by step

1. **Create link.** The merchant creates a payment. A payment row is written as a separate autocommit write and a link token is returned.
2. **Open link.** The customer's browser fetches the payment details and subscribes to updates over a WebSocket, joining an in-process room named after the token.
3. **Submit payment.** The service reads and validates the payment, and expires it if it is past its expiry time.
4. **Fraud checks.** A device fingerprint lookup and a fraud scoring call. A blocked visitor sets the payment to `failed`.
5. **First write.** The user profile is upserted in its own transaction. Then the payment is saved with the fraud fields while status is still `pending`.
6. **Provider calls.** Get a session key, tokenize the card, then create the card checkout. No client timeout is configured.
7. **Second write.** The payment is saved with the provider payment ID and status `initiated` (or `failed` if no ID came back). The partner notification is fired without waiting. The error path saves nothing.
8. **Webhook.** The provider calls the webhook endpoint. The `Authorization` header is compared to a shared secret. The payment row is locked and updated in one transaction, then the processor allocation is released outside that transaction, and page stock is updated in a separate post-commit transaction. The socket update and the partner notification then fire.
9. **Expiry.** A cron job runs every 5 minutes and expires payments whose status is `pending` and whose expiry time has passed.

## 4. State model

### Statuses

`pending`, `initiated`, `completed`, `failed`, `expired`, `canceled`, `partially_completed`

`canceled` and `partially_completed` are not set on the card path. They are set only by webhook handlers for other processors, so both are out of scope for this document. They matter only because a shared transition guard (Proposal A) would also gate those handlers.

### Intended transitions

The transition map is defined on the payment model. It is never called anywhere in the code, so nothing enforces it.

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> initiated
    pending --> completed
    pending --> failed
    pending --> expired
    pending --> canceled
    pending --> partially_completed
    initiated --> completed
    initiated --> failed
    partially_completed --> completed
    failed --> completed
    failed --> expired
    completed --> [*]
    expired --> [*]
    canceled --> [*]
    note right of canceled : Set only by another processor's handler
    note right of partially_completed : Set only by another processor's handler
```

| From | Allowed to |
|---|---|
| `pending` | `initiated`, `completed`, `failed`, `expired`, `canceled`, `partially_completed` |
| `initiated` | `completed`, `failed` |
| `partially_completed` | `completed` |
| `failed` | `completed`, `expired` |
| `completed` | none (terminal) |
| `expired` | none (terminal) |
| `canceled` | none (terminal) |

### What the webhook writes today

| Webhook event | Status written |
|---|---|
| Settled | `completed` |
| Payment pending review | `initiated` |
| Card payment declined | `failed` |
| Refunded | `failed` |

### Actual transitions today

Grey arrows are legal per the map. Red dashed arrows are illegal moves the webhook handler can perform, because it writes status without checking the map.

```mermaid
flowchart TD
    pending -->|"processDeposit"| initiated
    pending -->|"fraud block, or no provider ID"| failed
    pending -->|"cron or late submit"| expired
    initiated -->|"Settled"| completed
    initiated -->|"Declined"| failed
    failed -->|"Settled"| completed
    failed -->|"late submit"| expired
    expired -.->|"Settled"| completed
    completed -.->|"Pending review, out of order"| initiated
    completed -.->|"Declined or Refunded"| failed
    failed -.->|"Pending review"| initiated
    initiated -.->|"duplicate pending review"| initiated
    failed -.->|"duplicate Declined"| failed

    linkStyle 0,1,2,3,4,5,6 stroke:#8a8a8a,stroke-width:1.5px
    linkStyle 7,8,9,10,11,12 stroke:#d9363e,stroke-width:2px,color:#d9363e
```

### Observations

- The webhook handler can perform six moves the map forbids: `expired` to `completed`, `completed` to `initiated`, `completed` to `failed`, `failed` to `initiated`, and duplicate self-transitions on `initiated` and `failed`.
- `initiated` has no path to expiry. The map allows only `completed` or `failed`, and the cron selects only `pending`, so a payment whose webhook never arrives stays `initiated` forever.
- `failed` to `completed` is allowed. It may be intentional (a decline followed by a successful retry), but it means `failed` is not final, so a merchant could see a failure notification and later a success. **Decision: keep it in the map.**
- `failed` to `expired` is allowed but has no obvious purpose. The late-submit check lazily expires both `pending` and `failed` payments.
- Enforcing the guard would reject the provider's Refunded event on a `completed` payment. Refunds are out of scope, but the handler needs a rule for rejected events: log them, store them, and return 200 so the provider stops retrying.

## 5. Failure modes

Each row is a failure, retry or ordering problem at some point in the flow. **Protected?** records what, if anything, guards against it today.

| # | Scenario | What happens today | Protected? | Severity |
|---|---|---|---|---|
| 1 | Provider call times out | No client timeout. On error nothing is saved, so the row stays `pending` with no provider payment ID, and the customer can resubmit. | No | **High** (possible double charge) |
| 2 | Crash after the provider accepts, before the second write | Same state as row 1: row stays `pending` although the charge may have succeeded. A later webhook can fix it, if one arrives. | Partly (webhook matched by payment ID) | **High** |
| 3 | Settled webhook arrives before the second write commits | The write sets status to `initiated` over the webhook's `completed`. The cron ignores `initiated`, so it stays stuck. | No | **High** (plausible, verify) |
| 4 | Webhook for an `expired` payment | Overwrites to `completed`. The map forbids it, but recording a settled charge may be the right outcome. | No | **High** (rule decided in Proposal A) |
| 5 | Out-of-order webhook (pending review after settled) | `completed` regresses to `initiated`. | No | **High** |
| 6 | Declined or Refunded after `completed` | Overwrites to `failed`. | No | **High** |
| 7 | Webhook never arrives for an `initiated` payment | Stays `initiated` forever. The cron selects only `pending`. | No | **Medium to High** |
| 8 | Duplicate webhook | Re-writes the payment and re-fires the socket broadcast and the partner notification. | Only stock and allocation, via metadata flags | **Medium** |
| 9 | Failure after allocation release, before commit | The release commits outside the transaction, so a retry can release twice. | Partly (flag set too late) | **Medium** |
| 10 | Webhook authentication | Plain `!==` comparison on a shared secret. The secret is not validated at startup, so if it is unset a request with no `Authorization` header passes (confirmed in code). | No | **High** (confirmed) |
| 11 | Partner notification | Fire-and-forget, with a brief in-process retry and then dropped. Lost on a crash, deploy or partner outage, and duplicated on a webhook retry. | No | **Medium** |
| 12 | Two instances running | The cron runs on both, and the socket broadcast reaches only the instance that received the webhook. | No | **Low to Medium** |

**Row 3 should be checked with real data.** Compare the initiated timestamp against the webhook processing time for recent completed payments. Any payment where the webhook came first confirms the bug.

**Row 4 is a design question as well as a bug.** Accounting and support have ruled out automatically completing an expired payment. The rule in Proposal A is to reject the status change, keep the payment `expired`, store the event, and send it to manual review.

## 6. Existing protections and gaps

### What already protects the flow

- `SELECT ... FOR UPDATE` on the payment row in the webhook handler serializes concurrent deliveries for the same payment.
- Metadata flags guard the stock update and the allocation release against repeats.
- A shared-secret `Authorization` check runs before the webhook body is parsed or the database is touched.
- The late-submit check expires `pending` and `failed` payments lazily.
- A transition map is defined on the model, ready to be enforced.

### Main gaps

- No enforcement of the transition map (rows 4, 5, 6).
- No timeout, attempt record or reconciliation around the provider call (rows 1, 2, 3, 7).
- Side effects not committed together and no outbox (rows 8, 9, 11).
- No webhook deduplication (row 8).
- No reconciliation against the provider's records. The provider's status endpoint is not called anywhere.
- Webhook authentication fails open when the secret is unset (row 10).

## 7. Proposed improvements

Four proposals, each with its design, alternatives, rollout and rollback plan, and success metrics. **Build order is D, then A, then B, then C.** D is small and closes a confirmed high-severity gap, B depends on A, and C is largely independent.

### Proposal A: Enforce the state machine

**Problem.** The webhook handler writes status without checking the transition map. This allows six illegal moves (rows 4, 5 and 6): money state can regress from `completed` to `initiated` or `failed`, and an `expired` payment can become `completed` without review.

**Closes rows** 4, 5 and 6, and part of row 8 (duplicate webhooks no longer re-fire notifications). It also limits the damage from row 3, since `completed` can no longer regress.

#### Design

- Add one method on the model, `transitionTo(newStatus)`, that checks the map and returns the outcome: applied, duplicate, or rejected.
- Call it inside the existing `SELECT ... FOR UPDATE` transaction in the webhook handler.
- **Applied:** write the status as today.
- **Duplicate** (target equals current status): do nothing. No socket broadcast and no partner notification.
- **Rejected:** leave the status alone, store the event on the payment record, log a structured warning (payment ID, current status, event, target), increment a counter, and return 200 so the provider stops retrying.
- **Scope of enforcement:** a shared guard would also gate the handlers for other processors. Enforce on the card path first. Shadow mode logs what the guard would do on the other handlers, and they are enabled only after that output has been reviewed.

#### Rules for specific cases

- **Settled on an `expired` payment:** reject the status change and keep the payment `expired`. Store the event, raise an alert, and route it to manual review by support and accounting, who decide the outcome. Because the customer may have been charged, the stored event must never be lost. This keeps `expired` terminal, so the map does not change. Proposal B makes this case rare by not expiring a payment while a provider attempt is in flight.
- **Refunded on a `completed` payment:** no status change. Record the event only. Refund handling is out of scope.
- **Declined or pending review after `completed`:** reject and log as high priority. These indicate out-of-order delivery or a provider anomaly.
- **`failed` to `completed`:** stays allowed (decision recorded).

#### Options considered

| Option | Pros | Cons |
|---|---|---|
| 1. Guard in the webhook service only | Smallest change, easy to test. | Other writers (the submit handler, the cron) stay unguarded. |
| 2. Shared `transitionTo` on the model, used by all writers (**recommended**) | One rule set for every code path, including the post-provider write. | Touches more code, so it needs careful tests. |
| 3. Database-level conditional update (`UPDATE ... WHERE status IN allowed`) | Safe even without locks. | Harder to log reasons, and the rules live in SQL. |

The post-provider write sets the provider payment ID and the initiated timestamp as well as status. If the webhook has already completed the payment, that write must still save the other fields and skip only the status, rather than throw and lose them.

#### Rollout

1. **Tests.** A table-driven test over the full 7 by 7 status matrix, covering every from/to pair.
2. **Shadow mode.** Ship behind a flag that evaluates and logs what would be rejected, with no behavior change. Run it for one to two weeks, including evening peaks.
3. **Review.** Go through the logged cases with accounting and support, and settle any real-world patterns.
4. **Enforce.** Turn enforcement on for the webhook path, then for the submit handler and the cron.

**Rollback.** Turn the flag off. There is no schema change, so behavior returns to today's immediately.

#### Success metrics

- Rejected-transition count per day, by from-status, event and to-status. Shadow mode provides the baseline.
- Zero `completed` payments regressing to another status after enforcement.
- Duplicate partner notifications per day, trending to zero.
- Settled events on `expired` payments per day, each reviewed within one working day.
- Support tickets of the paid-but-shows-failed kind.

### Proposal B: Make processing recoverable

**Problem.** The provider call has no timeout, no record of intent, and no recovery when the outcome is unknown. That causes rows 1, 2, 3 and 7: double-charge risk on resubmission, payments stuck in `pending` or `initiated`, and settlements arriving for payments that were already given up on.

**Closes rows** 1, 2, 3 and 7, and makes the settled-on-expired case from Proposal A rare. **Depends on Proposal A:** every status change made here goes through `transitionTo`.

#### Design

- **Timeout.** Set a timeout on every provider call. Starting value 20 seconds, to be checked against observed p99 latency.
- **Claim the attempt before calling the provider.** Add a nullable `attempt_started_at` column and set it with one conditional update:

  ```sql
  UPDATE payments
  SET attempt_started_at = now()
  WHERE id = :id AND status = 'pending' AND attempt_started_at IS NULL;
  ```

  If no row is updated, another attempt already holds the payment, so reject the resubmission. This closes the double-submit window in row 1.
- **Customer message when blocked.** "Your payment is being verified. Please check back shortly rather than retrying."
- **Respect in-flight attempts.** The expiry cron skips payments whose attempt has started and is unresolved, which prevents the expired-then-settled case.
- **Reconciliation job.** Selects payments stuck after an attempt (starting values: `pending` with an attempt older than 5 minutes, `initiated` older than 10 minutes). For payments that have a provider payment ID it calls the provider's get-payment-by-ID endpoint and applies the result through `transitionTo`. It uses `SELECT ... FOR UPDATE SKIP LOCKED` so two instances never work on the same row.
- **Respect the provider's rate limit.** The API key allows 250 requests per minute across all calls using it, and returns 429 with a `Retry-After` header beyond that. Cap the job at a small fixed share of that budget and back off on 429.
- **Unresolved payments go to review.** If the lookup fails, times out, returns something ambiguous, or the payment has no provider payment ID, wait for the webhook, then flag for manual review and alert once the unresolved window has passed (starting value 60 minutes). An unresolved `initiated` payment is never auto-expired, because it may have been charged.

#### Known limitation

The lookup needs the provider payment ID. If the checkout call times out before returning one (rows 1 and 2), the payment cannot be looked up by ID. Those payments can only be resolved by the webhook, which the provider ties back to our own payment ID, or by manual review. Two things could remove the limitation and should be checked in the provider's documentation: a search or lookup by our own reference, and idempotency support on the checkout call, which would make a retry safe.

#### Reconciliation options considered

| Option | Pros | Cons |
|---|---|---|
| R1. Query the provider and apply the result | Resolves most cases without people. | Needs error handling, rate-limit handling and a clear rule for ambiguous answers. |
| R2. Flag for manual review only | No new integration. | Slow, and adds support workload. |
| R3. Query first, flag if the lookup fails or is ambiguous (**recommended**) | Best coverage. The provider offers a status lookup by ID. | Both paths must be built and tested. Timeouts before a provider ID exists still end in review. Shares the 250 per minute API budget. |

#### Rollout

1. Ship the timeout and the attempt claim behind a flag.
2. **Report-only.** Run the reconciliation job in report-only mode. It lists stuck payments and changes nothing. This sizes the real problem, shows how many lack a provider payment ID, and gives the before number. Tune the starting values from it.
3. Enable auto-apply and the review queue once the report looks sound.
4. Change the cron to respect in-flight attempts.

**Rollback.** Turn the flags off. The only schema change is one additive nullable column, so rollback means ignoring it.

#### Success metrics

- Count of `pending` or `initiated` payments older than the threshold, trending to zero.
- Median time to resolve a stuck payment.
- Resubmissions blocked per day.
- Double-charge incidents, which should be zero.
- Settled-on-expired events per day, falling.
- Share of reconciliations resolved automatically versus sent to manual review.
- Share of stuck payments that had no provider payment ID.

### Proposal C: One transaction for state changes, plus an outbox for side effects

**Problem.** The effects of a payment outcome are spread over several commits. The allocation release commits outside the webhook transaction, so a failure before commit can release twice (row 9). Stock is updated in a separate post-commit transaction. Partner notifications are sent without waiting, retry briefly in the process, and are then dropped, so a crash, a deploy or a partner outage means the merchant is never told (row 11), and a webhook retry can send a duplicate (row 8).

**Closes rows** 8, 9 and 11.

#### Design

- **One transaction for state.** Pass the transaction to the allocation release and to the stock update, so the payment update, the allocation release, the stock update and their metadata flags commit together or not at all. Keep external calls out of the transaction, and confirm the counter decrements are atomic in SQL.
- **Outbox table.** Add `outbox_events` with the payment ID, event type, payload, target app, status (`pending`, `sent`, `failed`), attempt count, next attempt time, last error and timestamps. Insert the row in the same transaction as the status change. A unique constraint on payment ID, event type and resulting status stops a duplicate webhook from queuing a second notification.
- **Delivery worker.** Polls for due events using `SELECT ... FOR UPDATE SKIP LOCKED`, so it is safe on two instances. It sends with a timeout, retries with exponential backoff and jitter, and after the maximum attempts marks the event failed and alerts.
- **At-least-once delivery.** Outbound partner notifications currently send a content type, a client ID and a signature header, and no event ID. Add an event ID header so partners can discard duplicates, keep the existing signature, and confirm with each partner that they tolerate duplicates and ignore extra headers.
- **Replace the fire-and-forget calls** in both the submit handler and the webhook path with outbox inserts.

#### Options considered

| Option | Pros | Cons |
|---|---|---|
| 1. Keep fire-and-forget, add longer retries | Smallest change. | Still lost on a crash or deploy, and retries tie up the process. |
| 2. Outbox table in PostgreSQL with a polling worker (**recommended**) | No new infrastructure. Atomic with the state change. Fits the single-datastore setup and current volume. | Delivery delay of a poll interval. A new table to monitor. |
| 3. Managed message queue (for example SQS) | Higher throughput headroom. | New infrastructure, and it still needs an outbox to be atomic with the database write. More than the current volume of a few payments per second needs. |

#### Rollout

1. **Transaction change.** Pass the transaction to the allocation release and stock update, behind a flag. This is a small code-only change that closes row 9.
2. **Shadow.** Add the outbox table (additive migration) and write outbox rows, with the worker running without sending. Compare against the old path's success logs to measure how many notifications are lost today. This gives the before number.
3. **Cut over.** Turn the worker's sending on, partner by partner, and switch off the old path for each partner as it moves over.
4. **Clean up.** Remove the old fire-and-forget code.

**Rollback.** Use the flags to return to the old path. The outbox table is additive and can stay. Before re-enabling the old path, drain or cancel pending outbox events so partners do not receive duplicates.

#### Success metrics

- Share of payment outcomes that reach the partner, measured against the shadow-mode baseline.
- Outbox depth and the age of the oldest pending event.
- Time from payment outcome to partner notification (median and p99).
- Dead-lettered events per day, each reviewed.
- Duplicate notifications sent by the service, which should be zero.
- Mismatches between processor allocation counters and the payments table, which should be zero.

### Proposal D: Harden webhook authentication

**Problem.** Row 10 is confirmed. The shared secret is not validated at startup: an environment validation library is already a dependency, but only the plain dotenv loader is called. If the variable is unset, a request with no `Authorization` header passes, because `undefined !== undefined` is false. Even when it is set, the check compares a static value with `!==`, which is not timing-safe and does not bind the request body.

**Closes row** 10.

#### Design

- **Fail closed.** Validate required environment variables at startup, using the library already in the project, and refuse to boot without the webhook secret. The handler also rejects the request if the secret is empty.
- **Verify the signature.** The provider documents a signature header of the form `t=<unix seconds>,v1=<hex>`, an HMAC-SHA256 of the timestamp, a dot and the raw body, using the same validation key. Compare with `crypto.timingSafeEqual` and reject timestamps outside a tolerance window. The server already captures the raw body on the webhook route. Confirm the exact format and tolerance in the provider's current documentation before implementing.
- **Transition period.** Accept either a valid signature or the existing header, log which was used, then require the signature.

#### Options considered

| Option | Pros | Cons |
|---|---|---|
| 1. Fix the static header check only (fail closed, timing-safe compare) | Smallest change. | Still a replayable shared value that does not cover the body. |
| 2. Verify the HMAC signature with a timestamp window (**recommended**) | Binds the body and the time. Raw body is already captured. | Needs the raw body to stay byte-exact, and a tolerance to choose. |
| 3. IP allowlist | No code in the handler. | Brittle, and depends on provider addresses that can change. |

#### Rollout

1. Check that the secret is set in every environment, then add startup validation.
2. **Log-only.** Verify the signature on every webhook and log the result, while still accepting the existing header.
3. Require the signature and remove the static header check.

**Rollback.** A flag re-enables the static header check. Startup validation can be reverted in code.

#### Success metrics

- Webhooks rejected per day, by reason.
- Signature failures on legitimate traffic during log-only mode, which should be zero before enforcing.
- Requests accepted without valid authentication, which should be zero.

### Follow-ups, not proposed in this revision

- Cron locking across instances and cross-instance socket broadcast (row 12).

## 8. Open questions and verification checklist

### Open questions

- Does the provider support idempotency keys on the checkout call, or a lookup by our own reference? Either would remove the known limitation in Proposal B.
- Which provider calls count against the 250 requests per minute API budget? The session-key, tokenize and checkout calls may or may not draw from it, and the answer decides how much room the reconciliation job has.
- What does the 6 QPS evening peak count: all requests to the API, payment submissions, or webhook deliveries? It affects the rate-limit and contention estimates.
- Do partners tolerate duplicate deliveries and ignore an extra event ID header?
- Are the starting values in Proposal B acceptable: 20 second timeout, reconcile `pending` after 5 minutes and `initiated` after 10, manual review after 60, and the customer message as written?
- What timestamp tolerance does the provider recommend for signature verification?
- Are the handlers for the other processors still live? They are outside this document's scope but would share the transition guard.

### To verify against code and logs

- **Row 3:** compare the initiated timestamp with webhook processing times on recent completed payments.
- **Row 10:** confirm the webhook secret is set in every environment before adding startup validation.
- **Row 12:** confirm how many instances run in production at peak, and whether webhooks and customer sockets can land on different instances.

## 9. Status and roadmap

- [x] Context and scope
- [x] Current flow traced
- [x] State model (intended and actual)
- [x] Failure-mode table
- [x] Proposals A, B, C and D written
- [x] Summary
- [ ] Verify rows 3 and 10 against code and logs
- [ ] Resolve the open questions in section 8
- [ ] Target-state sequence diagram for Proposals B, C and D
- [ ] Self-review: could a new engineer follow the flow without asking questions? Does every failure mode have a clear today and proposed answer?
- [ ] Share with a teammate or lead and ask where the reasoning is weakest and which failure mode was missed
