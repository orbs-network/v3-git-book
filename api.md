---
description: "Orbs exposes four HTTP and WebSocket APIs for dSPOT and dPERPS. This page lists their base URLs, partner IDs, signing, errors and limits."
---

# Overview

The Orbs APIs let a backend or app use dSPOT and dPERPS without an Orbs SDK: the Swap Aggregator API (best price swaps) and Order Sink API (limit, TWAP and DCA, stop loss and take profit) for dSPOT, and a REST API plus WebSocket stream for dPERPS.

## Base URLs

| API | Base URL | Used for |
| --- | --- | --- |
| Swap Aggregator API (legacy) | `https://hub.orbs.network` | Legacy reference for quotes, signed swap submission and swap status; not a complete alternative to the Spot SDK, which new swap integrations use. |
| Order Sink API | `https://order-sink-v2.orbs.network` | Partner config, order creation and order history |
| Perps REST | `https://perps-api.orbs.network` | Config, markets, trading, account and withdrawals |
| Perps WebSocket | `wss://perps-api.orbs.network/ws` | Live market data and account events |

Swap Aggregator: one origin for all chains, `chainId` in each query string; never take the origin from user input or switch it per chain. Order Sink: chain as `chain` (config) or `chainId` (history). Perps: the URLs above are the Global production lane on Arbitrum One (`global:42161`); an assigned partner lane replaces the whole lane configuration.

## Partner ID

Every dSPOT request carries a partner ID: yours, or `"external"` (no request needed). Never derive it from an app name, hostname or chain. See [Get your partner ID](partner-id.md).

- **Swap Aggregator:** the `partner` field in the `POST /quote` body.
- **Order Sink:** the `partner` query parameter on `GET /config`, and the same value as the `exchange` query parameter on `GET /orders` (not `partner`).
- **Perps:** the routing header `X-Partner-Chain-Key` on every request. The default partner is `global` with chain ID `42161`, so the key is `global:42161`. The literal partner ID `default` is a separate lane, not an alias for `global`.

## Signing (EIP-712)

None of the documented requests use an API key or bearer token. Writes are authorized by EIP-712 wallet signatures.

- **Swap Aggregator:** the quote response contains a wallet ready `eip712` payload (`domain`, `types`, `primaryType`, `message`). Sign it exactly as returned and submit the same quote with the `signature`.
- **Order Sink:** `GET /config` returns the RePermit `domain`, `types` and `primaryType` (`RePermitWitnessTransferFrom`). The signed `message` is posted unchanged as `order`.
- **Perps:** the domain is `name: 'ProtocolTEE'`, `version: '1'`, the lane chain ID and the verifying contract. A registered session key can trade and stream private data; withdrawals need the account wallet's signature.

Check a dSPOT payload before signing in the [EIP-712 Order Preview](https://playground.orbs.network/developers/eip712); see [How orders protect users](concepts/how-orders-protect-users.md).

## Errors, rate limits and environments

- **Swap Aggregator:** reject any non 2xx or non JSON response. Errors containing `"not supported"`, `"tns"`, `"no liquidity"` or `"ldv"` are terminal for the current query. Retry transient quote failures at most twice.
- **Order Sink:** `POST /orders/new` returns `{ success: false, message?, code? }` on failure. Require both HTTP success and `success: true`.
- **Perps:** errors are JSON `{ "error": "...", "code": "..." }`, for example `401 INVALID_SIGNATURE` or `429 RATE_LIMITED`. Respect `Retry-After`. Codes are representative, not a fixed list.

Recovery steps: [Errors and recovery](errors.md).

Rate limits are not published; ask the Orbs team through [Get help](help.md) before sending production traffic. Perps integrators use their assigned request rate budget; Swap Aggregator clients use a 10 second quote timeout, about 300 ms debounce on typed amounts and a refresh about every 10 seconds.

Only production endpoints are documented (the Perps Global lane uses real USDC on Arbitrum One). Test or staging environments are [CONFIRM: test or staging environments and URLs].

## OpenAPI and AsyncAPI specs

No public OpenAPI or AsyncAPI file exists in any Orbs repository yet; the endpoint pages in this tab are Markdown drafts copied from the integration guides. Before the Fern launch, `openapi.yml` (Swap Aggregator, Order Sink, Perps REST) and `asyncapi.yml` (Perps WebSocket) must be written and checked by each service's engineers ([CONFIRM: OpenAPI owner]). Report mismatches on [GitHub](https://github.com/orbs-network).

- [Perps REST](api/perps.md): Markets, orders, account and withdrawals for dPERPS.
- [Perps WebSocket](api/perps-ws.md): Live market data and account events.
- [Swap Aggregator API](api/swap-aggregator.md): Quote, submit and track a best price swap.
- [Order Sink API](api/order-sink.md): Config, create and fetch limit, TWAP and stop orders.
