---
description: "The Orbs dSPOT React SDK, @orbs-network/spot-react, adds limit, TWAP, stop loss and take profit orders to a React app. It supplies order state and hooks; your app supplies the controls, wallet and market data."
---

# React SDK

`@orbs-network/spot-react` is headless: it holds the order form, validation, execution and history state for the four dSPOT order types (limit, TWAP, stop loss, take profit). Your React app keeps its own token selectors, amount input, wallet and quote. Follow the sections in order to create one order, track its fills in history and cancel an open order.

Creating an order does not mean the trade has filled. Show "Order created" on acceptance, then read fills from history. Swaps do not use the provider: they call `client.prepareSwap()` and `client.submitSwap()` directly.

## Before you start

Have these values from your app before you connect the SDK:

- **Wallet and chain:** a connected account and chain, with RPC reads and wallet transactions on that same chain.
- **Tokens:** input and output token addresses and decimals, plus the chain's wrapped native token.
- **Market data:** the input token balance, gas balance, a current quote for the full input amount, and token USD prices.
- **Partner:** your existing DEX partner enum, or `Partners.External`. See [Partner config and fees](partner-config.md).

Set a finite **positive** `minTradeSizeUsd`, chosen by your app's minimum trade policy (for example `10`, `25` or `50`); there is no SDK default. It is the minimum USD amount for each individual trade, not the total order. For TWAP, each smaller trade must meet it.

