---
description: "Add Orbs Swap Aggregator swaps to any JavaScript or TypeScript app with @orbs-network/spot-ui: quote, compare with your route, prepare, sign and submit, then track the order until it completes."
---

# TypeScript SDK

This guide adds Orbs Swap Aggregator swaps with `@orbs-network/spot-ui`, the framework neutral dSPOT SDK. It has no React or wallet library dependency: your app keeps its route selection, wallet, quote state, review modal and progress UI. React apps can import the same client from `@orbs-network/spot-react` without a provider.

You are done when a reviewed quote is signed, accepted, and its order reaches `OrderStatus.Completed`.

## What you need

- A connected wallet that can sign EIP-712 typed data and send transactions, with RPC reads on the same chain.
- Real token addresses and decimals, plus the chain's wrapped native token address. Protocol inputs are always ERC-20.
- Your DEX partner ID, or `Partners.External` (`"external"`) if you do not have one. See [Partner ID](../../partner-id.md).
- A modern browser or Node.js 18+ with `fetch`, `AbortController` and `BigInt`.

## Build the swap flow

{% stepper %}
{% step %}
### Install the SDK

Use the package manager your app already uses and pin a concrete version (2.2.6 at the time of writing) rather than upgrading blindly. Import only from the package root.

```bash
npm install @orbs-network/spot-ui
```
{% endstep %}
{% step %}
### Create one client per partner and chain

`createClient` loads and validates the protocol configuration and exposes `spenderAddress`. Cache it in your data layer, create a new one when the chain changes, and keep a failed initialization retryable.

{% code title="client.ts" %}
```ts
import { createClient, Partners } from "@orbs-network/spot-ui";

const client = await createClient(Partners.External, chainId);
```
{% endcode %}
{% endstep %}
{% step %}
### Fetch a quote

Send the actual pair with exactly one positive base unit amount, `inAmount` or `outAmount`. Slippage is a percentage from 0 to 50 (`0.5` means 0.5%). Before the wallet connects, `user` can be the preview address `0x0000000000000000000000000000000000000001`.

{% code title="quote.ts" %}
```ts
const quote = await client.getQuote({
  inToken,
  outToken,
  inAmount,
  user: accountOrPreviewAddress,
  slippage: 0.5,
  dexMinAmountOut, // Optional local comparison threshold for input quotes; not sent.
  signal: quoteController.signal,
});
```
{% endcode %}

Show `quote.request.inAmount`, `quote.netAmountOut` and `quote.minimumAmountOut` with your own formatter. `minimumAmountOut` already includes the slippage: do not apply it twice. Cancel obsolete requests when the account, chain, pair or amount changes.

For an output target, call `getQuote` with `outAmount` and no `inAmount`. The server resolves the fixed spend into `quote.request.inAmount` and keeps the original target in `quote.requestedOutAmount`; the protected minimum must cover that target. Capture the resolved input before wrapping, approval and preparation, since execution never increases it. This output-target quote is a different contract from a router's `tradeType: "exact-output"`, which `isSwapSupported` still rejects. With an output target, `dexMinAmountOut` may only be omitted or `"-1"`.
{% endstep %}
{% step %}
### Compare with your route

If you run a router, compare matching protected minimums and keep your route when the Swap Aggregator does not beat it. `isSwapSupported` returns false for cases the swap flow does not cover, such as exact output router trades.

{% code title="spot-route.ts" %}
```ts
if (!isSwapSupported({ ...params, swapperAddress: params.account })) return undefined;
const quote = await params.client.getQuote({ /* as above */ });
if (params.dexMinimumOutputRaw !== undefined &&
  BigInt(quote.minimumAmountOut) <= BigInt(params.dexMinimumOutputRaw)) return undefined;
return { quote };
```
{% endcode %}
{% endstep %}
{% step %}
### Wrap and approve

Read the allowance for `client.spenderAddress` (the RePermit contract) first. `ApprovalRequest.amount` is the exact required input; `approvalAmount` is a suggested cap that defaults to the maximum uint256, and approving the exact amount is fine. Wrap native input if needed, approve only if the allowance is below the exact input (`quote.request.inAmount`), wait for each receipt, then read the allowance again. These are normal transactions that need gas.
{% endstep %}
{% step %}
### Prepare, sign and submit

Call `prepareSwap` right after the prerequisites, show `prepared.quote` as the final review, then sign the typed data unchanged and submit it once with the original signature.

{% code title="execute-swap.ts" %}
```ts
const prepared = await client.prepareSwap({
  quote: reviewedQuote,
  account,
  signal: executionController.signal,
});
const { signerAddress, typedData } = prepared.signingRequest;
const signature = await walletClient.signTypedData({ ...typedData, account: signerAddress });
const acceptedOrder = await client.submitSwap(prepared.order, signature, {
  signal: executionController.signal,
});
```
{% endcode %}
{% endstep %}
{% step %}
### Track the order until it completes

