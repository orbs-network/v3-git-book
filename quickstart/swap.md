---
description: "Get an Orbs Swap Aggregator quote with @orbs-network/spot-ui, sign it once in the user's wallet and track the swap until it fills."
---

# Quickstart: your first swap

Swap Aggregator (formerly Liquidity Hub) is the dSPOT order type for a swap from a current quote. Your app keeps its inputs, wallet and review screen; `@orbs-network/spot-ui` 2.2.6 quotes, prepares the signing payload and submits. React apps can import the same functions from `@orbs-network/spot-react` without a provider.

{% hint style="info" %}
`@orbs-network/liquidity-hub-sdk` is deprecated; npm points to `@orbs-network/spot-ui`. Its flow (`createClient({ chainId, partner })`, Permit2 approval, `executeLiquidityHubSwap()`) is not compatible: do not reuse its spender, payload, signature or hash result.
{% endhint %}

## What you need

- **A wallet** that signs EIP-712 typed data and sends transactions, with RPC reads on the same chain.
- **Token data:** input and output addresses and decimals, plus the wrapped native token address.
- **A partner ID:** yours, or `Partners.External` (`"external"`). See [Get a partner ID](../partner-id.md).
- **A runtime** with `fetch`, `AbortController` and `BigInt` (modern browser or Node.js 18+).

Chain coverage is confirmed per partner during onboarding; a listed chain does not guarantee a quote for every pair or amount.

## Build the swap

{% stepper %}
{% step %}
### Install the SDK

```bash
npm install @orbs-network/spot-ui
```
{% endstep %}
{% step %}
### Create one client per partner and chain

`createClient` loads the protocol configuration and exposes `spenderAddress`, the ERC-20 approval spender. Create a new client when partner or chain changes; failed initialization can be retried.

{% code title="spot-client.ts" %}
```ts
import { createClient, Partners } from "@orbs-network/spot-ui";

// Use your DEX partner ID if Orbs gave you one.
export function getSpotClient(chainId: number) {
  return createClient(Partners.External, chainId);
}
```
{% endcode %}
{% endstep %}
{% step %}
### Request a quote

Send amounts as integer base unit strings and slippage as a percentage from 0 through 50 (`0.5` means 0.5%). A native input uses the wrapped token address. `quote.minimumAmountOut` is authoritative: show it unchanged and do not apply slippage twice.

{% code title="quote.ts" %}
```ts
const quote = await client.getQuote({
  inToken,
  outToken,
  inAmount, // integer base units, for example "1250000" for 1.25 USDC
  user: accountOrPreviewAddress,
  slippage: 0.5,
  dexMinAmountOut, // Optional local comparison threshold for input quotes; not sent.
  signal: quoteController.signal,
});
```
{% endcode %}

Quote requests require `user`. Before a wallet connects, previews can use `0x0000000000000000000000000000000000000001`.
{% endstep %}
{% step %}
### Wrap and approve

Read the allowance for `client.spenderAddress` first, wrap native input if needed, approve when the allowance is below `quote.request.inAmount`, and wait for each successful receipt. Your wallet runs these normal gas transactions. The required allowance is the exact input; approving more (up to a standing maximum) is a host policy choice.

{% code title="prepare-funds.ts" %}
```ts
const amount = BigInt(quote.request.inAmount);
const token = quote.request.inToken;
let allowance = await wallet.getAllowance(token, client.spenderAddress);
if (wallet.inputIsNative) {
  await wallet.wrapNativeToken(quote.request.inAmount); // resolves after the receipt
}
if (allowance < amount) {
  await wallet.approveToken(token, client.spenderAddress, quote.request.inAmount);
  allowance = await wallet.getAllowance(token, client.spenderAddress);
}
if (allowance < amount) throw new Error("Confirmed approval is still insufficient");
```
{% endcode %}
{% endstep %}
{% step %}
### Prepare, sign and submit

Call `prepareSwap` after the wrap and approval receipts. It reuses a quote aged 0 to 20 seconds and otherwise refreshes it for the same input; if the new minimum is below the reviewed one, it rejects with `QUOTE_MINIMUM_DECREASED` and the user must review again.

{% code title="submit-swap.ts" %}
```ts
const prepared = await client.prepareSwap({ quote, account, signal });
const { signerAddress, typedData } = prepared.signingRequest;
const signature = await walletClient.signTypedData({
  ...typedData,
  account: signerAddress,
});
const accepted = await client.submitSwap(prepared.order, signature, { signal });
```
{% endcode %}
{% endstep %}
{% step %}
### Track the swap until it fills

`submitSwap` resolves on acceptance, not fill. Poll `getOrder` in one cancellable loop (it can briefly return nothing while indexing) and show success only at `OrderStatus.Completed`.

{% code title="track-swap.ts" %}
```ts
import { OrderStatus } from "@orbs-network/spot-ui";

const current = await client.getOrder({ orderId: accepted.id, signal });
if (current?.status === OrderStatus.Completed) {
  // Show "Swap complete" and refresh balances.
}
```
{% endcode %}
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Sign `prepared.signingRequest.typedData` unchanged and submit the wallet's original hex signature. Every swap signs one limit trade with a three minute lifetime. The SDK converts the reviewed quote slippage percentage into integer basis points in the signed `witness.slippage`: `0.5` percent becomes `50` bps, and `2.345` percent rounds to `235` bps. The quoted `minimumAmountOut` stays unchanged in the signed `witness.output.limit`. so the contract refuses a fill below it. Do not substitute a fixed tolerance or apply slippage to the minimum again. Editing the payload after signing invalidates it.
{% endhint %}

## Keep your DEX route as the fallback

Quote Swap Aggregator as one more candidate in your router's quote cycle, compare protected minimums in output base units, and keep your route when the Orbs quote is missing or not better. The [router example](https://github.com/orbs-network/spot-ui/blob/master/skills/spot-swap-integration/assets/spot-router-swap-example.ts) shows this with `isSwapSupported` and `quoteSpotRoute`.

Never start a fallback while a submission is uncertain: keep the prepared order, signature and any accepted order, and check `getOrder` or account history first.

## Check that it works

Use a funded development wallet and a small amount (real tokens and gas).

1. The quote shows the actual input, net output, slippage and unchanged `minimumAmountOut`.
2. With too little allowance you see approval, its receipt, the signature prompt and submission, in that order. With enough allowance, approval is skipped.
3. The order reaches `OrderStatus.Completed` and balances refresh.
4. Rejecting the signature, switching chain before signing or letting a quote go stale submits nothing.

Or try the flow first in the [developer playground](https://swap.orbs.network/dev).

## Next

- [Swap Aggregator TypeScript SDK](../dspot/swap-aggregator/typescript-sdk.md): output target quotes, errors and recovery.
- [Swap Aggregator API only](../dspot/swap-aggregator/api.md): the HTTP flow without the SDK.
- [Agent skill](../ai/skill.md): the `spot-swap-integration` skill lets a coding agent wire this flow into your app.
