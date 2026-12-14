---
description: "The Orbs dPERPS Perps API lets your backend run a perpetual futures trading account through REST, WebSocket updates and onchain collateral deposits, with no SDK and no browser component."
---

# Perps API

The Perps API (v1, beta) is how a partner backend trades on dPERPS directly: HTTPS for account and trading requests, WebSocket for live updates, and the chain's JSON RPC interface for collateral deposits. The default deployment is the Global lane (`global:42161`) on Arbitrum One, and the engine runs in a TEE.

{% hint style="warning" %}
The Global lane uses real USDC on Arbitrum One. Confirm funding instructions with the Orbs team before your first deposit through [Get help](../help.md).
{% endhint %}

## Account model

Your integration operates one partner controlled wallet address as one trading account in your assigned partner and chain, with one net position per symbol. All orders, collateral, fees, funding, profit and loss, and liquidation exposure belong to that account.

- **Your ledger stays yours.** Customer accounting and allocation across other providers remain in your system. A customer balance there does not fund this account: deposit collateral into the assigned deposit contract.
- **Backend only.** The wallet and signing service run on your backend; no browser component is required.
- **Session keys trade, wallets withdraw.** A session key covers trading and private streaming; withdrawals need the wallet's signature. See [Security model](security.md).
- **Origins.** REST needs no CORS or origin allowlisting; WebSocket must send the allowlisted `Origin`. See [Connection](api/connection.md#backend-access-and-browser-origins).

<figure><img src="../.gitbook/assets/dperps-architecture.svg" alt="Your backend signs and sends REST requests to the Perps API, receives updates over WebSocket, and deposits collateral onchain through the deposit contract, which credits the single trading account."><figcaption><p>REST for account and trading, WebSocket for updates, an onchain contract for deposits.</p></figcaption></figure>

## Read in this order

1. [Connection and conventions](api/connection.md): onboarding values, routing, units, markets.
2. [Signing and session keys](api/signing.md): typed data, session registration and renewal.
3. [Deposits and withdrawals](api/deposits-withdrawals.md): approval, deposits, withdrawals, payout tracking.
4. [Trading](api/trading.md): orders, closes, TP and SL, replacement, cancellation, leverage.
5. [Account and history](api/account.md): balances, positions, fills, funding, request lookup.
6. [Market data and streaming](api/market-data.md): prices, funding rates, subscriptions, reconnects.
7. [Reliability and acceptance](api/reliability.md): errors, reconciliation, test checklist.

## First successful integration

{% stepper %}
{% step %}
### Get your onboarding values

Receive the [Connection](api/connection.md#global-deployment-on-arbitrum-one) values, including the WebSocket origin.
{% endstep %}
{% step %}
### Verify configuration and markets

Call `/api/v1/config`, list enabled symbols, and confirm the symbol's execution rules.
{% endstep %}
{% step %}
### Register a session key

Sign a `Login` message with the account wallet and register the session key.
{% endstep %}
{% step %}
### Subscribe to updates

Subscribe to market data and authenticated account updates.
{% endstep %}
{% step %}
### Deposit collateral

Approve collateral and call the deposit contract; wait until the account API shows it.
{% endstep %}
{% step %}
### Trade a small size

Set leverage, submit a small order, and confirm the position and fill history. Then exercise cancellation, TP and SL, and replacement.
{% endstep %}
{% step %}
### Close and withdraw

Close, reconcile fills, fees and funding, then request a small withdrawal and confirm the wallet receipt.
{% endstep %}
{% endstepper %}

An HTTP success response is not the same as a fill or a completed wallet transfer. Each guide says which result to wait for.

## Endpoint index

All paths are relative to your assigned HTTPS base URL (Global: `https://perps-api.orbs.network`). Always send `X-Partner-Chain-Key`. Full request and response shapes are in the [Perps REST API reference](../api/perps.md).

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/v1/config` | Chain and collateral contract addresses |
| GET | `/api/v1/markets` | Market catalogue |
| GET | `/api/v1/risk-config` | Public leverage, margin bracket and trading fee information |
| POST | `/api/v1/auth/login` | Register or replace the account's session key |
| GET | `/api/v1/prices` | Latest cached mark price values |
| GET | `/api/v1/market-data` | Display prices, 24 hour statistics and funding rate information |
| GET | `/api/v1/leverage/allowed?symbol=SYMBOL` | Currently allowed leverage |
| POST | `/api/v1/leverage` | Change account leverage for a symbol |
| POST | `/api/v1/order` | Submit an order, bracket order or replacement |
| DELETE | `/api/v1/order/{orderId}` | Cancel an open order, with a signed JSON body |
| GET | `/api/v1/user/{address}` | Current account, positions, pending orders and withdrawals |
| GET | `/api/v1/user/{address}/portfolio` | Account valuation and summary |
| GET | `/api/v1/user/{address}/risk-preview?symbol=SYMBOL` | Informational risk preview |
| GET | `/api/v1/user/{address}/trades` | Executed fills |
| GET | `/api/v1/user/{address}/funding` | Recorded funding charges and credits |
| GET | `/api/v1/user/{address}/orders/history` | Order activity |
| GET | `/api/v1/user/{address}/transactions` | Deposits and withdrawal requests, including withdrawal progress |
| GET | `/api/v1/user/{address}/request/{requestId}` | Recorded submission outcome and available execution evidence |
| POST | `/api/v1/withdraw` | Request a collateral withdrawal |

WebSocket uses the separately supplied URL (Global: `wss://perps-api.orbs.network/ws`), described in the [Perps WebSocket reference](../api/perps-ws.md). Deposits use the collateral and deposit contracts: there is no REST deposit endpoint.

## Scope of the examples

Deployment URLs, chain ID, partner key, contract and collateral addresses on [Connection](api/connection.md) are Global production values. Addresses, IDs, timestamps, prices and other response values are illustrative; generate fresh timestamps and signatures at runtime.

- `XRPUSDT` works only if enabled for your integration.
- Values are not trading recommendations or guaranteed limits.
- Examples show relevant fields only: tolerate extra response fields, and do not add undocumented request fields.
- Only the Global production lane is documented. No separate partner test lane is documented; ask the Orbs team through [Get help](../help.md) about acceptance testing.
- The examples use plain REST and `viem`; no Perps SDK is required.

Product side: the [dPERPS overview](../dperps.md), the [security model](security.md) and the [risk notice](risk.md).
