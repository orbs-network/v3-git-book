---
description: "On Orbs dPERPS, every order, take profit, stop loss, replacement and close is one signed POST /api/v1/order request against a single account with one net position per symbol."
---

# Trading: orders, TP and SL, brackets

The Perps API trades from one partner owned account with one net position per symbol, not strategy subaccounts: reconcile the shared position before concurrent strategy actions. Sign every request as in [Signing](signing.md).

Paths are relative to your API origin. Replace the `<ACCOUNT_ADDRESS>`, `<SYMBOL>`, `<ORDER_ID>` and signature placeholders; timestamps must be fresh and signatures must cover the exact values sent.

## Precision

Send financial values as integer strings, never through floating point.

| Field | Scale |
|---|---|
| `quantity` | `1e8` per base unit, requests and responses |
| `price`, `stopPrice`, bracket prices (legacy) | `1e6` per quote unit in requests; `1e18` in responses |
| `priceDecimal`, `stopPriceDecimal` (exact, also in bracket legs) | Decimal string, up to 18 places, such as `"0.0000095"`; responses carry matching `...PriceDecimal`. Prefer for fine ticks. |
| `fee` | Not sent; `1e6` per collateral unit in responses |
| `timestamp` | Unix milliseconds |
| `orderId` | Decimal string, kept as a string even if all digits |

Signed `Order` and `BracketOrder` prices (bracket legs included) are `1e18`: parse a decimal field at `1e18`, or multiply a legacy `1e6` field by `1e12`. A nonzero legacy price that disagrees with its decimal companion returns `400 PRICE_CONFLICT`. Example: 0.01 base units is `"1000000"`; a 50,000 limit is `"50000000000"` in a request but `"50000000000000000000000"` in a response, so convert before reusing response prices. Convert a returned `1e18` price to a legacy `1e6` field only when it is exactly representable; otherwise format it as a plain decimal and send it in the matching `...Decimal` field, never rounded to fit.

### Snap prices and quantities to the lane filters

