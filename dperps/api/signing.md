---
description: "Every Orbs dPERPS Perps API write is authorized by an EIP-712 signature bound to one partner and chain, made by the account wallet or by a registered session key."
---

# Signing and session keys

The Perps API has no API keys or bearer tokens. Each write carries an EIP-712 signature over exact typed data, and a session key registered by the account wallet signs routine trading. Examples use JavaScript with `viem`.

## Signer roles

| Action | Signer |
|---|---|
| Register or replace a session | Account wallet |
| Create, cancel or replace an order; change leverage | Registered session key |
| Subscribe to account WebSocket channels | Registered session key |
| Withdraw collateral | Account wallet, not the session key |
| ERC-20 approval and contract deposit | Funding wallet that submits the onchain transaction |

The account wallet may sign trading actions directly, but account streaming requires a registered session. In trading messages, `user` is always the account wallet address, never the session key address.

Each account has one active session key per partner chain context; registering another replaces it, so rotate across all backend workers and reconnect private streams with the new key. A registration lasts at most 14 days from the login timestamp: renew before expiry. This guide does not depend on a logout or revocation endpoint.

<figure><img src="../../.gitbook/assets/perps-signing-session-keys.svg" alt="The account wallet signs a Login message for a new session key, the backend posts it to /api/v1/auth/login, and after success the session key signs trading while the account wallet still signs withdrawals."><figcaption><p>Session keys trade, the account wallet registers sessions and withdraws.</p></figcaption></figure>

## EIP-712 domain and partner binding

