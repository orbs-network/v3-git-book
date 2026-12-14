---
description: "Integrate Orbs Swap Aggregator swaps over HTTP with https://hub.orbs.network: request a quote, sign its EIP-712 payload, submit it, poll for the transaction hash and confirm the receipt."
---

# API only

Use API only when the SDK cannot run in your environment, or when your app must own every HTTP request, signature, poll and retry. Your app runs the whole sequence: quote, route comparison, wrap and approve, sign, submit, poll and receipt check.

The goal is one successful onchain swap, not just an accepted request. Full endpoint reference: [Swap Aggregator API](../../api/swap-aggregator.md).

{% hint style="warning" %}
This is the legacy Liquidity Hub HTTP flow at `https://hub.orbs.network`, with Permit2 approval. The old docs site, which forwards here, no longer documents an API only swap path: its Liquidity Hub pages now redirect to the Spot swap guide, which quotes and prepares swaps with the SDK through Order Sink. This page is a legacy reference, not a complete alternative to the current [TypeScript SDK](typescript-sdk.md) flow; use the SDK for new integrations. Not verified: whether `hub.orbs.network` is supported for new integrations, the exact `/swap-async` JSON body, and the status response fields.
{% endhint %}

## Before you start

- A connected wallet that signs EIP-712 typed data, and an RPC client on the same chain.
- Real token addresses and decimals, the wrapped native address, and enough input balance and gas.
- JSON HTTP with cancellation and timeouts, response validation, contract reads and writes, and a status poller.
- Partner: the exact lowercase partner ID supplied by Orbs, or `"external"`. Never derive it from your app name or hostname.

There is one public API origin: `https://hub.orbs.network`. Hard code it, use it for every supported chain, and pass the active `chainId` in each endpoint's query string. Do not accept an origin from user input. Send and receive JSON.

## Fetch a quote

Send `POST /quote?chainId={chainId}` when the swap input changes. Apply a 10 second timeout, abort obsolete requests when the account, chain, pair or amount changes, debounce typed amounts by about 300 ms, and refresh an active quote about every 10 seconds.

`inToken` must be an ERC-20 address. If the user picked the native token, quote the wrapped token and wrap funds before submission.

| Request field | Required | Meaning |
| --- | --- | --- |
| `inToken` | Yes | ERC-20 source token. Use the wrapped token address for native currency. |
| `outToken` | Yes | Destination token address. |
| `inAmount` | Yes | Source amount as an integer base unit string. |
| `outAmount` | Recommended | Your DEX route's slippage adjusted minimum output. Send `"-1"` when none is available yet. |
| `user` | For execution | Connected account, such as Wagmi's `useAccount()`. |
| `slippage` | Yes | Percentage tolerance, such as `0.5` for 0.5%. |
| `partner` | Yes | Lowercase partner ID supplied by Orbs, otherwise `"external"`. |
| `qs` | No | URI encoded source page query or hash, for diagnostics. Send `""` when unavailable. |
| `sessionId` | No | Previous session when refreshing the same account, pair and amount. |

Request `outAmount` is your DEX minimum; response `outAmount` is the quoted output. Never treat the two as the same value.

{% code title="quote.sh" %}
```bash
curl -s -X POST "https://hub.orbs.network/quote?chainId=$CHAIN_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "inToken": "<ERC-20 source token>",
    "outToken": "<destination token>",
    "inAmount": "1250000",
    "outAmount": "-1",
    "user": "<connected account>",
    "slippage": 0.5,
    "partner": "external",
    "qs": ""
  }'
```
{% endcode %}

Here `"1250000"` is 1.25 tokens of a 6 decimal token. Use token aware decimal parsing, never floating point multiplication.

### Response fields

Reject a non 2xx or non JSON response. Keep the response as one opaque quote: `serializedOrder`, `eip712`, `permitData`, `qs`, `exchange`, `sessionId` and `timestamp` must reach submission unchanged.

- **Amounts:** `inToken`, `outToken`, `inAmount`, `outAmount` (display only), `minAmountOut` (executable minimum, use it for route selection).
- **Identity:** `user`, `slippage`, `partner`, `exchange`, `sessionId`, `qs`.
- **Execution:** `serializedOrder` (opaque solver order), `eip712` (wallet ready payload with `domain`, `types`, `primaryType`, `message`), `permitData` (legacy Permit2 form, keep it but sign `eip712`).
- **Gas and diagnostics:** `userMinOutAmountWithGas`, `outAmountWsMinusGas`, `outAmountWS`, `gasAmountOut`, `referencePrice`, `amountOutUI` (never for route selection), `inTokenUsd`, `outTokenUsd`, `timestamp` (milliseconds), `error`.

Validate required string and integer fields and both typed data forms, and check that the returned `partner`, tokens, `inAmount` and `user` match your request.

## Compare routes

Only if you also run a DEX router. Request both routes with the same tokens, amount, account, chain and slippage, then compare the Swap Aggregator `quote.minAmountOut` with your router's slippage adjusted minimum, both as integer strings in output token base units. Pick the higher one. If your route wins, execute it and do not ask for a signature.

## Sign and submit

{% stepper %}
{% step %}
### Wrap and approve

Wrap native input first and quote again with the wrapped address. Read the input token allowance with Permit2 as spender (`0x000000000022D473030F116dDEE9F6B43aC78BA3`). If it is below `quote.inAmount`, approve and wait for a successful receipt before signing.
{% endstep %}
{% step %}
### Refresh and sign

Pause background quote polling. Right before signing, compare `Date.now()` with `quote.timestamp`; after 60 seconds, fetch a fresh quote and use it from here on. Sign `quote.eip712` exactly as returned, with the same account you sent as `user`.
{% endstep %}
{% step %}
### Submit

Send the complete, unchanged quote with the wallet `signature` to `POST /swap-async?chainId={chainId}`. Add `dexTx` only when you have router calldata that must be passed along. The exact JSON body is not verified for this legacy flow.
{% endstep %}
{% step %}
### Poll for the transaction hash

At the same time, poll `POST /swap/status/{sessionId}?chainId={chainId}` with `{ user }`. If submission returns `txHash`, use it at once; otherwise use the hash found by polling. Racing both returns the first hash while still surfacing submission errors. The status response fields are not verified for this legacy flow.
{% endstep %}
{% step %}
### Confirm the receipt

A `txHash` means a transaction was submitted, not that it succeeded. Read the receipt on the active chain and retry after a short delay if it is not there yet. The swap is complete when `receipt.status` is `"success"`.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Never repeat a signed submission automatically, and never start a DEX fallback after a submission that may have been accepted. Disable duplicate clicks and keep the session ID and any hash until the swap is resolved.
{% endhint %}

## Errors and recovery

- **Timeout or network failure on quote:** abort or retry at most twice, then let your DEX route continue.
- **`"not supported"` or `"tns"` (unsupported token), `"no liquidity"`, `"ldv"` (value too low):** stop automatic retries until the inputs change or a later quote cycle starts.
- **The Swap Aggregator does not beat your route:** execute your route; ask for no signature.
- **User rejects wrap, approval or signature:** stop and say which action was cancelled.
- **Submission validation error:** show the service error and require a completely fresh quote before retrying.
- **Status or receipt timeout:** keep the session ID and hash, and check the receipt again on the active chain. A timeout is not proof that no swap happened.

If your app cannot own every item above, use the [TypeScript SDK](typescript-sdk.md) instead.

## Next

- [Swap Aggregator API reference](../../api/swap-aggregator.md)
- [Swap Aggregator overview](../swap-aggregator.md)
- [Errors](../../errors.md)
