---
description: "The Orbs dPERPS Perps API serves prices and funding rates over REST and streams market data and account events over one WebSocket that needs an allowlisted Origin header."
---

# Market data and streaming

Market data comes from two REST endpoints and the public `market_data` WebSocket channel. Account events stream on the same WebSocket after a signed subscription. Each source uses its own number format.

## REST market data

### GET /api/v1/prices

Latest cached mark prices with millisecond timestamps. Use `priceDecimal` (exact decimal string). `price` is deprecated: a truncated `1e6` integer that loses anything below 0.000001.

{% code title="Response" %}
```json
{
  "prices": [
    { "symbol": "XRPUSDT", "price": "2000000", "priceDecimal": "2", "timestamp": 1800000000000 }
  ]
}
```
{% endcode %}

An empty list or missing symbol means no value, not a zero price. Check freshness.

### GET /api/v1/market-data

Returns a `markets` array of decimal strings. Do not reuse the `1e18` order price parser.

{% code title="Response" %}
```json
{
  "markets": [
    {
      "symbol": "XRPUSDT",
      "price": "2.0000",
      "markPrice": "2.0001",
      "priceChangePercent": "1.25",
      "high24h": "2.1000",
      "low24h": "1.9000",
      "volume24h": "1200000.0",
      "fundingRate": "0.0001",
      "nextFundingTime": 1800028800000,
      "updatedAt": 1800000000000
    }
  ]
}
```
{% endcode %}

`price` and `markPrice` are display prices; `high24h`, `low24h`, `volume24h` are 24 hour values. `priceChangePercent` is a percentage (`"1.25"` is 1.25%), `fundingRate` a decimal fraction (`"0.0001"` is 0.01%), and `nextFundingTime` and `updatedAt` are Unix milliseconds.

Fields other than `symbol` and `updatedAt` may be absent: merge present values and never turn absent values into zero. For your account's recorded funding charges, use [/api/v1/user/{address}/funding](account.md#funding-charges-and-credits). Funding rate fields may change in an upcoming source update [CONFIRM: effective funding rate changes pending in the perps source docs].

## Connect to the WebSocket

