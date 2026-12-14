---
description: "Every Orbs dPERPS Perps API request is routed to one partner and chain with the X-Partner-Chain-Key header, and all money values travel as integer strings at fixed scales."
---

# Connection and conventions

Every Perps API integration needs these values before the first request: base URLs, partner chain key, contract addresses and collateral token. The routing, origin, number and timestamp rules here apply to every later page.

## Global deployment on Arbitrum One

Use `global` as the default partner, with chain ID `42161` and partner chain key `global:42161`. The partner ID `default` is a separate lane, not an alias for `global`. For an assigned partner, replace the whole lane configuration at once: signatures, deposits and state are scoped to partner and chain.

| Value | Global default | Use |
|---|---|---|
| HTTPS base URL | `https://perps-api.orbs.network` | Prefix for REST paths |
| WebSocket URL | `wss://perps-api.orbs.network/ws` | Complete streaming URL |
| Backend WebSocket Origin | Your agreed, allowlisted origin | The example below uses `https://perps.orbs.network` |
| Partner ID | `global` | Default partner for these examples |
| Chain ID | `42161` | Arbitrum One |
| Partner chain key | `global:42161` | REST routing and WebSocket subscription selection |
| EIP-712 verifying contract | `0xd2c8793397036f6D2F60A93D3eB28295a3F1B102` | Global signature domain |
| Deposit contract | `0xd2c8793397036f6D2F60A93D3eB28295a3F1B102` | Global rollup proxy on Arbitrum One |
| Collateral token | `0xaf88d065e77c8cC2239327C5EDb3A432268e5831` | Native USDC on Arbitrum |
| Collateral decimals | `6` | Token native transfer encoding, verified with ERC-20 `decimals()` |
| Chain RPC URL | `https://arb1.arbitrum.io/rpc` | Public RPC; a partner managed Arbitrum RPC also works |
| Account wallet | Your own account address | Account identity and wallet authorizations |

Execution rules, withdrawal terms, fees, cooldown, rate budget and support contact are confirmed with the Orbs team before launch; the request rate budget and onboarding support channel are assigned per partner. On Global the deposit and verifying contracts share an address; keep separate config names anyway so a future deployment cannot reuse an old signature domain.

{% code title=".env" %}
```bash
export API_BASE_URL='https://perps-api.orbs.network'
export WS_URL='wss://perps-api.orbs.network/ws'
export WS_ORIGIN='https://perps.orbs.network'
export PARTNER_ID='global'
export CHAIN_ID='42161'
export PARTNER_CHAIN_KEY='global:42161'
export VERIFYING_CONTRACT='0xd2c8793397036f6D2F60A93D3eB28295a3F1B102'
export DEPOSIT_CONTRACT='0xd2c8793397036f6D2F60A93D3eB28295a3F1B102'
export COLLATERAL_TOKEN='0xaf88d065e77c8cC2239327C5EDb3A432268e5831'
export COLLATERAL_DECIMALS='6'
export RPC_URL='https://arb1.arbitrum.io/rpc'
```
{% endcode %}

Signing credentials are configured separately: see [Signing](signing.md). `WS_ORIGIN` must be the exact origin allowlisted for your backend.

{% hint style="warning" %}
Global uses real USDC on Arbitrum One. Never mix `global:42161`, the Global contract and production endpoints with another partner or staging deployment. Use test sized amounts and confirm funding instructions before the first deposit.
{% endhint %}

### Deployment readiness

Read only checks on 25 October 2026 with `X-Partner-Chain-Key: global:42161` returned HTTP 200 from `/api/v1/config`, `/api/v1/markets` and `/api/v1/risk-config`, with chain, contract and USDC matching the table above.

Public reads do not prove deposits, trades, withdrawals or WebSocket connections are accepted. Confirm funding instructions, origin, lane limits and the acceptance plan before funded flows. If a config endpoint errors, stop and resolve it; do not switch lanes.

## Route every request

{% code title="Check config" %}
```bash
curl --fail-with-body "$API_BASE_URL/api/v1/config" \
  -H "X-Partner-Chain-Key: $PARTNER_CHAIN_KEY"
```
{% endcode %}

JSON writes also send `Content-Type: application/json`. Keep routing, signatures, wallet and contracts consistent within a flow; another partner or chain needs a separate client context.

There is no API key or bearer token. Writes carry signatures in the body, private WebSocket subscriptions carry their own signed message, and login registers a signing session without returning a token.

## Backend access and browser origins

Server to server REST requests need no `Origin` header, CORS header or origin allowlisting, only the routing header, JSON content type and signatures.

