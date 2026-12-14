---
description: "The Orbs Swap Aggregator API (formerly Liquidity Hub) returns a wallet bound swap quote, accepts the signed quote and reports the transaction hash."
---

# Swap Aggregator API

The Swap Aggregator (formerly Liquidity Hub) is the dSPOT best price swap service: request a quote, sign its EIP-712 payload, submit the unchanged quote with the signature, then poll for the transaction hash. Wallet steps are in [Swap Aggregator: API only](../dspot/swap-aggregator/api.md).

{% hint style="info" %}
Legacy reference, not a complete alternative to the Spot SDK. The old docs site, which forwards here, no longer documents this API; new swap integrations use the [TypeScript SDK](../dspot/swap-aggregator/typescript-sdk.md). Not verified: support for new integrations on `hub.orbs.network`, the exact `/swap-async` body and the status response fields.
{% endhint %}

## Base URL and conventions

All requests go to `https://hub.orbs.network` for every chain, with the active chain as the `chainId` query parameter. JSON in and out (`Content-Type` and `Accept: application/json`). No API key is documented. Chain coverage is confirmed per partner during onboarding; see [Supported chains](../chains.md).

The input token must be an ERC-20: for native currency, quote with the wrapped token address and wrap before submitting. The signature is a Permit2 signature; the documented example uses Permit2 at `0x000000000022D473030F116dDEE9F6B43aC78BA3` as the allowance spender.

## POST /quote

Returns a wallet bound quote with a ready to sign `eip712` payload. Send it when the swap input changes, with a 10 second timeout.

| Parameter | In | Required | Meaning |
| --- | --- | --- | --- |
| `chainId` | query | Yes | Active chain ID. |
| `inToken` | body | Yes | ERC-20 source token. Use the wrapped token address for native currency. |
| `outToken` | body | Yes | Destination token address. |
| `inAmount` | body | Yes | Source amount as an integer base unit string. |
| `outAmount` | body | Recommended | Host DEX route's slippage adjusted minimum output. Send `"-1"` when no DEX minimum is available yet. |
| `user` | body | Required for execution | Connected account. |
| `slippage` | body | Yes | Percentage tolerance, such as `0.5` for 0.5%. |
| `partner` | body | Yes | Partner ID supplied by Orbs, otherwise `"external"`. |
| `qs` | body | No | URI encoded source page query or hash, for diagnostics. Empty string when unavailable. |
| `sessionId` | body | No | Previous session when refreshing the same account, pair and amount. |

{% code title="quote-request.sh" %}
```bash
curl --request POST \
  --url 'https://hub.orbs.network/quote?chainId=137' \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/json' \
  --data '{
    "inToken": "0x1111111111111111111111111111111111111111",
    "outToken": "0x6666666666666666666666666666666666666666",
    "inAmount": "1000000000000000000",
    "outAmount": "2480000000",
    "user": "0x5555555555555555555555555555555555555555",
    "slippage": 0.5,
    "qs": "%3FinputCurrency%3D0x1111%26outputCurrency%3D0x6666",
    "partner": "external"
  }'
```
{% endcode %}

Illustrative response; `permitData` and `eip712` are shortened (each is a full Permit2 typed data object; `eip712` has `domain`, `types`, `primaryType` and `message`).

{% code title="quote-response.json (excerpt)" %}
```json
{
  "inToken": "0x1111111111111111111111111111111111111111",
  "outToken": "0x6666666666666666666666666666666666666666",
  "inAmount": "1000000000000000000",
  "outAmount": "2495000000",
  "user": "0x5555555555555555555555555555555555555555",
  "slippage": 0.5,
  "qs": "%3FinputCurrency%3D0x1111%26outputCurrency%3D0x6666%26swapType%3D1",
  "partner": "external",
  "exchange": "lh",
  "sessionId": "example-session_137",
  "serializedOrder": "0x1234",
  "permitData": { /* domain, types, values (legacy) */ },
  "eip712": { /* domain, types, primaryType, message */ },
  "outAmountWS": "2495000000",
  "outAmountWsMinusGas": "2494000000",
  "minAmountOut": "2482525000",
  "amountOutUI": "-1",
  "inTokenUsd": 2500,
  "outTokenUsd": 1,
  "gasAmountOut": "1000000",
  "referencePrice": "2495000000",
  "userMinOutAmountWithGas": "2482525000",
  "timestamp": 1788217200000
}
```
{% endcode %}

- `minAmountOut`: the executable minimum output, the only field to compare against a DEX route.
- `outAmount`: the quoted output, not the request's DEX minimum.
- `eip712`: pass unchanged to the wallet's typed data signer. `permitData` is legacy only.
- `serializedOrder`, `qs`, `exchange`, `sessionId`, `timestamp`: opaque, submit unchanged. `timestamp` is in milliseconds; refresh a quote older than 60 seconds before signing.

## POST /swap-async

Submits the complete, unchanged quote with the wallet `signature`. The response may already contain `txHash`; if not, get it from `POST /swap/status/{sessionId}`.

| Parameter | In | Required | Meaning |
| --- | --- | --- | --- |
| `chainId` | query | Yes | Same chain as the quote. |
| quote fields | body | Yes | Every field of the quote response, unchanged. |
| `signature` | body | Yes | Wallet signature over the quote's `eip712` payload. |
| `dexTx` | body | No | Host router calldata, only when required. |

{% code title="submit-swap.ts (excerpt)" %}
```ts
const response = await fetch(
  `https://hub.orbs.network/swap-async?chainId=${chainId}`,
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Accept: "application/json",
    },
    body: JSON.stringify({ ...quote, signature }),
  },
);
const result = (await response.json()) as { error?: string; txHash?: Hash };
```
{% endcode %}

Response: `{ error?: string; txHash?: Hash }`. A non 2xx status or an `error` is a failure: require a fresh quote before retrying, and never repeat a signed submission automatically.

## POST /swap/status/{sessionId}

Returns the transaction hash for a submitted session. Start polling at the same time as the submission and use whichever returns `txHash` first.

| Parameter | In | Required | Meaning |
| --- | --- | --- | --- |
| `sessionId` | path | Yes | `sessionId` from the quote. |
| `chainId` | query | Yes | Same chain as the quote. |
| `user` | body | Yes | The account that signed the quote. |

{% code title="submit-swap.ts (excerpt)" %}
```ts
const response = await fetch(
  `https://hub.orbs.network/swap/status/${sessionId}?chainId=${chainId}`,
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Accept: "application/json",
    },
    body: JSON.stringify({ user: account }),
    signal,
  },
);
const status = await response.json();
```
{% endcode %}

The reference client reads `txHash` (present once a transaction is sent) and `error`, polling every 2 seconds for up to 30 attempts. A `txHash` only means a transaction was sent: report success only when the receipt has `receipt.status` `"success"`.

## Errors and retries

| Failure | What to do |
| --- | --- |
| Quote timeout or network error | Abort the obsolete request or retry at most twice, then let the host DEX route continue. |
| `"not supported"`, `"tns"`, `"no liquidity"` or `"ldv"` | Stop automatic retries until the quote inputs change or a later quote cycle starts. |
| Swap Aggregator does not beat the DEX | Execute the DEX route; do not ask for a signature. |
| Submission validation error | Show the service error and require a fresh quote before retrying. |
| Status or receipt timeout | Keep the `sessionId` and any `txHash`, then check the receipt again. |

Rate limits are not published; ask the Orbs team through [Get help](../help.md) before sending production traffic. See [Errors and recovery](../errors.md) for the shared dSPOT error guide.
