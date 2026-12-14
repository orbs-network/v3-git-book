---
description: "Each Orbs dPERPS venue trades the markets enabled on its partner lane; GET /api/v1/markets lists them with the price and size rules the engine enforces."
---

# Markets

dPERPS venues offer crypto perpetuals and tokenised equity markets through an interface branded for the venue. The list is set per partner lane, so two venues can trade different symbols.

## What a venue can list

Markets are enabled per lane (partner ID plus chain): a symbol is tradable only when your lane has execution filters for it. Which tokenised equity markets are open on each chain, and how a venue requests a new market, is agreed per lane during onboarding. Contact the Orbs team through [Get help](../help.md).

`SOLUSDT`, `BTCUSDT` and `XRPUSDT` in the API docs are examples, not enabled symbols: always read your lane's catalogue.

## Market catalogue

`GET /api/v1/markets` returns an array (not a `markets` envelope). Send your partner chain key on every request.

{% code title="List markets on the Global lane" %}
```bash
curl --fail-with-body "https://perps-api.orbs.network/api/v1/markets" \
  -H "X-Partner-Chain-Key: global:42161"
```
{% endcode %}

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

| Field | Meaning |
|---|---|
| `symbol` | Exact market name. Use it as returned. |
| `baseAsset`, `quoteAsset`, `displayName` | Assets and display label. |
| `tickSize` | Price grid, decimal string in quote units. Limit, stop and bracket prices must be exact multiples. |
| `stepSize` | Size grid, decimal string in base units. Non market quantities must be exact multiples. |
| `minQty` | Smallest non market quantity, base units. |
| `minNotional` | Smallest notional for an order that increases exposure, quote units. |
| `pricePrecision`, `quantityPrecision` | Display precision only. Not the tick or step. |

Orders that break the filters are rejected with HTTP 400 `INVALID_REQUEST`, for example `order price violates symbol filters: price 118.7228 is off-grid for increment 0.0100`. Snap prices and sizes before signing, since they are signed. How: [Trading](api/trading.md).

## Leverage and margin per market

`GET /api/v1/risk-config` returns `symbols`, keyed by symbol, and optional `feeTiers`:

{% code title="GET /api/v1/risk-config" %}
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

The example omits bracket entries. Each maintenance bracket in `mmBrackets` can include `maxNotional`, `mmrBps`, `cum` and `maxLeverage`. Use the returned values, never the example numbers. The leverage an account can use right now comes from `GET /api/v1/leverage/allowed?symbol=SYMBOL`, which returns `symbol`, `allowedLeverage`, `symbolMaxLeverage`, `tierMaxLeverage`, `aggregateNotional`, `tierIndex` and `tierMaxNotional`.

## Prices and funding per market

Mark prices (`GET /api/v1/prices`), 24 hour statistics and funding rates (`GET /api/v1/market-data`), optional klines and depth, and their streaming versions are documented on [Market data and streaming](api/market-data.md).

## Keep the catalogue fresh

Filters change rarely: cache the catalogue and refresh hourly or on reconnect.

- On success, a symbol without filter fields is not tradable on your lane.
- If the lane config is unavailable, the endpoint returns HTTP 503 `SYMBOL_FILTERS_UNAVAILABLE` with `Cache-Control: no-store`. Retry, and keep the last valid catalogue: do not treat the error as an empty market list.
