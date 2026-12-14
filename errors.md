---
description: "Most Orbs dSPOT errors come from partner and chain configuration, wallet steps, or a lost submit response, and each one has a safe recovery that never signs or spends twice."
---

# Errors and troubleshooting

Orbs dSPOT errors fall into three groups: configuration (wrong partner, chain or address), wallet steps (rejected or reverted), and uncertain outcomes (a submit or cancel you did not see finish). For the last group, reconcile with history before retrying.

## dSPOT orders: symptom, cause, fix

| Symptom | Cause | Fix |
| --- | --- | --- |
| `/config` fails, or signing is blocked | Partner not enabled on this chain, or invalid configuration | Show the configuration problem and keep submission disabled. Do not switch to another chain. |
| Config rejected by the helper | Zero or missing RePermit, spender, reactor, executor or adapter; spender differs from reactor; domain or witness chain ID differs from the connected chain | Fetch a fresh template for the active chain and preserve its domain and types unchanged. |
| Submit stays disabled | Missing balance, price or quote, or invalid strategy values | Name the missing or invalid input. Check `minTradeSizeUsd` is a finite positive number and each fill meets it; when the form is not ready, read `form.notReadyReason` (for example `awaiting-quote` or `missing-usd-value`). |
| TWAP rejected before signing | `totalInputAmount` is not `srcAmountPerFill × totalTrades`, freshness is not below the epoch, or the deadline is too short for the schedule | Recalculate with integer division, use `freshness < epoch` and a deadline that fits every fill. |
| User rejected a wallet prompt | Wrap, approval or signature declined | Stop that attempt, keep the form values, and let the user retry explicitly. |
| Wrap or approval reverted | Onchain transaction failed | Stop before signing, name the failed transaction, and read balance and allowance again on retry. |
| Account or chain changed mid flow | Context no longer matches the prepared order | Throw the attempt away and prepare it again. Never reuse its signature. |
| Submit timed out or the response was lost | Acceptance unknown | Check recent history for the same account, chain and order before a new attempt. Do not sign a new nonce automatically. |
| Order accepted but no fills | Conditions not met yet (trigger, limit, start, epoch) | Show the real `pending` or `eligible` state and its conditions. Do not promise an execution time. |
| Cancel receipt succeeded, history unchanged | Indexing lag | Keep the transaction hash, show "refreshing", and retry reads. Do not send another cancel. |
| Cancel did nothing | Order Sink `hash` used instead of `metadata.repermitDigest`, or sent from another address | Call `cancel([metadata.repermitDigest])` on RePermit from the signing address. |

## SDK error codes

Core `SpotError` classifies preparation, protocol, submission and lookup failures:

- `PRICE_LOOKUP_FAILED`: network or HTTP failure while reading a USD price. `INVALID_RESPONSE`: the price service answered with invalid data. A failed price never becomes $0.
- `INVALID_ARGUMENT`: invalid input, for example an invalid slippage value.
- `QUOTE_MINIMUM_DECREASED`: a refreshed quote's protected minimum fell below the reviewed one. Ask the user to review again.

The React SDK reports its own wrapping and approval failures as `WalletInteractionError` with the codes `WRAP_FAILED`, `APPROVAL_FAILED` or `INSUFFICIENT_ALLOWANCE`. Wallet library rejections keep their original error values.

## Swap Aggregator quote errors

- **`"not supported"` or `"tns"`**: the pair or token is unsupported. Stop automatic retries until the inputs change.
- **`"ldv"`**: the input value is below the supported threshold. Stop polling until the amount changes.
- **`"no liquidity"`**: no solver filled this request. Let a later quote cycle or new inputs try again.
- **`"timeout"`** or another error: retry up to 2 times, then let your DEX route continue. Never treat a quote with `error` set as executable.

If a swap fails after wrap or approval, say those may have succeeded and offer a retry with a fresh quote.

## Agent relay

After an ambiguous relay failure such as a timeout or `5xx`, reuse the exact populated typed data and signature for any retry. Do not rebuild the order from fresh balances or prices until you know whether the first submit created an order.

## dPERPS HTTP errors

The Perps API returns JSON such as `{ "error": "...", "code": "INVALID_TIMESTAMP" }`. Representative codes include `INVALID_REQUEST`, `INVALID_SIGNATURE` (401), `INSUFFICIENT_MARGIN`, `ORDER_NOT_FOUND` (404), `DUPLICATE_ORDER` (409), `PRICE_CONFLICT` and `UNSUPPORTED_SYMBOL` (400), `REQUEST_IN_PROGRESS`, `REQUEST_ALREADY_FAILED` and `REQUEST_ID_REUSED` (409), `ORDER_OUTCOME_UNKNOWN` (503) and `RATE_LIMITED` (429, respect `Retry-After`). Retrying with the same `requestId` never places a second order; look up the `requestId` of an uncertain mutation before a new intent. Full table: [Reliability](dperps/api/reliability.md).

Still stuck? See [Get help](help.md) or open an issue at [github.com/orbs-network/spot/issues](https://github.com/orbs-network/spot/issues).
