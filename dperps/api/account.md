---
description: "The Orbs dPERPS Perps API exposes one account snapshot, a portfolio summary, a risk preview and paginated histories of fills, funding, orders and transactions for each trading account."
---

# Account and history

All account endpoints are reads under `/api/v1/user/<ACCOUNT_ADDRESS>`, routed with `X-Partner-Chain-Key` (Global: `global:42161` on `https://perps-api.orbs.network`). Each account has one net position per symbol, shared by all your backend processes, with no subaccount selector. Reading a risk estimate or allowed amount reserves no capacity.

## Units and conventions

Financial values are integer strings: **`1e6`** per collateral or quote unit (balances, margin, fees, funding, PnL, payouts, volume, notional); **`1e8`** per base unit (position and fill quantities); **`1e18`** per quote unit (account, order and fill prices); **basis points** (10,000 = 100%) for `...Bps` rates and `lockedMMR`; **Unix milliseconds** for timestamps unless noted.

Keep financial strings and identifiers lossless. A missing monetary field is unknown, not zero. PnL and funding can be negative. Onchain token decimals differ: see [Deposits and withdrawals](deposits-withdrawals.md#two-separate-units).

## Current account and portfolio

### Current account

`GET /api/v1/user/<ACCOUNT_ADDRESS>` returns, for a funded account with no open exposure:

{% code title="Response" %}
```json
{
  "user": {
    "address": "<ACCOUNT_ADDRESS>",
    "balance": "1000000000",
    "nonce": 0,
    "feeTier": 0
  },
  "positions": [],
  "pendingOrders": [],
  "pendingWithdrawals": [],
  "availableBalance": "1000000000",
  "marginUsed": "0",
  "maintenanceMargin": "0",
  "marginBalance": "1000000000",
  "unrealizedPnl": "0",
  "leveragePreferences": {}
}
```
{% endcode %}

| Field | Meaning |
|---|---|
| `user.address`, `user.balance` | Account identity and trading account collateral (not wallet balance) |
| `user.nonce` | Metadata; does not replace timestamp and signing rules |
| `user.feeTier` | Current fee tier identifier, when included |
| `positions` | Current positions, below |
| `pendingOrders` | Open and dormant orders, fields as in [Trading](trading.md#order-response-and-cancellation); may carry display only `executionStatus` and `lastRefusal` ([why](trading.md#why-a-pending-order-is-not-executing)) |
| `pendingWithdrawals` | Accepted withdrawals awaiting release: `withdrawalId`, `recipient`, `amount` (`1e6`), `requestedAt`, `availableAt`. Absence does not prove wallet receipt |
| `availableBalance` | Collateral estimate after margin commitments |
| `marginUsed`, `maintenanceMargin` | Initial margin on exposure and pending orders; maintenance requirement |
| `marginBalance`, `unrealizedPnl` | Equity including unrealized PnL; aggregate unrealized PnL |
| `leveragePreferences` | Symbol to integer leverage map |

Each position has `symbol`, signed `quantity` (positive long, negative short), `entryPrice`, optional `markPrice`, `liquidationPrice`, `initialMargin`, `maintenanceMargin`, `allocatedMargin`, `lockedMMR` (bps, when included), signed `accumulatedFunding` and `openTimestamp`. Refresh after submissions and stream reconnects; separate reads are not one atomic snapshot.

### Portfolio summary

`GET /api/v1/user/<ACCOUNT_ADDRESS>/portfolio` returns a current summary (money fields `1e6`).

Fields: `userAddress`, `walletBalance` (trading collateral), `totalEquity` and `perpsEquity` (including unrealized PnL), `availableBalance`, `marginUsed`, `maintenanceMargin`, `unrealizedPnl`, `realizedPnl`, `totalPnl`, `totalDeposits`, `totalWithdrawals` (payouts, not a second release debit), `totalPositionUsdValue`, `volume24h`, `volume14d`, `volume30d`, `volumeAllTime`, `feeTier`, `totalFeeRateBps`, `timestamp` and `source` (opaque; never branch financial logic on it). `totalValue` is a gross display value (collateral + absolute position USD value + unrealized PnL), not equity or withdrawable funds. `totalPnl` may be equity plus withdrawals minus deposits, so need not equal the other two PnL fields summed.

Historical values need complete cash flow, fill and funding coverage, which pagination does not guarantee.

### Risk preview

`GET /api/v1/user/<ACCOUNT_ADDRESS>/risk-preview?symbol=<SYMBOL>` gives estimate inputs, not an approval or quote: `user`, `symbol`, `walletBalance`, `upnlOthers` and `maintenanceMarginOthers` (other symbols), `feeTier`, `feeRateBps`, `aggregateNotional`, `mmBrackets` (each `maxNotional`, `mmrBps`, `cum`, optional `maxLeverage`), optional `existingPosition` (`quantity`, `entryPrice`, `lockedMMR`) and `timestamp`. Fetch allowed leverage separately from [Trading](trading.md#leverage).

## History endpoints and pagination

| Path under `/api/v1/user/<ACCOUNT_ADDRESS>` | Array | Contents |
|---|---|---|
| `/trades` | `trades` | Executed fills: increases, reductions, closes |
| `/funding` | `funding` | Funding cash flow history |
| `/orders/history` | `orders` | Order activity incl. funding entries (not open orders) |
| `/transactions` | `transactions` | Deposit and withdrawal requests, optional withdrawal lifecycle |

Use `?limit=20&offset=0`; each list also returns `total`, `limit` and `offset`. Limits 1 to 100 work; invalid ones fall back to the default 20, so advance by the returned `limit`. Malformed, negative or over 10,000 offsets return `400 INVALID_PAGINATION`.

Records come newest first. Stop when `offset + returnedLimit >= total` or the next offset would pass 10,000; `total` also counts older records these endpoints cannot export. New activity can arrive between pages: deduplicate fills by `id` and mixed activity by `(operationType, id)`.

### Fills

{% code title="GET /api/v1/user/<ACCOUNT_ADDRESS>/trades" %}
```json
{
  "trades": [
    {
      "id": 101,
      "symbol": "<SYMBOL>",
      "side": "BUY",
      "quantity": "1000000",
      "price": "50000000000000000000000",
      "fee": "250000",
      "realizedPnl": "0",
      "isClose": false,
      "timestamp": 1790000000000
    }
  ],
  "total": 1,
  "limit": 20,
  "offset": 0
}
```
{% endcode %}

`id` identifies the history record, not an order; `isClose` marks closing activity. A fill need not be a whole order and carries no order ID, so never join fills to orders by size, price or time.

### Funding charges and credits

`/funding` returns `operationType="FUNDING"` records. `amount` is signed at `1e6`: positive means paid, negative received (`side` `PAY` or `RECEIVE`). So `"250000"` is a 0.25 unit charge and `"-250000"` a 0.25 unit credit; subtract it in a cash flow ledger. Use recorded amounts, not rate times exposure. A missing or zero timestamp is unknown timing. Order history repeats funding records; never count both.

### Activity records

Funding, order history and transactions share: `id`, `operationType` (check first), `requestId`, `userAddress`, `symbol`, `side`, optional `quantity` (`1e8`) and `price` (`1e18`), optional `amount`, `fee`, `realizedPnl` (`1e6`, signed), `status` and `rejectReason`, `timestamp`, opaque `teeSequence` and `stateRoot`, optional `rollupId` (onchain batch reference), optional `extraData`, and the transactions only `withdrawal` object. Count only successful monetary activity; never sum all arrays, as one event can appear in several views.

## Withdrawal lifecycle

A withdrawal adds only its original request record to `transactions`; release attempts add no row, count or timestamp change. For a successful request, count `amount + fee` once. A missing fee is unknown, not a default. A fee only drain can have amount `"0"` and a positive fee. Request flow and cooldown are in [Deposits and withdrawals](deposits-withdrawals.md#track-cooldown-and-final-payout).

{% code title="WITHDRAWAL transaction (optional fields omitted)" %}
```json
{
  "id": 201,
  "operationType": "WITHDRAWAL",
  "requestId": "partner-withdraw-0001",
  "userAddress": "<ACCOUNT_ADDRESS>",
  "amount": "10000000",
  "fee": "1000000",
  "status": "SUCCESS",
  "timestamp": 1790000000000,
  "withdrawal": {
    "status": "RELEASE_ACCEPTED",
    "availableAt": 1790000060000,
    "release": {
      "status": "SUCCESS",
      "teeSequence": 250
    }
  }
}
```
{% endcode %}

| `withdrawal.status` | Meaning |
|---|---|
| `REQUEST_REJECTED` | Rejected; no successful debit |
| `REQUEST_ACCEPTED` | Accepted; no linked successful release yet |
| `RELEASE_FAILED` | Release attempt failed; no debit reversal or refund |
| `RELEASE_ACCEPTED` | Release accepted; onchain payment not yet confirmed |
| `ROLLUP_CONFIRMED` | Signed release has confirmed onchain batch evidence |
| `FEE_ONLY` | Fee only drain, no payout |
| `LINK_UNAVAILABLE` | Evidence cannot establish the lifecycle link |

Also `withdrawalId`, `eventWithdrawalId` (bytes32 onchain ID) and `availableAt` (cooldown end, not receipt time). Identifiers may be absent on older records; that is not failure.

`release` has `status`, `teeSequence` and optional `operationId`, `requestId`, `timestamp`, `rollupId`, `rollupStatus`, `txHash`, `confirmedAt` (milliseconds). Some proof backed releases lack the first three. A confirmed signed release outranks missing history rows and later failed attempts. For payment progress use the release's `rollupId`, not the request's.

## Request lookup

`GET /api/v1/user/<ACCOUNT_ADDRESS>/request/<REQUEST_ID>` (URL encoded) returns one activity record, optional `orderExecution`:

{% code title="Response" %}
```json
{
  "id": 301,
  "operationType": "CREATE_LIMIT_ORDER",
  "requestId": "partner-order-0001",
  "userAddress": "<ACCOUNT_ADDRESS>",
  "symbol": "<SYMBOL>",
  "status": "SUCCESS",
  "timestamp": 1790000000000,
  "orderExecution": {
    "eventOrderId": "<BYTES32_EVENT_ORDER_ID>",
    "latestEvent": "TRADE_FILLED",
    "teeSequence": 350
  }
}
```
{% endcode %}

- `eventOrderId` is the signed event identifier, not the decimal `orderId` used to cancel. `latestEvent` is `ORDER_PLACED`, `TRADE_FILLED`, `ORDER_CANCELLED` or `ORDER_REPLACED`; `TRADE_FILLED` alone does not prove a complete fill. `rollupId` is optional; without evidence `orderExecution` is omitted.
- A replacement ends the old order's history; the new request follows the replacement.
- For withdrawals it reports admission and accounting only; use `/transactions` for release progress.
- A recorded success wins over a later rejected retry with the same ID, else the latest attempt returns. Scope is the same account and partner chain; it is not a payload bound idempotency API.
- Missing record: JSON `404` with `requestId`. Plain text `404`: wrong URL or route. `503`: service unavailable. None authorizes re-signing a mutation; see [Request IDs and retries](reliability.md#request-ids-and-retries).

### Unavailable accounting or lifecycle details

A successful withdrawal with missing or invalid payout or fee values carries `accountingStatus="UNAVAILABLE"`: keep it visible, flag reconciliation incomplete, never substitute zero or a default fee (unlike a recorded `amount="0"` dust drain with a fee). Unavailable lifecycle evidence affects only that withdrawal (`withdrawal.status="LINK_UNAVAILABLE"`). Orders keep their admission result when execution evidence is missing. None of these turn success into rejection or authorize resubmission.

Missing historical amounts and fees may be recovered consistently from retained evidence (transactions, request status, explorer events, rollup detail); an unrecorded fee stays unknown. For charts, reconstruct backwards from a current snapshot only through fully known activity. A liquidation balance reset hides the earlier balance, so show only the known segment and mark incomplete periods.
