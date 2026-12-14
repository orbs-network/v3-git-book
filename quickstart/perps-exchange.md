---
description: "Connect a backend to the Orbs dPERPS Perps API on the Global lane: verify configuration, register a session key, fund the account and place a first small order."
---

# Quickstart: your first perps order

The dPERPS Perps API lets a partner backend run a trading account through REST, WebSocket updates and onchain collateral deposits, with no SDK (examples use `viem` and `fetch`). The engine runs in a TEE and the API is beta software. This path uses the default Global lane (`global:42161`) on Arbitrum One.

{% hint style="warning" %}
The Global lane uses real USDC on Arbitrum One. Confirm funding instructions with the Orbs team before your first deposit, and use test sized amounts.
{% endhint %}

## What you need

- **An account wallet** in your backend signing service; it signs login and withdrawals.
- **An allowlisted WebSocket `Origin`** for backend WebSocket connections (REST needs none).
- **Node.js with `viem`**, an Arbitrum RPC URL and a funding wallet with USDC and ETH for gas.
- **Onboarding values** confirmed before launch: per symbol rules, fees, withdrawal terms, request rate budget.

## Connect and place a first order

{% stepper %}
{% step %}
### Load the Global lane values

Keep these together and never mix lanes: signatures, deposits and state are scoped to one partner and chain.

{% code title=".env" %}
```bash
export API_BASE_URL='https://perps-api.orbs.network'
export WS_URL='wss://perps-api.orbs.network/ws'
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
{% endstep %}
{% step %}
### Verify configuration and markets

Every request sends `X-Partner-Chain-Key`. Check that `/api/v1/config` returns chain `42161` and the contract above, then read the market list and keep its filters: `tickSize`, `stepSize`, `minQty` and `minNotional`.

{% code title="verify.sh" %}
```bash
curl --fail-with-body "$API_BASE_URL/api/v1/config" \
  -H "X-Partner-Chain-Key: $PARTNER_CHAIN_KEY"

curl --fail-with-body "$API_BASE_URL/api/v1/markets" \
  -H "X-Partner-Chain-Key: $PARTNER_CHAIN_KEY"
```
{% endcode %}

Snap every price to `tickSize` and every non market quantity to `stepSize` before signing. `pricePrecision` and `quantityPrecision` are for display only.
{% endstep %}
{% step %}
### Register a session key

The account wallet signs a `Login` for a fresh secp256k1 session key (up to 14 days), which then signs orders, cancels and leverage changes. `TYPES` and `api` come from [Signing and sessions](../dperps/api/signing.md).

{% code title="session.js" %}
```js
const domain = { name: 'ProtocolTEE', version: '1',
  chainId: BigInt(CHAIN_ID), verifyingContract: process.env.VERIFYING_CONTRACT };
const partnerChainKeyHash = sha256(stringToHex(`partner_chain:${PARTNER_ID}:${CHAIN_ID}`));
const sign = (signer, primaryType, message) => signer.signTypedData({
  domain, primaryType, types: { [primaryType]: TYPES[primaryType] },
  message: { partnerChainKeyHash, ...message },
});

const timestamp = Date.now();
const sessionExpiresAt = timestamp + 7 * 24 * 60 * 60 * 1000;
const signature = await sign(accountWallet, 'Login', {
  user, sessionPublicKey: session.publicKey,
  sessionExpiresAt: BigInt(sessionExpiresAt), timestamp: BigInt(timestamp),
});
const result = await api('/api/v1/auth/login', 'POST', {
  address: user, sessionPublicKey: session.publicKey, sessionExpiresAt, timestamp, signature,
});
if (result.success !== true) throw new Error('Session registration not confirmed');
```
{% endcode %}

The partner hash is SHA-256, not keccak256, and the domain name `ProtocolTEE` stays literal. Login creates the account if needed but does not fund it.
{% endstep %}
{% step %}
### Deposit collateral

Deposits are onchain: approve the deposit contract, call `depositForAccount(accountId, amount)` and wait for the receipt. The account ID is the wallet address left padded to 32 bytes.

{% code title="deposit.js" %}
```js
import { padHex } from 'viem';
const accountId = padHex(ACCOUNT_ADDRESS, { size: 32 });
// approve(DEPOSIT_CONTRACT, amount) on COLLATERAL_TOKEN, then
// depositForAccount(accountId, amount) on DEPOSIT_CONTRACT, in token native units.
```
{% endcode %}

Then poll `GET /api/v1/user/{address}` and `/transactions` until a `DEPOSIT` transaction appears and `availableBalance` covers your test order.
{% endstep %}
{% step %}
### Set leverage and place a small order

Set leverage with `POST /api/v1/leverage` (leverage is never an order field), then sign and submit a small order. Request quantities use scale `1e8`. This example uses a legacy `1e6` price, valid only when the price and tick are exactly representable at `1e6`; for finer ticks send `priceDecimal` and sign it at `1e18`. Signed prices always use `1e18`. Retry an uncertain order only under the same `requestId`. Persist the exact signed request before you send it.

{% code title="first-order.js" %}
```js
const timestamp = Date.now();
const quantity = parseUnits('5', 8);
const apiPrice = parseUnits('2', 6);
const fields = { user, symbol: 'XRPUSDT', orderType: 'LIMIT', side: 'BUY',
  reduceOnly: false, closePosition: false, timeInForce: 'GTC' };
const signature = await sign(session, 'Order', {
  ...fields, quantity,
  price: apiPrice * 1_000_000_000_000n, stopPrice: 0n,
  timestamp: BigInt(timestamp),
});
const request = { requestId: randomUUID(), order: {
  ...fields, quantity: quantity.toString(), price: apiPrice.toString(),
  stopPrice: '0', timestamp, signature } };
// Persist request here, then:
const order = await api('/api/v1/order', 'POST', request);
```
{% endcode %}

`XRPUSDT` works only if it is enabled for your lane. Signed timestamps must be no more than 30 seconds old.
{% endstep %}
{% step %}
### Confirm the result

An HTTP success is not a fill. Read `status` in the response (`NEW`, `PARTIALLY_FILLED`, `FILLED` and others), then confirm the position in `GET /api/v1/user/{address}` and fills in `/trades`. After a timeout, look up `GET /api/v1/user/{address}/request/{requestId}` before you sign anything new.
{% endstep %}
{% endstepper %}

## Before you go live

Before real users, also test cancel, attached take profit and stop loss, replacement, a full close, stream reconnects and a small withdrawal (account wallet signed; session keys cannot withdraw). Full checklist: [Reliability](../dperps/api/reliability.md); streams: [Market data](../dperps/api/market-data.md).

## Launch without code

To launch a branded perps exchange without writing code, use the [partner portal](https://launch.orbs.network/): choose networks, name the app, set a revenue wallet, fund the trading deposit and submit for activation. QuickSwap perps run on the same stack on Robinhood Chain, Arbitrum and BNB Chain since 3 Nov 2026. See [Launch a perps exchange](../dperps/launch.md).

## Next

- [Perps API overview](../dperps/api.md): account model and the full endpoint index.
- [Trading](../dperps/api/trading.md): order families, brackets, replacement and leverage.
- [Deposits and withdrawals](../dperps/api/deposits-withdrawals.md): units, payout rules and cooldowns.