WebSocket connections, including from your backend, have an origin check. Agree an origin with the Orbs team and have it allowlisted during onboarding, then send that exact value as the handshake `Origin`; missing or unapproved origins are rejected. See [Market data and streaming](market-data.md#connect-to-the-websocket).

Browser REST calls need the app's actual origin allowlisted, or route them through your backend.

- An origin is the scheme, hostname and port (when non default), with no path or trailing slash. Production and local development origins are agreed separately.
- Browsers set `Origin` automatically and application code cannot override it. Sending `Access-Control-Allow-Origin` in a request does nothing: it is a server response header.
- An allowed origin does not replace wallet or session signatures or partner chain routing.

## Verify public configuration

### GET /api/v1/config

Global configuration response observed on 25 October 2026:

{% code title="Response" %}
```json
{
  "chainId": 42161,
  "contractAddress": "0xd2c8793397036f6D2F60A93D3eB28295a3F1B102",
  "usdcAddress": "0xaf88d065e77c8cC2239327C5EDb3A432268e5831"
}
```
{% endcode %}

`contractAddress` is the assigned deposit contract. `usdcAddress` is a legacy name: its value is the configured collateral token, not a promise of USDC or six decimals. Compare it to your onboarding address and verify the RPC chain ID before funding. Decimals and execution filters are not returned here.

### GET /api/v1/markets

Returns an array, not a `markets` envelope. Use exact symbol names.

{% code title="Response" %}
```json
[
  {
    "symbol": "SOLUSDT",
    "baseAsset": "SOL",
    "quoteAsset": "USDT",
    "displayName": "SOL/USDT",
    "pricePrecision": 4,
    "quantityPrecision": 2,
    "tickSize": "0.0100",
    "stepSize": "0.01",
    "minQty": "0.01",
    "minNotional": "5"
  }
]
```
{% endcode %}

`tickSize`, `stepSize`, `minQty` and `minNotional` are your lane's enforced execution filters, as decimal strings in quote units (`tickSize`, `minNotional`) and base units (`stepSize`, `minQty`).

- Every limit, stop and bracket price must be an exact multiple of `tickSize`.
- Non market quantities must be an exact multiple of `stepSize` and at least `minQty`.
- Exposure increasing orders need a notional of at least `minNotional`.
- Breaking a filter returns HTTP 400 `INVALID_REQUEST` with a message such as `order price violates symbol filters: price 118.7228 is off-grid for increment 0.0100`.

`pricePrecision` and `quantityPrecision` are display only: SOLUSDT reports `pricePrecision` 4 but `tickSize` 0.01, BTCUSDT reports 2 but `tickSize` 0.10. Snap to `tickSize` and `stepSize` before signing, as in [Trading](trading.md#precision).

A symbol with no filter fields is not tradable on your lane. An unavailable or malformed lane config returns HTTP 503 `SYMBOL_FILTERS_UNAVAILABLE` with `Cache-Control: no-store`: retry, and never treat it as an empty list or let it replace a valid cached catalogue. Cache the response and refresh hourly or on reconnect.

### GET /api/v1/risk-config

Returns `symbols`, keyed by symbol, and optional `feeTiers`:

{% code title="Response (abbreviated)" %}
```json
{
  "symbols": {
    "XRPUSDT": {
      "defaultLeverage": 5,
      "maxLeverage": 20,
      "mmBrackets": []
    }
  },
  "feeTiers": [
    { "tierLevel": 0, "totalFeeRateBps": 5 }
  ]
}
```
{% endcode %}

Each bracket can include `maxNotional`, `mmrBps`, `cum` and `maxLeverage`. Use returned values, not the example ones; read your account's fee tier and leverage separately. A quote or risk preview neither reserves capacity nor promises acceptance.

## Numerical encoding

Use integer or decimal string arithmetic, never JavaScript floating point, for money.

| Field family | Encoding | Example |
|---|---|---|
| Order request `quantity` and signed quantity | Integer string / `uint256`, scale `1e8` | `"500000000"` = 5 base units |
| Legacy order request `price`, `stopPrice`, bracket prices | Integer string, scale `1e6` | `"2000000"` = price 2 |
| Exact order request `priceDecimal`, `stopPriceDecimal`, bracket leg fields | Exact decimal string, up to 18 places | `"0.0000095"` |
| Signed order and bracket prices (legs included) | `uint256`, scale `1e18` | Exact decimal parsed at `1e18`, or legacy price × `1e12` |
| Returned order, position and trade prices | Integer string, scale `1e18` | `"2000000000000000000"` = price 2 |
| Balances, fees, PnL, funding, REST withdrawal amounts | Integer string, scale `1e6` | `"50000000"` = 50 account units |
| Contract deposit and payout token amounts | Integer, token native decimals | 50 tokens is `50 × 10^COLLATERAL_DECIMALS` |
| `/prices` mark price | Integer string, scale `1e6` | `"2000000"` = price 2 |
| `/api/v1/market-data` and `market_data` WebSocket values | Human readable decimal strings | `"2.0000"`, funding rate `"0.0001"` |
| Leverage | Whole number multiplier | `5` means 5× |
| Basis points (`Bps`) | Integer basis points | `5` = 0.05% |
| Timestamps | Unix milliseconds | `Date.now()` |
| REST order ID | Decimal string | Keep `"123456"`; use `BigInt` when signing |

Before reusing a returned `1e18` price in an order, convert it to a legacy `1e6` field only when it is exactly representable at `1e6`. Otherwise format it as a plain decimal and send it in the matching `priceDecimal` or `stopPriceDecimal` field (never round it to fit), and check the tick grid at `1e18`. Order and position responses also carry decimal companions such as `priceDecimal` and `entryPriceDecimal`. Signing scales are covered in [Signing](signing.md#mapping-rest-payloads-to-signatures).

{% code title="units.js" %}
```javascript
import { parseUnits, formatUnits } from 'viem';

const quantity = parseUnits('5', 8);       // 500000000n
const requestPrice = parseUnits('2', 6);   // 2000000n
const withdrawal = parseUnits('10', 6);    // 10000000n
const displayedFillPrice = formatUnits(2000000000000000000n, 18);
```
{% endcode %}

Validate precision before conversion and never silently round a size or price. JSON cannot encode `bigint`, so send amounts as decimal strings; timestamps and small values such as leverage stay JSON numbers where schemas show them.

## Time and identifiers

Generate a fresh timestamp immediately before signing. Login, trading, cancellation, leverage and withdrawal timestamps must be at most 30 seconds old and 2 seconds ahead of service time; initial WebSocket auth allows five minutes. Keep the signing host's clock synchronized.

Use a distinct `requestId` (for example `crypto.randomUUID()`) per order, cancellation or withdrawal intent, and persist the signed payload and ID before submission. ID reuse is not a general idempotency guarantee; only order placement replays a reused ID, and only for the same economic intent. See [Reliability](reliability.md#request-ids-and-retries).