Working examples: the [React SDK example in spot-ui](https://github.com/orbs-network/spot-ui/tree/master/apps/web/components/spot) (form, submission, history and cancel components), the [provider setup example](https://github.com/orbs-network/spot-ui/blob/master/apps/web/components/spot/spot-form.tsx), and the [example app](https://orbs-spot.vercel.app/?devMode=true).

## Install the SDK

Use the package manager your app already uses. `spot-react` includes `spot-ui` and re-exports its public functions and types, so one package is enough. `@orbs-network/swap-ui` and `@radix-ui/react-dialog` are optional: install them only if you copy the full dialog example.

{% tabs %}
{% tab title="npm" %}

```bash
npm install @orbs-network/spot-react@latest
# Optional UI helper:
npm install @orbs-network/swap-ui@latest @radix-ui/react-dialog
```

{% endtab %}
{% tab title="pnpm" %}

```bash
pnpm add @orbs-network/spot-react@latest
# optional: pnpm add @orbs-network/swap-ui@latest @radix-ui/react-dialog
```

{% endtab %}
{% tab title="yarn" %}

```bash
yarn add @orbs-network/spot-react@latest
# optional: yarn add @orbs-network/swap-ui@latest @radix-ui/react-dialog
```

{% endtab %}
{% endtabs %}

- The host must provide React `^18 || ^19`. Zustand is internal; Viem, Wagmi and Ethers are not package dependencies.
- The package publishes a `"use client"` entry for the Next.js App Router.
- Adapt the wallet library your DEX already uses through `walletInteractions`. The spot-ui example app does this with Wagmi and Viem.
- The copied dialog UI also imports `lucide-react` for icons.

This page documents `spot-react` 2.2.6. If your app still uses the 2.1.x names, see [Upgrading from 2.1.x](#upgrading-from-21x).

## Configure AdvancedOrdersProvider

Mount one `AdvancedOrdersProvider` around the form, the submission dialog and the history list. Keep all of them in the same React tree, and memoize adapted tokens, `marketQuote`, wallet interactions and callbacks by their real dependencies.

{% code title="advanced-order-form.tsx" %}
```tsx
import { AdvancedOrdersProvider, type OrderType, Partners } from "@orbs-network/spot-react";
// ... useDexSpotAdapter(), adapted tokens, marketQuote, walletInteractions, callbacks, ErrorFallback

export function AdvancedOrderForm({ orderType }: { orderType: OrderType }) {
  return (
    <AdvancedOrdersProvider
      partner={Partners.External}
      orderType={orderType}
      inputAmountUi={dex.inputAmountUi}
      priceProtectionPercent={3}
      minTradeSizeUsd={10}
      marketQuote={marketQuote}
      walletInteractions={walletInteractions}
      chainId={dex.chainId}
      account={dex.account}
      inputToken={inputToken}
      outputToken={outputToken}
      wrappedNativeToken={wrappedNativeToken}
      inputBalanceRaw={dex.inputBalanceRaw}
      inputTokenUsdPrice={dex.inputTokenUsdPrice}
      outputTokenUsdPrice={dex.outputTokenUsdPrice}
      callbacks={callbacks}
      errorFallback={ErrorFallback}
      displayFeePercent={0.25}
    >
      <SpotFormContent />
    </AdvancedOrdersProvider>
  );
}
```
{% endcode %}

### AdvancedOrdersProvider props

| Prop | Contract |
| --- | --- |
| `partner` | Required `Partners` value. Use `Partners.External` unless Orbs provides another member. |
| `orderType` | Required `OrderType`: `TWAP`, `LIMIT`, `STOP_LOSS` or `TAKE_PROFIT`. |
| `inputAmountUi` | Required user facing input decimal string. |
| `priceProtectionPercent` | Required percentage; `3` means 3% (300 bps), not swap slippage. |
| `minTradeSizeUsd` | Required minimum USD amount for each individual trade. A finite positive value set by your app; there is no SDK default. For TWAP it applies to each smaller trade. |
| `marketQuote` | Required `{ quotedOutputAmountRaw?, isLoading?, noLiquidity? }` for the current DEX quote. |
| `walletInteractions` | Required six method wallet adapter. |
| `wrappedNativeToken` | Required host provided `Token`; pass `undefined` only before a chain is known. |
| `inputBalanceRaw` | Required raw balance; pass `undefined` while disconnected or loading. |
| `inputTokenUsdPrice` | Required one token USD value; pass `undefined` while loading. |
| `chainId`, `account` | Current connected wallet chain and address. |
| `inputToken`, `outputToken` | Adapted selected token metadata. |
| `outputTokenUsdPrice` | Optional one token output USD value used for display. |
| `displayFeePercent` | Optional display estimate only; it does not collect or subtract fees. |
| `callbacks` | Optional lifecycle and controlled field observers. |
| `overrides` | Optional initial editable state under `overrides.state`. |
| `supportLegacyOrders` | Include supported v1 history alongside current v2 orders. |
| `apiUrl`, `disableAnalytics` | Optional trusted order service URL (omit for production) and a switch for SDK telemetry (defaults to `false`). |
| `errorFallback` | Host styled, retryable UI for client initialization and calculation or render failures. It receives `SpotErrorFallbackProps`: `error`, `retry` and `isRetrying`. |

How the provider behaves:

- `marketQuote.quotedOutputAmountRaw` is the raw output of the current DEX quote for the complete `inputAmountUi`, not a per token price. Omit stale output, keep `isLoading: true` until the current quote arrives, and set `noLiquidity` only for the active amount and pair.
- Changing the order type or token pair reapplies form defaults. Changing the partner or chain reconfigures only the resources whose keys changed. An active execution keeps a frozen snapshot of the form, tokens, account and chain.
- Client initialization is retried twice. After that the provider keeps children mounted and renders `errorFallback` alongside them; `retry()` fetches the configuration again.
- For native input, the SDK uses `wrappedNativeToken`: your `shouldWrap()` decides whether `wrapNativeToken()` runs, and the order is signed with the wrapped ERC-20 address. `spot-react` has no network registry, so chain labels and explorer URLs stay in your app.

Checkpoint: render the provider with the connected account, active chain, real tokens, balance and quote. Loading or missing data must keep submission disabled, and a configuration failure must show a retry action.

## Implement wallet interactions

`walletInteractions` needs six methods: `shouldWrap`, `wrapNativeToken`, `shouldApprove`, `approveToken`, `signOrder` and `cancelOrder`. The two checks return a boolean or a promise; `false` skips that step. Wrap, approve and cancel are transactions: wait for a successful receipt, throw on revert, then return the hash.

{% code title="use-wallet-interactions.ts" %}
```ts
import { useMemo } from "react";
import type { WalletInteractions } from "@orbs-network/spot-react";

export function useWalletInteractions(dexWallet: DexWallet, inputIsNative: boolean) {
  return useMemo<WalletInteractions>(() => ({
    shouldWrap: () => inputIsNative,
    wrapNativeToken: async (amountRaw) => {
      const txHash = await dexWallet.wrapNativeToken(amountRaw);
      await dexWallet.waitForReceipt(txHash);
      return txHash;
    },
    shouldApprove: async ({ tokenAddress, amount, spenderAddress }) => {
      const allowance = await dexWallet.getAllowance({ tokenAddress, spenderAddress });
      return BigInt(allowance) < BigInt(amount);
    },
    approveToken: async ({ tokenAddress, approvalAmount, spenderAddress }) => {
      const txHash = await dexWallet.approveToken({ tokenAddress, amount: approvalAmount, spenderAddress });
      await dexWallet.waitForReceipt(txHash);
      return txHash;
    },
    // ... cancelOrder: call "cancel" with the supplied contractAddress, abi and args, wait, return the hash
    signOrder: ({ signerAddress, typedData }) =>
      dexWallet.signTypedData({ ...typedData, account: signerAddress }),
  }), [dexWallet, inputIsNative]);
}
```
{% endcode %}

The SDK supplies the spender, the exact `amount`, a suggested `approvalAmount` cap, the cancel contract, ABI and arguments, the signing account and the EIP-712 payload. Forward those exact values instead of rebuilding them, and return the complete `0x` signature unchanged. Wrapping and approval failures surface as `WalletInteractionError` with the code `WRAP_FAILED`, `APPROVAL_FAILED` or `INSUFFICIENT_ALLOWANCE`. A full adapter is in the [spot-ui example](https://github.com/orbs-network/spot-ui/tree/master/apps/web/components/spot).

To check a payload, copy the `typedData` that `signOrder()` receives (with `domain`, `types`, `primaryType` and `message`) into the [EIP-712 Order Preview](https://playground.orbs.network/developers/eip712) and select **Preview order**. The preview does not sign or submit anything.

## Build the form with focused hooks

Each control calls the hook it needs. Keep every component inside `AdvancedOrdersProvider` so validation and price direction stay consistent.

| Hook | What it returns |
| --- | --- |
| `useOrderForm()` | The calculated form shared by every panel: `orderType`, readiness, validation and protocol ready values. |
| `useOutputAmount()` | The calculated `{ raw, ui, usd }` output and whether its quote is loading. |
| `useTrades()` | Current and maximum trade counts, per trade amounts, validation and the trade count action. |
| `useDuration()`, `useFillDelay()` | Controlled schedule values, change actions, resolved milliseconds and schedule validation. |
| `useLimitPrice()`, `useTriggerPrice()` | Display and canonical prices, percentage controls, token direction, loading state, validation and update actions. |
| `usePriceDisplay()` | Price direction, display tokens, market order state and an invert action. |
| `useDisclaimer()`, `useInputErrors()` | Translation keys and arguments for disclaimers and the current primary error. |
| `useSubmitButton()` | The submit button's `disabled` and `loading` states, plus a `disabledReason` code when disabled. |
| `useExecution()` | Starts submission and status checks, and exposes the phase, progress steps, errors, reset actions, tokens, chain and wrap or approval hashes. |
| `useOrders()` | Provider scoped history polling while mounted: categorized orders, loading state, errors and `refetch()`. |
| `useHistoryOrder()`, `useCancelOrder()` | Display ready data for one order, and the state and action to cancel it. |
| `useClient()` | The provider scoped initialized client state. |

Every form amount is `{ raw, ui, usd }`. Use `.ui` for editable values and format `.raw` with your own token amount formatter; never render raw integer strings. An explicit TWAP trade count persists after amount changes. If it exceeds the new maximum, show `useTrades().error` and keep submission disabled instead of clamping it.

### Schedule and trigger controls

TWAP uses a delay between trades (`useFillDelay()`). The other types use an order duration (`useDuration()`). Stop loss and take profit also need a trigger price (`useTriggerPrice()`).

{% code title="schedule-and-trigger.tsx" %}
```tsx
import { OrderType, useOrderForm, useTriggerPrice } from "@orbs-network/spot-react";

export function TriggerPriceSettings() {
  const { orderType } = useOrderForm();
  const trigger = useTriggerPrice();
  const t = useTranslations();

  if (orderType !== OrderType.STOP_LOSS && orderType !== OrderType.TAKE_PROFIT) return null;

  return (
    <fieldset>
      <legend>{orderType === OrderType.STOP_LOSS ? "Stop-loss trigger" : "Take-profit trigger"}</legend>
      <input inputMode="decimal" value={trigger.price.ui} onChange={(event) => trigger.onInputChange(event.target.value)} />
      <input inputMode="decimal" value={trigger.percentage} onChange={(event) => trigger.onPercentageChange(event.target.value)} />
      <button onClick={trigger.onReset} type="button">Reset trigger</button>
      {trigger.error && <p role="alert">{t(trigger.error.type, trigger.error.args)}</p>}
    </fieldset>
  );
}
```
{% endcode %}

`useTranslations()` is your app's translation hook: SDK errors arrive as a key (`error.type`) plus arguments (`error.args`). For the other order types, `useLimitPrice()` exposes `isEnabled`, `toggle`, `price.ui` and `onInputChange` for an optional limit price. Use `TimeUnit.Minutes`, `TimeUnit.Hours` and `TimeUnit.Days` for the schedule controls.

## Submit and track execution

Mount the submission dialog inside `AdvancedOrdersProvider`. A review button opens it; only its confirm button calls `useExecution().submitOrder()`.

{% code title="order-review.tsx" %}
```tsx
import { useState } from "react";
import { DISCLAIMER_URL, useExecution, useOrderForm, useSubmitButton } from "@orbs-network/spot-react";

export function OrderReview() {
  const [accepted, setAccepted] = useState(false);
  const execution = useExecution();
  const { disabled, loading } = useSubmitButton();
  // ... amounts, schedule, prices and the DISCLAIMER_URL checkbox
  return (
    <button disabled={!accepted || disabled || loading} onClick={() => execution.submitOrder()} type="button">
      {loading ? "Preparing order…" : "Submit order"}
    </button>
  );
}
```
{% endcode %}

- `submitOrder()` takes no arguments and returns `void`. Tokens, account, chain, market data and callbacks already come from the provider.
- Do not await it or attach `.then()`. Read `isExecuting`, `isSuccess`, `isFailed`, `isRejected`, `isUnconfirmed` and `error` from `useExecution()`.
- For side effects, use the provider callbacks `onOrderCreated(order)`, `onOrderFilled(order)`, `onSubmitOrderFailed(error)` and `onSubmitOrderRejected()`. `onOrderCreated` means the service accepted the order, not that it filled.
- The `ExecutionPhase` moves through `IDLE`, `PREPARING`, `WRAPPING`, `APPROVING`, `SIGNING` and `SUBMITTING` to `SUCCESS`, or ends in `FAILED`, `REJECTED` or `UNCONFIRMED`. Wrapping appears only for native input; approval only when allowance is too low. Use `currentStepIndex` (zero based) and `totalSteps` for a progress view.
- `UNCONFIRMED` means the submission response was lost and `isUnconfirmed` is true. Offer `checkOrderStatus()` (no arguments, never signs or submits) and history instead of a retry that signs again.
- `startNewOrder()` returns a boolean. It opens a fresh form and keeps active or unconfirmed attempts for background recovery; clear your input only when it returns `true`. `returnToOrderForm()` returns `false` during active or unconfirmed execution.
- Close paths respect `canDismiss`. After success call `startNewOrder()` and clear your input; after failure or rejection call `returnToOrderForm()`, which keeps the form.

Refetch balances in `onWrapSuccess`, `onOrderCreated`, `onOrderFilled`, `onOrdersProgressUpdate` and `onCancelOrderSuccess`. Callback failures never change a wallet or API result.

### Optional UI with swap-ui

The reference dialog uses `SwapFlow` and `SwapStatus` from `@orbs-network/swap-ui` for the token preview, progress, success and failure views, plus Radix Dialog. Map `useExecution().status` (`ExecutionStatus`) to `SwapStatus` explicitly. You can use your own dialog and components instead; connect the same reset calls to its close callback. See the [submission example](https://github.com/orbs-network/spot-ui/blob/master/apps/web/components/spot/submit-order-dialog.tsx).

## Order history and cancel

`useOrders()` fetches history for the connected account while the component is mounted. Orders come grouped as `all`, `open`, `completed`, `cancelled` and `expired`.

{% code title="orders-list.tsx" %}
```tsx
import { useOrders } from "@orbs-network/spot-react";

export function OrdersList() {
  const { data: orders, error, isLoading, isRefetching, refetch } = useOrders();
  // render orders?.open ?? [], orders?.completed ?? [] ... keyed by order.historyKey
}
```
{% endcode %}

For one order, `useHistoryOrder(order, inputToken, outputToken)` returns formatted amounts, fill progress and `fills`, and `useCancelOrder(order)` sends the cancel transaction and tracks it (`cancelOrder()`, `disabled`, `isLoading`, `isSuccess`, `error`, `txHash`). Key lists by `historyKey`; keep `id` for display and cancellation. Cancel is an onchain transaction that costs gas and does not undo fills that already happened. Full details: [Order history and cancel](order-history.md).

## Upgrading from 2.1.x

The old docs site and many partner apps use the 2.1.x names. Version 2.2.4 renamed them, and 2.2.6 keeps the new names.

| 2.1.x | 2.2.4 and later |
| --- | --- |
| `SpotProvider` | `AdvancedOrdersProvider` |
| `module` prop, `Module.LIMIT` | `orderType` prop, `OrderType.LIMIT` |
| `useOrderForm().module` | `useOrderForm().orderType` |
| Detailed `OrderType` (history variants) | `OrderVariant` |
| `clientErrorFallback`, `ClientErrorFallbackProps` | `errorFallback`, `SpotErrorFallbackProps` |
| Five wallet methods with `getAllowance` | Six methods: `shouldWrap` and `shouldApprove` replace `getAllowance` |
| `calculateOrderForm()` | `calculateOrder()` (old name kept as a compatibility alias) |
| `client.getAccountOrders({ account })` | `client.getOrders({ account })`, returns `{ orders, legacyLoaded }` |
| `prepareOrder({ swapperAddress })` | `prepareOrder({ account })` |
| `getPartnerChains(partner)` | No export; `createClient(partner, chainId)` validates the partner config |
| `isNativeAddress()` | No export; your `shouldWrap()` and `wrappedNativeToken` decide |

## Coding agent skill

The React package ships a version matched skill at `node_modules/@orbs-network/spot-react/dist/integration-skills/spot-advanced-orders-react-integration/SKILL.md`; compare its `manifest.json` `sdkVersion` with the installed package. Swaps without a provider follow `spot-swap-integration`, bundled in the resolved `spot-ui` dependency. Repository copies: [spot-advanced-orders-react-integration](https://github.com/orbs-network/spot-ui/tree/master/skills/spot-advanced-orders-react-integration) and [spot-swap-integration](https://github.com/orbs-network/spot-ui/tree/master/skills/spot-swap-integration).

## Integration checklist

- Default to `Partners.External`; use another enum member only when Orbs supplies it.
- Pass the host's `wrappedNativeToken`, `inputBalanceRaw` and `inputTokenUsdPrice`, using `undefined` only while a value is unavailable.
- Use `marketQuote.quotedOutputAmountRaw` only for the exact current amount and pair.
- Implement all six wallet methods, wait for receipts, and keep SDK supplied request values and signature bytes unchanged.
- Keep one execution active, close only when `canDismiss` is true, and reset after the dialog closes.
- Keep history and cancel components inside the provider, and use `historyKey` for list identity.

### Acceptance run

1. Assemble the provider, wallet adapter, controls, submission dialog and history list with your real wallet and data sources.
2. Check that connect wallet, unsupported network, loading and validation states are visible before you submit.
3. Confirm once with low allowance: approval completes before signing. With native input, wrapping comes first.
4. Show submission separately from fills, and check the order appears in history.
5. Cancel an open order and wait for the receipt before showing it as cancelled.
6. Reject each wallet prompt and click confirm repeatedly: expect one attempt, a clear error and a retry path.

{% hint style="warning" %}
Live orders can fill and spend funds. Use a funded development wallet and an amount that meets the partner minimums, and use mocked wallet or service failures for repeatable recovery tests.
{% endhint %}