Valid values come from `tickSize`, `stepSize`, `minQty` and `minNotional` in [GET /api/v1/markets](connection.md#verify-public-configuration). Executable limit, stop and bracket prices must be an exact multiple of `tickSize`; non market quantities an exact multiple of `stepSize` (and at least `minQty`). Snap in integer arithmetic before signing; the server cannot change signed values.

**Exact prices (any tick).** Work at `1e18`: `tickScaled = tickSize × 1e18`, snap the price on that grid, sign that `1e18` value, then format it back to a plain decimal for `priceDecimal` or `stopPriceDecimal`. A `0.00000001` tick is `10000000000` at `1e18` and works; at `1e6` it would be `0.01`, which is not an integer grid. Exact values such as `0.00000951`, down to `1e-18`, are supported.

**Legacy prices.** The steps below use `1e6` and apply only when both the tick and the price are exactly representable at `1e6`:

1. Scale the filters: `tickScaled = tickSize × 1e6` and `stepScaled = stepSize × 1e8`. For SOLUSDT, `"0.0100"` becomes `10000` and `"0.01"` becomes `1000000`.
2. Snap: `price = floor(price / tickScaled) × tickScaled` for buys (or `ceil` for sells, if you prefer not to cross your own limit), and `quantity = floor(quantity / stepScaled) × stepScaled`.
3. Reject locally if `quantity < minQty × 1e8`, or if an exposure increasing order's notional is below `minNotional`.

Never derive the tick from `pricePrecision`. SOLUSDT has `pricePrecision` 4 and a tick of 0.01, so 118.7228 is rejected with HTTP 400 `INVALID_REQUEST`: `order price violates symbol filters: price 118.7228 is off-grid for increment 0.0100`. For BTCUSDT (`pricePrecision` 2, tick 0.10), 84573.37 is rejected and 84573.30 is accepted.

The backend checks filters before the TEE, which enforces the same rules independently: MARKET ignores `price` and `stopPrice`; LIMIT checks `price` only; stop orders (including STOP_MARKET and TAKE_PROFIT_MARKET) check `stopPrice` and any positive `price`; bracket prices are always checked. Market execution keeps its existing quantity normalization.

## Create an order

`POST /api/v1/order`

{% code title="Limit order" %}
```json
{
  "requestId": "partner-order-0001",
  "order": {
    "user": "<ACCOUNT_ADDRESS>",
    "symbol": "<SYMBOL>",
    "orderType": "LIMIT",
    "side": "BUY",
    "quantity": "1000000",
    "price": "50000000000",
    "stopPrice": "0",
    "reduceOnly": false,
    "closePosition": false,
    "timeInForce": "GTC",
    "timestamp": 1790000000000,
    "signature": "<ORDER_SIGNATURE>"
  }
}
```
{% endcode %}

| Field | Meaning |
|---|---|
| `requestId` | Your correlation ID, new per intent, stored with the signed payload. Not a client order ID; see [retries](#reconciliation-and-retries). |
| `user` | Partner owned account address |
| `symbol` | Exact market identifier from the market list |
| `orderType` | Exact supported type, spelled as signed |
| `side` | `BUY` or `SELL` |
| `quantity` | Base asset quantity in integer units; positive for fixed size orders |
| `price` | Limit price; `"0"` for a market order |
| `stopPrice` | Trigger price for protective orders; `"0"` for ordinary market and limit orders |
| `reduceOnly` | Restricts the order to reducing an existing position |
| `closePosition` | Closes the existing position instead of a fixed size reduction |
| `timeInForce` | Signed policy; `GTC` for resting and protective orders unless the family supports another |
| `timestamp`, `signature` | Fresh signed intent |
| `bracket` | Optional attached TP and SL, authorized by the `BracketOrder` signature |
| `replacement` | Optional signed replacement authorization for a pending order |

Leverage is not an order property: set it with the [leverage endpoint](#leverage).

### Order types

- `MARKET`: immediate execution at available prices.
- `LIMIT`: acceptance does not mean filled. Policies include `GTC`, `IOC` and `FOK`.
- `STOP_MARKET`, `TAKE_PROFIT_MARKET`: stop loss or take profit trigger with market execution, for an existing position.
- `STOP`, `STOP_LOSS_LIMIT`, `TAKE_PROFIT`, `TAKE_PROFIT_LIMIT`: trigger then limit order; supply both prices.

Pending reads can return canonical `STOP_LOSS_LIMIT` and `TAKE_PROFIT_LIMIT` for accepted `STOP` and `TAKE_PROFIT`; keep the signed request for reconciliation. Protective orders must be reducing or closing exits: no standalone stop entries, a triggered limit exit can stay unfilled, and not every time in force fits every protective type.

There is no close endpoint. Fixed size exit: `reduceOnly=true`, `closePosition=false`, opposing side and amount. Full close: `closePosition=true`, opposing side and the current absolute position quantity (positive; zero is rejected), resolved when processed. For a long, exits sell, take profit triggers sit above the reference price and stop loss below; a short reverses all of this.

### Common recipes

Each row is the `order` for a long of 5 units around price 2, using legacy `1e6` prices (exact at that scale; for finer prices send the same values as `priceDecimal` or `stopPriceDecimal`), `timeInForce="GTC"`, unlisted flags false. Use valid prices and sizes for your market.

| Intent | Type / side | Quantity (`1e8`) | Price / trigger (`1e6`) | Flags |
|---|---|---|---|---|
| Open or increase long at market | `MARKET` / `BUY` | `500000000` | price `0`, stop `0` | both false |
| Resting long entry | `LIMIT` / `BUY` | `500000000` | price `2000000`, stop `0` | both false |
| Reduce long by 2 units | `MARKET` / `SELL` | `200000000` | both `0` | `reduceOnly=true` |
| Close entire long | `MARKET` / `SELL` | current size, here `500000000` | both `0` | `closePosition=true` |
| Full position stop loss | `STOP_MARKET` / `SELL` | current size | price `0`, stop `1800000` | `closePosition=true` |
| Full position take profit | `TAKE_PROFIT_MARKET` / `SELL` | current size | price `0`, stop `2200000` | `closePosition=true` |
| Fixed size stop limit exit | `STOP` / `SELL` | `200000000` | price `1790000`, stop `1800000` | `reduceOnly=true` |

A non reducing opposite side order can reverse net exposure: set exit flags deliberately, SELL does not mean close.

### Attached take profit and stop loss

Attach `bracket` inside `order` with one or both legs, each with `orderType`, `stopPrice`, optional `price` and optional `timeInForce`. Legs accept the same exact `priceDecimal` and `stopPriceDecimal` fields, snapped on the `1e18` grid and signed at `1e18` like the entry; use legacy `1e6` leg prices only when exactly representable. Signing is on [bracket signing](signing.md#bracket-signing).

{% code title="bracket fragment (entry around 50,000)" %}
```json
{
  "bracket": {
    "takeProfit": {
      "orderType": "TAKE_PROFIT_MARKET",
      "stopPrice": "55000000000",
      "timeInForce": "GTC"
    },
    "stopLoss": {
      "orderType": "STOP_MARKET",
      "stopPrice": "45000000000",
      "timeInForce": "GTC"
    },
    "bracketSignature": "<BRACKET_SIGNATURE>"
  }
}
```
{% endcode %}

Exits may stay dormant until entry exposure exists. Refresh pending orders for real child IDs with `parentOrderId`, `bracketGroupId` and `attachedRole`; never invent child IDs or resend exits after reconnecting.

### Replace a pending order or protective exit

There is no replacement URL. Send the full new order to `POST /api/v1/order` with this fragment inside `order`, signed with `Cancel` for the original ([replacement signing](signing.md#cancel-signing)):

{% code title="replacement fragment" %}
```json
{
  "replacement": {
    "orderId": "<ORDER_ID>",
    "timestamp": 1790000000000,
    "signature": "<REPLACEMENT_SIGNATURE>"
  }
}
```
{% endcode %}

It works for pending limit and protective orders (not market) that still exist and are eligible. Keep account, market, position side and exit role; attached exits keep their role and fixed size ones stay reduce only. A racing fill or cancel can cause rejection. Identify the replacement from the returned ID and refreshed pending orders. The new order in a replacement follows the same price rules: exact `priceDecimal` and `stopPriceDecimal` (bracket legs included) are snapped and signed at `1e18`, legacy `1e6` fields only when exactly representable.

## Order response and cancellation

Creation normally returns HTTP `201` with an order response:

{% code title="Accepted limit order" %}
```json
{
  "orderId": "1234567890123456789",
  "user": "<ACCOUNT_ADDRESS>",
  "symbol": "<SYMBOL>",
  "orderType": "LIMIT",
  "side": "BUY",
  "quantity": "1000000",
  "price": "50000000000000000000000",
  "reduceOnly": false,
  "closePosition": false,
  "timeInForce": "GTC",
  "timestamp": 1790000000000,
  "status": "NEW"
}
```
{% endcode %}

Read `status`, not HTTP success, for fills. Statuses include `NEW`, `PENDING_ACTIVATION` (dormant), `PARTIALLY_FILLED`, `FILLED`, `CANCELED`, `EXPIRED` and `REJECTED`. Optional fields: `entryPrice`, `fee`, `parentOrderId`, `bracketGroupId`, `attachedRole`, and opaque verification metadata `stateRoot`, `sequenceNumber`, `teeSignature` (not an order identifier).

To cancel, send `DELETE /api/v1/order/<ORDER_ID>` with a JSON body without `orderId`. It returns an order response.

{% code title="DELETE /api/v1/order/<ORDER_ID>" %}
```json
{
  "requestId": "partner-cancel-0001",
  "timestamp": 1790000000000,
  "signature": "<CANCEL_SIGNATURE>"
}
```
{% endcode %}

A successful cancel does not undo an earlier fill. Refresh account state and history after races, rejections or interrupted responses.

## Leverage

`GET /api/v1/leverage/allowed?symbol=<SYMBOL>` returns `symbol`, `allowedLeverage`, `symbolMaxLeverage`, `tierMaxLeverage`, `aggregateNotional`, `tierIndex` and `tierMaxNotional`. Leverage values are integers and notional fields are `1e6` integer strings. The allowed value is a current cap, not reserved capacity.

`POST /api/v1/leverage` changes the account's preference for one symbol, signed with the `Leverage` type:

{% code title="POST /api/v1/leverage" %}
```json
{
  "user": "<ACCOUNT_ADDRESS>",
  "symbol": "<SYMBOL>",
  "leverage": 5,
  "timestamp": 1790000000000,
  "signature": "<LEVERAGE_SIGNATURE>"
}
```
{% endcode %}

The response has `symbol`, `leverage` and optional `stateRoot` and `sequenceNumber`. A change can need margin and may be rejected; confirm via the account's `leveragePreferences`.

## Reconciliation and retries

Keep the exact signed request and `requestId` until resolved. After an uncertain response, check the account snapshot, pending orders, fills and `GET /api/v1/user/<ACCOUNT_ADDRESS>/request/<REQUEST_ID>` ([request lookup](account.md#request-lookup)). The full procedure is on [Reliability](reliability.md#request-ids-and-retries).

- The lookup keeps a recorded success over later rejected retries; its status is admission status, and optional `orderExecution` is evidence, not a fill guarantee. A `404` does not prove nothing happened: reconcile from fills and position.
- For orders, `requestId` is an idempotency key: replay under the same `requestId` compares the economic intent (user, symbol, side, type, quantity, prices, flags, time in force, attached legs, replaced order), so a retry with a refreshed timestamp and signature never places twice. A different order under that ID returns `409 REQUEST_ID_REUSED`. A new `requestId` is a new intent and can place a new order: use one only after `409 REQUEST_ALREADY_FAILED`.
- Cancels and withdrawals follow their own rules: there is no order style replay, and a new signature or timestamp can create a new action. Reconcile first ([Reliability](reliability.md#request-ids-and-retries)).

### Why a pending order is not executing

Each entry in `pendingOrders` can carry two optional, display only fields: `executionStatus` (for example `EXECUTING` or `NO_FILL_RETRY_PENDING`) and `lastRefusal`, with a `code` such as `WAITING_FOR_BOOK`, `PRICE_AGREEMENT`, `INSUFFICIENT_MARGIN` or `VENUE_NO_FILL`, plus `message`, `since`, `heldSince` and `count`. They never change `status` or cancellation. Key on `code`, treat unknown codes as "temporarily held back", and show the message with its duration.
