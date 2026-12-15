---
description: "Add Orbs dSPOT limit orders (dLIMIT) to a React DEX with @orbs-network/spot-react: the user signs a minimum output once, and the order fills only at that price or better before it expires."
---

# Add limit orders to a React DEX

A limit order (dLIMIT) waits until the user's input can buy at least the minimum output they chose, then fills before its deadline. Your swap form, token selectors and quote stay as they are; the React SDK adds the limit price, order state, submission and history around them.

This guide builds one limit order panel, end to end, from the [React SDK](../integrate/react-sdk.md) reference code.

## What you need

- A React 18 or 19 app with a connected wallet (the samples use Wagmi v3 and Viem) and a current quote for the full input amount.
- Token addresses and decimals, the wrapped native token, the input balance and token USD prices for the active chain.
- A partner ID: your DEX's `Partners` member, or `Partners.External` to start. See [Partner config and fees](../integrate/partner-config.md).

## Build it

{% stepper %}
{% step %}
### Install the SDK

Add the headless SDK. The samples use `spot-react` 2.2.6; for older names, see [Upgrading from 2.1.x](../integrate/react-sdk.md#upgrading-from-21x).

```bash
npm install @orbs-network/spot-react@latest
```
{% endstep %}
{% step %}
### Map your DEX quote

Pass the current DEX quote as a `MarketQuote`. `quotedOutputAmountRaw` is the raw output for the full input amount, not a per token price; omit it while a new quote loads.

{% code title="advanced-order-form.tsx" %}
```tsx
function useMarketQuote(): MarketQuote {
  const dex = useDexDerivedData();
  return {
    quotedOutputAmountRaw: dex.quotedOutputAmountRaw,
    isLoading: dex.isQuoteLoading,
    noLiquidity: dex.noLiquidity,
  };
}
```
{% endcode %}
{% endstep %}
{% step %}
### Add the wallet adapter

Implement `useWalletInteractions()` with six methods: `shouldWrap`, `wrapNativeToken`, `shouldApprove`, `approveToken`, `signOrder` and `cancelOrder`. Wrap, approve and cancel must wait for a successful receipt. Copy the full adapter from the [React SDK page](../integrate/react-sdk.md#implement-wallet-interactions).
{% endstep %}
{% step %}
### Mount AdvancedOrdersProvider for limit orders

Render the `AdvancedOrderForm` from the reference with `OrderType.LIMIT`. It wraps `AdvancedOrdersProvider` with your tokens, balance, prices, quote, wallet adapter and `minTradeSizeUsd` (a positive USD value, for example `10`).

{% code title="limit-panel.tsx" %}
```tsx
import { OrderType } from "@orbs-network/spot-react";
import { AdvancedOrderForm } from "./advanced-order-form";

export const LimitPanel = () => <AdvancedOrderForm orderType={OrderType.LIMIT} />;
```
{% endcode %}
{% endstep %}
{% step %}
### Add the limit price and duration

The reference shows the "Use a limit price" toggle only for the other order types, because a limit order always has a limit price. Render the price input directly, and use `useDuration()` for how long the order stays eligible.

{% code title="order-settings.tsx" %}
```tsx
const limitPrice = useLimitPrice();
const duration = useDuration();

<label>
  Limit price
  <input onChange={(event) => limitPrice.onInputChange(event.target.value)} value={limitPrice.price.ui} />
</label>
<input type="number" min={0} value={duration.duration.value ?? ""} onChange={(event) => duration.onInputChange(event.target.value)} />
```
{% endcode %}

Show `useOrderForm().errors.primary` when `canSubmit` is false, and `usePriceDisplay().onInvert` if the user flips the price direction.
{% endstep %}
{% step %}
### Review and submit

The review screen shows the limit price and `form.trades.minOutputAmountPerTrade` ("Minimum received"). Its confirm button calls `useExecution().submitOrder()` once; read `isSuccess`, `isFailed` and `isRejected` from `useExecution()` instead of awaiting it. The full dialog is `SubmitOrderDialog` in the [reference](../integrate/react-sdk.md#submit-and-track-execution).

{% code title="order-review.tsx" %}
```tsx
<button disabled={!accepted || disabled || loading} onClick={() => execution.submitOrder()} type="button">
  {loading ? "Preparing order…" : "Submit order"}
</button>
```
{% endcode %}
{% endstep %}
{% step %}
### List and cancel orders

Mount `OrdersList` (built on `useOrders()`) inside `AdvancedOrdersProvider`, and `useCancelOrder(order)` in the detail view. Cancel is an onchain transaction and needs gas.

{% code title="orders-list.tsx" %}
```tsx
const { data: orders, error, isLoading, isRefetching, refetch } = useOrders();
// orders?.open, orders?.completed, orders?.cancelled, orders?.expired
```
{% endcode %}
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
The signature authorizes the order. Before you ship, paste a `typedData` payload into the [EIP-712 Order Preview](https://playground.orbs.network/developers/eip712) and check the amounts and minimum output the user will sign.
{% endhint %}

## How the price is protected

The user signs the worst output they accept. The order is eligible until its deadline and fills only if the input can buy at least that output; the contract refuses to fill below it. A limit order can also stay unfilled until it expires. More: [How orders protect users](../../concepts/how-orders-protect-users.md).

## Check that it works

First check the states without signing: disconnected wallet, unsupported network, a loading quote and an amount below the minimum must all keep the review button disabled. Then, with a funded development wallet, enter an amount above the `minTradeSizeUsd` minimum, set a limit price and submit. With low allowance, approval completes before the signing prompt; with native input, wrapping comes first. The modal should say "Order created", and the order should appear under **open** in history. Then cancel it and wait for the receipt before the status changes.

## Next

- [Limit orders](../limit-orders.md): how dLIMIT works.
- [Order history and cancel](../integrate/order-history.md): statuses, partial fills and cancel.
- [Add stop loss and take profit to a wallet](sltp-wallet.md): the next order type.