Connect to `wss://perps-api.orbs.network/ws` with the values from [Connection](connection.md#global-deployment-on-arbitrum-one) and send text JSON messages. The subscription payload selects the partner chain (`global:42161`); REST headers do not.

Your backend must send the exact `Origin` allowlisted during onboarding in the opening handshake (not a subscription message), for public and private streams. A missing or unapproved origin is rejected. With the Node.js `ws` package:

{% code title="stream.js" %}
```js
import WebSocket from 'ws';

const socket = new WebSocket(process.env.WS_URL, {
  origin: process.env.WS_ORIGIN, // Exact origin confirmed during onboarding.
});

socket.on('open', () => {
  socket.send(JSON.stringify({
    type: 'SUBSCRIBE',
    partnerChainKey: process.env.PARTNER_CHAIN_KEY,
    channels: ['market_data'],
  }));
});
```
{% endcode %}

The server replies `SUBSCRIBED`, then sends `MARKET_DATA_SNAPSHOT` and `MARKET_DATA_UPDATE` messages with the fields above:

{% code title="MARKET_DATA_UPDATE" %}
```json
{
  "type": "MARKET_DATA_UPDATE",
  "channel": "market_data",
  "partnerChainKey": "global:42161",
  "data": [
    {
      "symbol": "XRPUSDT",
      "markPrice": "2.0001",
      "fundingRate": "0.0001",
      "nextFundingTime": 1800028800000,
      "updatedAt": 1800000000000
    }
  ]
}
```
{% endcode %}

Build the cache from the snapshot, then merge updates by symbol. There is no per symbol filter; filter in your client. Exact message shapes are in the [Perps WebSocket reference](../../api/perps-ws.md).

## Account subscriptions

Register a session, then sign `WebSocketAuth` with the session key using the `sign` helper from [Signing](signing.md#server-side-signing-example). The first auth timestamp may differ from service time by up to five minutes.

{% code title="private-subscribe.js" %}
```javascript
const timestamp = Date.now();
const signature = await sign(session, 'WebSocketAuth', {
  user, timestamp: BigInt(timestamp),
});
const subscription = {
  type: 'SUBSCRIBE', partnerChainKey: PARTNER_CHAIN_KEY,
  channels: ['orders', 'positions', 'fills', 'liquidations'],
  user, timestamp, signature,
};
// Send JSON.stringify(subscription) after the WebSocket opens.
```
{% endcode %}

`orders`, `positions` and `fills` need the registered session and are filtered to your account. `user` is the account wallet, not the session address. Use one connection per account or partner chain context. Success is `SUBSCRIBED` with the accepted `channels` and `user`; an `ERROR` (for example `code` `UNAUTHORIZED`) means no subscription: react to the code, not the text. After an expired or replaced session, renew, reconnect, sign a new timestamp and resubscribe.

{% hint style="warning" %}
`liquidations` is a public stream for the whole partner chain, not filtered by authentication. Apply a liquidation only if the envelope's `partnerChainKey` matches your context and `data.user` matches your account (case insensitive). Ignore the rest.
{% endhint %}

### Account event reference

| Type / channel | `data` fields |
|---|---|
| `ORDER_UPDATE` / `orders` | `orderId`, `user`, `symbol`, `orderType`, `side`, `quantity`, optional `price`, `status`, `timestamp` |
| `POSITION_UPDATE` / `positions` | `user`, `symbol`, `quantity`, `entryPrice`, `accumulatedFunding`, `openTimestamp` |
| `FILL` / `fills` | `fillId`, `orderId`, `user`, `symbol`, `side`, `quantity`, `price`, `fee`, optional `realizedPnl`, `timestamp` |
| `LIQUIDATION` / `liquidations` | `liquidationId`, `user`, `symbol`, `liquidatedQuantity`, `liquidationPrice`, `penalty`, `remainingCollateral`, `timestamp` |

Quantities use `1e8`, account event prices `1e18`, and fees, PnL, funding and collateral `1e6`, unlike the decimal strings of `market_data`. Events are notifications, not snapshots: order updates lack some TP and SL fields and position updates lack balance and risk fields, so refresh REST state when needed. A `FILL` event's `fillId` equals the REST trade history row `id`: count once. `ORDER_UPDATE.quantity` is the original requested quantity, and a closed position arrives as `POSITION_UPDATE` with `quantity` `"0"`.

## Unsubscribe and reconnect

Send `{"type":"UNSUBSCRIBE","channels":["market_data"]}`. The reply is `UNSUBSCRIBED` with the affected channels and context metadata. It does not cancel orders or revoke the session.

After an unexpected close:

1. Reconnect with bounded backoff and jitter.
2. Re-sign the account subscription if needed and wait for the acknowledgement.
3. Buffer notifications while refreshing `/api/v1/user/{address}` and recent histories.
4. Reconcile stored order, fill and request IDs with those responses.
5. Apply notifications idempotently; refresh authoritative reads periodically.

There is no replay cursor. Delivery is not exactly once and missed fills are not replayed, so deduplicate by ID and read history after disconnects; a quiet socket proves nothing. Use a client that handles protocol ping and pong frames: there is no JSON `PING` (the only commands are `SUBSCRIBE` and `UNSUBSCRIBE`).

## Chart and depth reads

Charts are optional. Where your deployment supports them, these public reads exist:

| Endpoint | Parameters |
|---|---|
| `GET /api/v1/market-data/klines` | `symbol`, `interval`; optional `startTime`, `endTime` (ms) and `limit` (1 to 1500, default 500) |
| `GET /api/v1/market-data/depth` | `symbol`; optional `limit` from 5, 10, 20, 50, 100, 500, 1000 (default 500) |

Candles: `symbol`, `interval` and `klines`, each with `openTime`, `open`, `high`, `low`, `close`, `volume`, `closeTime` as decimal strings. Intervals: `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `2h`, `4h`, `8h`, `12h`, `1d`, `3d`, `1w`, `1M`. Depth: `lastUpdateId`, optional millisecond `E` and `T`, and `bids` and `asks` as `[price, quantity]` decimal strings.

Both accept alphanumeric symbols ending in `USDT` and can return `503` when unavailable. Displayed depth does not guarantee an execution price or size.