Build the domain from the values on the [Connection](connection.md#global-deployment-on-arbitrum-one) page:

{% code title="domain.js" %}
```javascript
const domain = {
  name: 'ProtocolTEE',
  version: '1',
  chainId: BigInt(process.env.CHAIN_ID),
  verifyingContract: process.env.VERIFYING_CONTRACT,
};
```
{% endcode %}

`ProtocolTEE` is the literal required domain name: do not rename it. Use the verifying contract address supplied during onboarding. Every type starts with a partner chain hash:

{% code title="partner-hash.js" %}
```javascript
import { sha256, stringToHex } from 'viem';

const partnerChainKeyHash = sha256(
  stringToHex(`partner_chain:${process.env.PARTNER_ID.trim()}:${process.env.CHAIN_ID.trim()}`),
);
```
{% endcode %}

This is SHA-256 (not keccak256) of the UTF-8 string, with the literal `partner_chain:` prefix, your assigned partner ID and the decimal chain ID. The HTTP header uses `PARTNER_ID:CHAIN_ID` without the prefix.

## Typed data definitions

Field order and spelling matter: use the exact `primaryType` and definition. Libraries build the domain type separately; never append `requestId`, JSON envelopes, `signature` or nested REST objects. The source's single `TYPES` object is split into four blocks below and merged at the end.

{% code title="types.js (session and stream)" %}
```javascript
const SESSION_TYPES = {
  Login: [
    { name: 'partnerChainKeyHash', type: 'bytes32' },
    { name: 'user', type: 'address' },
    { name: 'sessionPublicKey', type: 'string' },
    { name: 'sessionExpiresAt', type: 'uint256' },
    { name: 'timestamp', type: 'uint256' },
  ],
  WebSocketAuth: [
    { name: 'partnerChainKeyHash', type: 'bytes32' },
    { name: 'user', type: 'address' },
    { name: 'timestamp', type: 'uint256' },
  ],
};
```
{% endcode %}

{% code title="types.js (cancel, withdrawal, leverage)" %}
```javascript
const ACCOUNT_TYPES = {
  Cancel: [
    { name: 'partnerChainKeyHash', type: 'bytes32' },
    { name: 'user', type: 'address' },
    { name: 'orderId', type: 'uint256' },
    { name: 'timestamp', type: 'uint256' },
  ],
  Withdrawal: [
    { name: 'partnerChainKeyHash', type: 'bytes32' },
    { name: 'user', type: 'address' },
    { name: 'recipient', type: 'address' },
    { name: 'amount', type: 'uint256' },
    { name: 'isMax', type: 'bool' },
    { name: 'timestamp', type: 'uint256' },
  ],
  Leverage: [
    { name: 'partnerChainKeyHash', type: 'bytes32' },
    { name: 'user', type: 'address' },
    { name: 'symbol', type: 'string' },
    { name: 'leverage', type: 'uint256' },
    { name: 'timestamp', type: 'uint256' },
  ],
};
```
{% endcode %}

{% code title="types.js (Order)" %}
```javascript
const ORDER_TYPE = [
  { name: 'partnerChainKeyHash', type: 'bytes32' },
  { name: 'user', type: 'address' },
  { name: 'symbol', type: 'string' },
  { name: 'orderType', type: 'string' },
  { name: 'side', type: 'string' },
  { name: 'quantity', type: 'uint256' },
  { name: 'price', type: 'uint256' },
  { name: 'stopPrice', type: 'uint256' },
  { name: 'reduceOnly', type: 'bool' },
  { name: 'closePosition', type: 'bool' },
  { name: 'timeInForce', type: 'string' },
  { name: 'timestamp', type: 'uint256' },
];
```
{% endcode %}

`BracketOrder` lists `side` before `orderType`, the reverse of `Order`.

{% code title="types.js (BracketOrder)" %}
```javascript
const BRACKET_ORDER_TYPE = [
  { name: 'partnerChainKeyHash', type: 'bytes32' },
  { name: 'user', type: 'address' },
  { name: 'symbol', type: 'string' },
  { name: 'side', type: 'string' },
  { name: 'orderType', type: 'string' },
  { name: 'quantity', type: 'uint256' },
  { name: 'price', type: 'uint256' },
  { name: 'stopPrice', type: 'uint256' },
  { name: 'reduceOnly', type: 'bool' },
  { name: 'closePosition', type: 'bool' },
  { name: 'timeInForce', type: 'string' },
  { name: 'timestamp', type: 'uint256' },
  { name: 'takeProfitType', type: 'string' },
  { name: 'takeProfitStopPrice', type: 'uint256' },
  { name: 'takeProfitPrice', type: 'uint256' },
  { name: 'stopLossType', type: 'string' },
  { name: 'stopLossStopPrice', type: 'uint256' },
  { name: 'stopLossPrice', type: 'uint256' },
];

const TYPES = {
  ...SESSION_TYPES, ...ACCOUNT_TYPES,
  Order: ORDER_TYPE, BracketOrder: BRACKET_ORDER_TYPE,
};
```
{% endcode %}

## Session registration flow

Generate a secp256k1 session key in your signing service. `sessionPublicKey` is the full uncompressed 65 byte public key (`0x04…`), not the 20 byte address; keep the exact string used in the signed login.

{% stepper %}
{% step %}
### Generate and keep the session key

Persist the private key and expiry, and reuse them for the whole session, not per order or worker.
{% endstep %}
{% step %}
### Sign Login with the account wallet

Take a fresh timestamp and an expiry at most 14 days later, and sign the `Login` type with the account wallet.
{% endstep %}
{% step %}
### Submit the login

Send `POST /api/v1/auth/login` with the same values. The typed `user` becomes the REST field `address`. Never send the session private key.

{% code title="POST /api/v1/auth/login" %}
```json
{
  "address": "0x1111111111111111111111111111111111111111",
  "sessionPublicKey": "UNCOMPRESSED_SESSION_PUBLIC_KEY_HEX",
  "sessionExpiresAt": 1800604800000,
  "timestamp": 1800000000000,
  "signature": "WALLET_LOGIN_SIGNATURE_HEX"
}
```
{% endcode %}
{% endstep %}
{% step %}
### Wait for success

Use the session key only after the response has `success: true`.

{% code title="Response" %}
```json
{
  "success": true,
  "partnerChainKey": "global:42161",
  "partnerId": "PARTNER_ID",
  "chainId": "CHAIN_ID",
  "sessionExpiresAt": 1800604800000
}
```
{% endcode %}
{% endstep %}
{% endstepper %}

There is no access token. Registration creates the account if needed but does not fund it.

## Server side signing example

This uses `viem`, the `TYPES` above and Node's `fetch`, with no Perps SDK. Put all blocks in one module after `TYPES`, with environment variables from your onboarding values.

### Setup

{% code title="perps-client.js" %}
```javascript
import { randomUUID } from 'node:crypto';
import { sha256, stringToHex, parseUnits } from 'viem';
import { generatePrivateKey, privateKeyToAccount } from 'viem/accounts';

const API_BASE_URL = process.env.API_BASE_URL.replace(/\/$/, '');
const PARTNER_ID = process.env.PARTNER_ID.trim();
const CHAIN_ID = process.env.CHAIN_ID.trim();
const PARTNER_CHAIN_KEY = `${PARTNER_ID}:${CHAIN_ID}`;
const accountWallet = privateKeyToAccount(process.env.ACCOUNT_PRIVATE_KEY);
const user = accountWallet.address;
const sessionPrivateKey = generatePrivateKey();
const session = privateKeyToAccount(sessionPrivateKey);
// Persist sessionPrivateKey and its expiry in your signing service before login.
// Reuse that key for the session; do not regenerate it for each order or worker.
const domain = {
  name: 'ProtocolTEE', version: '1',
  chainId: BigInt(CHAIN_ID),
  verifyingContract: process.env.VERIFYING_CONTRACT,
};
const partnerChainKeyHash = sha256(
  stringToHex(`partner_chain:${PARTNER_ID}:${CHAIN_ID}`),
);
```
{% endcode %}

### REST helper

{% code title="perps-client.js (continued)" %}
```javascript
async function api(path, method = 'GET', body) {
  const response = await fetch(`${API_BASE_URL}${path}`, {
    method,
    headers: {
      'X-Partner-Chain-Key': PARTNER_CHAIN_KEY,
      'Content-Type': 'application/json',
    },
    body: body === undefined ? undefined : JSON.stringify(body),
    signal: AbortSignal.timeout(30_000),
  });
  const text = await response.text();
  let data;
  try { data = JSON.parse(text); } catch { data = { error: text }; }
  if (!response.ok) {
    throw Object.assign(new Error(data.error || `HTTP ${response.status}`), {
      status: response.status,
      code: data.code,
      response: data,
      retryAfter: response.headers.get('Retry-After'),
    });
  }
  return data;
}
```
{% endcode %}

### Sign helper and session registration

{% code title="perps-client.js (continued)" %}
```javascript
function sign(signer, primaryType, message) {
  return signer.signTypedData({
    domain, primaryType,
    types: { [primaryType]: TYPES[primaryType] },
    message: { partnerChainKeyHash, ...message },
  });
}

async function registerSession() {
  const timestamp = Date.now();
  const sessionExpiresAt = timestamp + 7 * 24 * 60 * 60 * 1000;
  const signature = await sign(accountWallet, 'Login', {
    user, sessionPublicKey: session.publicKey,
    sessionExpiresAt: BigInt(sessionExpiresAt),
    timestamp: BigInt(timestamp),
  });
  const result = await api('/api/v1/auth/login', 'POST', {
    address: user, sessionPublicKey: session.publicKey,
    sessionExpiresAt, timestamp, signature,
  });
  if (result.success !== true) throw new Error('Session registration not confirmed');
  return result;
}
```
{% endcode %}

### Build a limit order

{% code title="perps-client.js (continued)" %}
```javascript
// Build only; call after session registration and collateral confirmation.
async function buildLimitOrder() {
  const timestamp = Date.now();
  const quantity = parseUnits('5', 8);
  const apiPrice = parseUnits('2', 6);
  const apiStopPrice = 0n;
  const fields = {
    user, symbol: 'XRPUSDT', orderType: 'LIMIT', side: 'BUY',
    reduceOnly: false, closePosition: false, timeInForce: 'GTC',
  };
  const signature = await sign(session, 'Order', {
    ...fields, quantity,
    price: apiPrice * 1_000_000_000_000n,
    stopPrice: apiStopPrice * 1_000_000_000_000n,
    timestamp: BigInt(timestamp),
  });
  return {
    requestId: randomUUID(),
    order: {
      ...fields, quantity: quantity.toString(),
      price: apiPrice.toString(), stopPrice: apiStopPrice.toString(),
      timestamp, signature,
    },
  };
}
```
{% endcode %}

{% code title="perps-client.js (sequence)" %}
```javascript
// Explicit application sequence (these calls register/submit when uncommented):
// await registerSession();
// const request = await buildLimitOrder();
// Persist request here before submission.
// const result = await api('/api/v1/order', 'POST', request);
```
{% endcode %}

{% hint style="warning" %}
A timeout is an uncertain outcome. For orders, retrying under the **same** `requestId` is safe even with a refreshed timestamp and signature: replay protection compares the economic intent, so the same order never places twice. A **new** `requestId` is a new intent and can open a second order. Cancels and withdrawals have separate rules: a new signature or timestamp there can create a new action. The helper never retries mutations; see [Reliability](reliability.md#request-ids-and-retries).
{% endhint %}

## Mapping REST payloads to signatures

| Action | `primaryType` | Values to sign |
|---|---|---|
| Plain order, standalone TP or SL, or close | `Order` | Account, symbol, exact type and side, quantity, scaled prices, flags, time in force, timestamp |
| Entry with attached TP and SL | `BracketOrder` | Entry fields plus flattened TP and SL fields |
| Cancel | `Cancel` | Account, numeric order ID, timestamp |
| Replace | New `Order` or `BracketOrder` plus `Cancel` | New intent plus separate authorization for the old order |
| Set leverage | `Leverage` | Account, symbol, whole number leverage, timestamp |
| Withdraw | `Withdrawal` | Account, recipient equal to account, amount, `isMax`, timestamp |
| Private subscription | `WebSocketAuth` | Account and timestamp |

- **Price scaling.** Sign every order and bracket price (legs included) at `1e18`. For exact `priceDecimal` and `stopPriceDecimal` strings, parse the same decimal at `1e18` and sign that value; the backend converts the string to the same `1e18` value before verifying. For legacy `1e6` integer fields, multiply by `1e12`; use them only when the price is exactly representable at `1e6`. Nonzero values in both forms must agree. The same applies to the new order in a replacement. Quantity stays `1e8`, withdrawal amounts `1e6`, unused prices zero. Full scales are on [Trading](trading.md#precision).
- **Exact type spelling.** Sign the exact type you submit: `STOP` and `STOP_LOSS_LIMIT` are not interchangeable, nor are `TAKE_PROFIT` and `TAKE_PROFIT_LIMIT`. Never normalize after signing.
- **Any change means a new signature.** Reuse the original timestamp and payload only to resolve or retransmit that same intent within its validity window.

## Bracket signing

Sign `BracketOrder` once and put the same signature in `order.signature` and `order.bracket.bracketSignature`, never a plain `Order` signature. An absent TP or SL leg is type `""`, stop price `0` and price `0` when signed, and omitted from the REST `bracket`. This market entry with market TP and SL uses illustrative prices.

{% code title="bracket.js" %}
```javascript
async function buildBracketEntry() {
  const timestamp = Date.now();
  const quantity = 500_000_000n;
  const tp = 2_200_000n; // legacy HTTP scale 1e6 (exact here)
  const sl = 1_800_000n;
  const scale = 1_000_000_000_000n;
  const fields = {
    user, symbol: 'XRPUSDT', side: 'BUY', orderType: 'MARKET',
    reduceOnly: false, closePosition: false, timeInForce: 'GTC',
  };
  const signature = await sign(session, 'BracketOrder', {
    ...fields, quantity, price: 0n, stopPrice: 0n,
    timestamp: BigInt(timestamp),
    takeProfitType: 'TAKE_PROFIT_MARKET', takeProfitStopPrice: tp * scale,
    takeProfitPrice: 0n,
    stopLossType: 'STOP_MARKET', stopLossStopPrice: sl * scale, stopLossPrice: 0n,
  });
  return {
    requestId: randomUUID(),
    order: {
      ...fields, quantity: quantity.toString(), price: '0', stopPrice: '0',
      timestamp, signature,
      bracket: {
        takeProfit: { orderType: 'TAKE_PROFIT_MARKET', stopPrice: tp.toString(), price: '0', timeInForce: 'GTC' },
        stopLoss: { orderType: 'STOP_MARKET', stopPrice: sl.toString(), price: '0', timeInForce: 'GTC' },
        bracketSignature: signature,
      },
    },
  };
}
```
{% endcode %}

## Cancel signing

{% code title="cancel.js" %}
```javascript
async function buildCancellation(orderId) {
  const timestamp = Date.now();
  const signature = await sign(session, 'Cancel', {
    user, orderId: BigInt(orderId), timestamp: BigInt(timestamp),
  });
  return {
    path: `/api/v1/order/${encodeURIComponent(orderId)}`,
    body: { requestId: randomUUID(), timestamp, signature },
  };
}
// const cancellation = await buildCancellation(savedOrderId);
// Persist cancellation.body, then api(cancellation.path, 'DELETE', cancellation.body).
```
{% endcode %}

To replace instead, put this `Cancel` message's `orderId`, `timestamp` and `signature` in the new order's `replacement` object, alongside its own `Order` or `BracketOrder` signature, and do not submit the cancellation separately. See [Trading](trading.md#replace-a-pending-order-or-protective-exit).
