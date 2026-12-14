---
description: "Reference for the Orbs dPERPS Perps API WebSocket, covering the connection URL, Origin rule, subscribe and unsubscribe messages, channels, event types and reconnect rules."
---

# Perps WebSocket

The Orbs dPERPS Perps API streams public market data and private account events over one WebSocket. Flows and code are in [Market data and streaming](../dperps/api/market-data.md). The AsyncAPI spec Fern will generate this page from is not written yet [CONFIRM: AsyncAPI owner].

## Connection

- **URL (Global):** `wss://perps-api.orbs.network/ws`. Assigned partners get their own.
- **Origin:** every connection, backends included, must send the exact `Origin` allowlisted at onboarding in the handshake. Missing or unapproved origins are rejected.
- **Messages:** text JSON. The only application commands are `SUBSCRIBE` and `UNSUBSCRIBE`. Keepalive uses protocol ping and pong frames; there is no JSON `PING`.
- **Context:** the payload's `partnerChainKey` selects the lane, not REST headers. Use one connection per account or partner chain context.

{% code title="Handshake header" %}
```http
Origin: https://perps.orbs.network
```
{% endcode %}

## SUBSCRIBE (public)

{% code title="Client message" %}
```json
{
  "type": "SUBSCRIBE",
  "partnerChainKey": "global:42161",
  "channels": ["market_data"]
}
```
{% endcode %}

{% code title="Server acknowledgement" %}
```json
{
  "type": "SUBSCRIBED",
  "partnerChainKey": "global:42161",
  "partnerId": "global",
  "chainId": "42161",
  "channels": ["market_data"]
}
```
{% endcode %}

For `global:42161` the acknowledgement returns `partnerId` `"global"`. No per symbol filter.

## SUBSCRIBE (account)

Requires a registered session. `signature` is the session key's signature over `WebSocketAuth` (`partnerChainKeyHash`, `user`, `timestamp`); see [Signing](../dperps/api/signing.md#typed-data-definitions). The first auth timestamp may be up to five minutes off service time.

{% code title="Client message" %}
```json
{
  "type": "SUBSCRIBE",
  "partnerChainKey": "global:42161",
  "channels": ["orders", "positions", "fills", "liquidations"],
  "user": "0x1111111111111111111111111111111111111111",
  "timestamp": 1800000000000,
  "signature": "SESSION_WEBSOCKET_AUTH_SIGNATURE_HEX"
}
```
{% endcode %}

Success is `SUBSCRIBED` with the accepted `channels` and `user`. `user` is the account wallet, not the session address.

## Channels

| Channel | Access | Event types |
|---|---|---|
| `market_data` | Public | `MARKET_DATA_SNAPSHOT`, `MARKET_DATA_UPDATE` |
| `orders` | Session, filtered to your account | `ORDER_UPDATE`: `orderId`, `user`, `symbol`, `orderType`, `side`, `quantity`, optional `price`, `status`, `timestamp` |
| `positions` | Session, filtered to your account | `POSITION_UPDATE`: `user`, `symbol`, `quantity`, `entryPrice`, `accumulatedFunding`, `openTimestamp` |
| `fills` | Session, filtered to your account | `FILL`: `fillId`, `orderId`, `user`, `symbol`, `side`, `quantity`, `price`, `fee`, optional `realizedPnl`, `timestamp` |
| `liquidations` | Public for the whole partner chain | `LIQUIDATION`: `liquidationId`, `user`, `symbol`, `liquidatedQuantity`, `liquidationPrice`, `penalty`, `remainingCollateral`, `timestamp` |

`market_data` values are decimal strings (`symbol`, `price`, `markPrice`, `priceChangePercent`, `high24h`, `low24h`, `volume24h`, `fundingRate`, `nextFundingTime`, `updatedAt`; any but `symbol` and `updatedAt` may be absent). Account events use quantities at `1e8`, prices at `1e18`, and fees, PnL, funding and collateral at `1e6`. Filter `liquidations` by `partnerChainKey` and `data.user` (case insensitive).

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

{% code title="FILL" %}
```json
{
  "type": "FILL",
  "channel": "fills",
  "partnerChainKey": "global:42161",
  "data": {
    "fillId": "EXAMPLE_FILL_ID",
    "orderId": "123456",
    "user": "0x1111111111111111111111111111111111111111",
    "symbol": "XRPUSDT",
    "side": "BUY",
    "quantity": "500000000",
    "price": "2000000000000000000",
    "fee": "5000",
    "realizedPnl": "0",
    "timestamp": 1800000000000
  }
}
```
{% endcode %}

## UNSUBSCRIBE

{% code title="Client message" %}
```json
{
  "type": "UNSUBSCRIBE",
  "channels": ["market_data"]
}
```
{% endcode %}

Reply: `UNSUBSCRIBED` with the affected channels and context metadata. It does not cancel orders or revoke the session.

## ERROR

{% code title="Server message" %}
```json
{
  "type": "ERROR",
  "code": "UNAUTHORIZED",
  "message": "private channels require an authenticated session"
}
```
{% endcode %}

`ERROR` means the subscription was not established. Act on `code`, not message wording.

## Reconnect rules

- Reconnect with bounded backoff and jitter after an unexpected close.
- Sign a fresh account subscription and wait for `SUBSCRIBED`. Never reuse an old auth signature.
- Buffer notifications while refreshing `/api/v1/user/{address}` and recent histories, then reconcile order, fill and request IDs.
- No replay cursor or resume from sequence; delivery is not exactly once. Deduplicate by ID and use REST history after disconnects.
- After an expired or replaced session: renew, reconnect, sign a new auth timestamp and resubscribe.
