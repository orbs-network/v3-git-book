---
description: "An Orbs dPERPS Perps API integration is ready when it records every signed request, reconciles uncertain outcomes without blind retries and passes the acceptance checklist."
---

# Reliability and acceptance

A timeout can hide an accepted order or a mined deposit. These are the rules for recording, retrying and reconciling Perps API calls, plus the scenarios to pass before going live.

## Keep a submission record

Before submitting a mutation, persist your unique `requestId` (where accepted), partner chain key, account address, exact JSON payload, signature, signed timestamp, intended action and any order ID it affects; then submission time, HTTP result and returned order or withdrawal ID. For deposits, persist the transaction hash, account and token amount. A client timeout cancels neither an HTTP operation nor a blockchain transaction. Serialize conflicting actions on the same symbol or order and coordinate session rotation across workers: an order can fill while its cancel or replacement is in flight.

## Request IDs and retries

`requestId` is a correlation field; use a new ID per intent. For **order placement** it is also an idempotency key per partner chain: replay compares the economic intent (user, symbol, side, type, quantity, prices, flags, time in force, attached legs and replaced order), not the timestamp or signature, so the same order under the same `requestId`, even re-signed, never places twice. A new `requestId` is a new intent and can place a new order. Cancels and withdrawals keep separate rules: no order style replay, so a new signature or timestamp can create a new action; reconcile with the lookup and current state before any resend.

| Answer to a reused order `requestId` | Meaning and action |
|---|---|
| `201` with `"replayed": true` | Already accepted; original `orderId` returned. Read fills and open orders for state |
| `409 REQUEST_IN_PROGRESS` or `503 ORDER_OUTCOME_UNKNOWN` | The order may exist. Reconcile, and retry only with the same `requestId` |
| `409 REQUEST_ALREADY_FAILED` | Definitely failed; a corrected order may use a new `requestId` and signature |
| `409 REQUEST_ID_REUSED` | ID belongs to a different order; use a unique ID per order |

{% stepper %}
{% step %}
### Look up the original request