`submitSwap` sends one POST with a 30 second timeout and returns the accepted order; it does not confirm a fill. Poll with one cancellable loop and show success only at `OrderStatus.Completed`.

{% code title="track.ts" %}
```ts
const current = await client.getOrder({
  orderId: acceptedOrder.id,
  signal: statusController.signal,
});
```
{% endcode %}
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Never split the signature into `{ v, r, s }`, normalize it or edit the order after signing. Submit the exact `prepared.order` with the wallet's original hex signature.
{% endhint %}

## USD prices and slippage

Standalone `getTokenUsd({ tokenAddress, chainId, signal })` returns USD per whole token as a decimal string, with no client needed. Use the wrapped token address for native input. Each call makes a fresh request to the default production price service and throws `PRICE_LOOKUP_FAILED` or `INVALID_RESPONSE` on failure; your app owns the timeout and fallback.

For automatic slippage, compute the total trade value in USD with your decimal library, then call the synchronous `getSwapSlippage({ amountUsd, slippage })`. Trades worth $100 or less use at least 1%, without lowering a higher DEX baseline; larger trades keep the baseline. A user's custom slippage skips the helper and goes straight into the quote.

{% code title="slippage.ts" %}
```ts
import { getTokenUsd, getSwapSlippage } from "@orbs-network/spot-ui";

const unitPriceUsd = await getTokenUsd({ tokenAddress: inToken, chainId, signal })
  .catch(() => undefined);
// toTotalUsd: your decimal library, never JavaScript Number.
const amountUsd = unitPriceUsd && toTotalUsd(inAmount, inDecimals, unitPriceUsd);
const { slippagePercent } = getSwapSlippage({ amountUsd, slippage: dexSlippage });
```
{% endcode %}

## How quote freshness works

At `prepareSwap`, the SDK reuses the reviewed quote if it is 0 to 20 seconds old. An older quote is refreshed with the same fixed input, so spending never increases. If the refreshed protected minimum falls below the reviewed floor, preparation rejects with `QUOTE_MINIMUM_DECREASED` and the user must review again.

Each swap signs one limit trade, no trigger and a three minute lifetime from preparation. The SDK converts the reviewed quote slippage percentage into integer basis points in the signed `witness.slippage`: `0.5` percent becomes `50` bps, and `2.345` percent rounds to `235` bps. The quoted `minimumAmountOut` stays unchanged in the signed `witness.output.limit`. Sign the prepared payload unchanged: do not replace the signed tolerance with a fixed value or apply slippage to the minimum again.

## Errors and recovery

- **Quote errors:** `QuoteError` keeps `kind`, HTTP `status`, server `code` and `retryable`. Handle an empty offer separately from network or venue errors, and let your own route continue.
- **SDK errors:** `SpotError.code` classifies preparation, protocol, submission and lookup failures. Wallet errors keep your wallet library's own contract.
- **Rejected wallet prompt:** stop the attempt, keep the form values, and let the user retry. Wrapping or approval may already have succeeded, so reread balances.
- **Lost submission response:** acceptance is unknown. Keep the prepared order and original signature, check `getOrder` if you have an ID, otherwise match the signed order in `client.getOrders({ account })`. Do not repeat the POST, open another signing prompt or run your DEX fallback until this is resolved.

More cases: [Errors](../../errors.md).

## Migrating from the Liquidity Hub SDK

The old docs site, which forwards here, now redirects its Liquidity Hub pages to the Spot swap guide. For coding agents, the package ships a migration skill at `node_modules/@orbs-network/spot-ui/dist/integration-skills/liquidity-hub-to-spot-swap-migration/SKILL.md` (repository copy: [liquidity-hub-to-spot-swap-migration](https://github.com/orbs-network/spot-ui/tree/master/skills/liquidity-hub-to-spot-swap-migration)).

`@orbs-network/liquidity-hub-sdk` is deprecated. Its Permit2 spender, payload, signature and transaction hash result cannot be reused with `spot-ui`. Install `@orbs-network/spot-ui`, approve `client.spenderAddress` instead of Permit2, replace `swap(quote, signature)` with `prepareSwap` then `submitSwap`, and track `getOrder` instead of waiting for a transaction hash. Keep your route comparison, balance and gas policy, and UI.

## Check that it works

Run one swap on a funded development wallet: start with too little allowance and expect approval, its receipt, the signature prompt, acceptance and then `OrderStatus.Completed`, in that order. Then reject a signature, switch chain before signing and let a quote age past 20 seconds, and check that nothing invalid is submitted. Live runs spend tokens and gas.

## Next

- [Swap Aggregator API only](api.md)
- [Agent skill](../../ai/skill.md): the version matched `spot-swap-integration` skill ships inside the package under `dist/integration-skills/`
- [Playground](../../playground.md)
- Partner activation or missing configuration: [Orbs support on Telegram](https://t.me/dTWAPSupportGroup)