Query `GET /api/v1/user/{address}/request/{requestId}` with the original partner chain key ([field reference](account.md#request-lookup)).
{% endstep %}
{% step %}
### Cross check current state

Compare current orders, positions, pending withdrawals and histories.
{% endstep %}
{% step %}
### Recorded success: keep tracking

Keep tracking the original action; never resubmit it as a new intent.
{% endstep %}
{% step %}
### Definitive rejection: decide

If a rejection is recorded and state confirms no successful original action, decide whether a corrected new intent fits.
{% endstep %}
{% step %}
### Not found: wait and reconcile

A JSON not found `404` may mean the record is not visible yet; keep reconciling.
{% endstep %}
{% step %}
### Still uncertain: stop

Stop automatic resubmission and contact onboarding support with the correlation identifiers.
{% endstep %}
{% endstepper %}

- The lookup keeps a successful admission over later rejected attempts; it is not a full retry log.
- WebSocket `FILL.fillId` equals the REST trade `id`; deduplicate by it. Distinct partial fills have distinct IDs.
- Login and leverage bodies take no `requestId`; confirm via the login response and account leverage, never an invented ID field.
- Deposits: inspect the original receipt before sending another. Withdrawals: check acceptance and payout lifecycle; cooldown is no reason to create a new request.

## HTTP errors

{% code title="Error shape" %}
```json
{
  "error": "timestamp is invalid or expired",
  "code": "INVALID_TIMESTAMP"
}
```
{% endcode %}

`details` may also appear. A missing request lookup returns `{"error":"request not found","requestId":"YOUR_REQUEST_ID"}` with no `code`; a plain text `404` means check the URL or endpoint. Proxies and network failures can return non JSON bodies, so handle status and raw body safely.

| Status / representative code | Client action |
|---|---|
| `400 INVALID_REQUEST`, `INVALID_QUANTITY`, `INVALID_PRICE`, `INVALID_STOP_PRICE` | Fix shape, numeric encoding or value; re-sign changed signed values |
| `400 PRICE_CONFLICT` | A nonzero legacy price and its decimal companion disagree; send one representation and sign that exact price |
| `400 UNSUPPORTED_SYMBOL` | Not on your lane; use only `GET /api/v1/markets` symbols, do not retry |
| `400 INVALID_TIMESTAMP`, `TIMESTAMP_EXPIRED` | Check signing clock and delay; resolve the original submission first |
| `400 INVALID_PARTNER_CHAIN_KEY` | Verify routing and onboarding values; never fall back to another context |
| `401 INVALID_SIGNATURE` | Check signer role, domain, partner hash, fields and price scaling (may appear as a validation error) |
| `400 INSUFFICIENT_BALANCE`, `INSUFFICIENT_MARGIN` or action specific rejection | Refresh balances and risk; reduce or change the action |
| `404 USER_NOT_FOUND`, `ORDER_NOT_FOUND` | Check context, address, ID; reconcile fills and cancels before assuming no order |
| `404` from request lookup | No record at this read; follow the steps above |
| `400 INVALID_PAGINATION` | Correct the offset; do not retry the same page |
| `409 DUPLICATE_ORDER` | Reconcile the existing intent; do not blindly change the request ID |
| `413` or body size error | Keep JSON bodies at or below 64 KiB and within schema; never batch orders into one |
| `429 RATE_LIMITED` | Respect `Retry-After` if present, reduce concurrency, back off |
| `502`, `503`, other `5xx`, or timeout | Back off on reads; reconcile mutations before any retry |

Codes are representative, not a fixed enum: log unknown ones. `accountingStatus="UNAVAILABLE"` and `withdrawal.status="LINK_UNAVAILABLE"` are [accounting and lifecycle uncertainties](account.md#unavailable-accounting-or-lifecycle-details), never a reason to resubmit.

## Throughput, polling and pagination

Stay within your assigned request rate budget, obtained before launch. Share public market subscriptions across workers, use account streams for change notifications and reconcile with periodic REST reads instead of polling every history route. Retry reads with bounded exponential backoff and jitter, staggered across workers after a reconnect. Never let a generic HTTP retry policy change a mutation's timestamp, request ID or signature.

History uses `limit` and `offset` with a 10,000 offset ceiling, as in [History endpoints and pagination](account.md#history-endpoints-and-pagination); reread overlapping recent pages. The provided UI's browsing and CSV exports also cover only 10,000 recent rows, so keep your own reconciled records for complete history and label partial imports incomplete. Count each accepted deposit or withdrawal once; release metadata and funding rate quotes are not account charges.

## Integration acceptance checklist

Run read only checks against `global:42161` first, then funded acceptance once funding, limits and origin allowlisting are confirmed ([Deployment readiness](connection.md#deployment-readiness)). Global uses real USDC on Arbitrum One; no partner test lane is documented, so agree the acceptance plan with the Orbs team.

| Scenario | Expected verification |
|---|---|
| Configuration | Routing, RPC chain, deposit and verifying contracts, collateral match onboarding |
| Unit conversion | Arbitrum USDC uses six native decimals and `1e6` REST balances; legacy order HTTP prices `1e6`, exact `...Decimal` fields plain decimals, signed prices `1e18` |
| Session registration and renewal | Login works; trading and private streams use the session; after renewal workers reconnect and re-sign |
| Deposit | Receipts succeed; credit visible before trading |
| Market and limit orders | Position and fills match execution, fee and size parsed; limit shows pending, then fill updates account |
| Cancellation | Order disappears or is cancelled; fill and cancel race reconciled |
| Partial and full close | Correct side and reduce only shrink the position; full close leaves none after refresh |
| Standalone TP or SL, entry bracket | Protection changes the position only on execution; bracket shows entry and attached orders correctly linked |
| TP or SL replacement | Old and new orders reconciled without assuming the same ID |
| Leverage change | Read after write shows the permitted leverage; a rejection never shows as success |
| Public and private streams | Snapshot and updates merge without zero fill; after reconnect, account and history reconciled with no double counting |
| Submission timeout | Client polls the original request and state instead of duplicating exposure |
| History boundary | Client stops at pagination bounds and discloses incomplete older history |
| Funding | Market rate display kept separate from signed recorded amounts |
| Withdrawal | Payout plus fee counted once; eligibility, release and wallet transfer distinguished |
| Fee only maximum | If in your test plan, a tiny balance drain is recognized as no wallet payout |

If you add another deployment, verify eighteen decimal token conversion separately.

## Support handoff

For an unresolved operation, send the partner chain key, account address, request ID, order or withdrawal ID if known, timestamps, HTTP status and code, any transaction hash, and the expected versus current account and history result. Never include signing credentials.
