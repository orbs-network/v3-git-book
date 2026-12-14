---
description: "Add Orbs limit orders (dLIMIT) to a React app with @orbs-network/spot-react: the user signs a minimum output once and the order fills only at that price or better."
---

# Quickstart: your first limit order

This quickstart adds an Orbs limit order tab to an existing React swap form with `@orbs-network/spot-react` 2.2.6. Orbs L3 nodes execute the order, so your app runs no keeper; how the order type works is on [Limit orders](../dspot/limit-orders.md). Placing the order is gasless; wrap, approval and onchain cancel need gas.

{% hint style="info" %}
The old docs site, which forwards here, documents the older 2.1.x React API. This page follows 2.2.6 (`AdvancedOrdersProvider`, `OrderType` and `calculateOrder`); every renamed export is listed in [Upgrading from 2.1.x](../dspot/integrate/react-sdk.md#upgrading-from-21x).
{% endhint %}

## What you need

- **A React 18 or 19 app** with token selection, a current full input quote, balances and USD prices.
- **Wallet services** that wrap, approve, sign EIP-712 typed data, call a contract and wait for receipts.
- **A partner ID:** your `Partners` member or `Partners.External` ([Get a partner ID](../partner-id.md)).
- **`minTradeSizeUsd`:** a finite positive USD value per fill set by your app, for example `10`. No default.

## Build the limit order

{% stepper %}
{% step %}
### Install the React SDK

`spot-react` includes and re-exports `spot-ui`. Add `@orbs-network/swap-ui` only for its progress components.

```bash
npm install @orbs-network/spot-react
# or: pnpm add @orbs-network/spot-react
# or: yarn add @orbs-network/spot-react
```
{% endstep %}
{% step %}
### Adapt your wallet

The provider calls six wallet methods. Write methods wait for a successful receipt, throw on revert and return the hash; `signOrder` returns the wallet's signature unchanged.

{% code title="wallet-interactions.ts" %}
```tsx
import type { WalletInteractions } from "@orbs-network/spot-react";

const useStandingApproval = false; // host policy: exact (false) or standing cap (true)

const walletInteractions: WalletInteractions = {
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
  // amount = exact required input; approvalAmount = suggested cap (default max uint256).
  // Exact or standing approval is your host policy: pick one explicitly.
  approveToken: async ({ tokenAddress, amount, approvalAmount, spenderAddress }) => {
    const txHash = await dexWallet.approveToken({ tokenAddress, amount: useStandingApproval ? approvalAmount : amount, spenderAddress });
    await dexWallet.waitForReceipt(txHash);
    return txHash;
  },
  cancelOrder: async ({ contractAddress, args, abi }) => {
    const txHash = await dexWallet.writeContract({ address: contractAddress, abi, functionName: "cancel", args });
    await dexWallet.waitForReceipt(txHash);
    return txHash;
  },
  signOrder: ({ signerAddress, typedData }) =>
    dexWallet.signTypedData({ ...typedData, account: signerAddress }),
};
```
{% endcode %}
{% endstep %}
{% step %}
### Mount the provider for limit orders

Pass your swap form values to `AdvancedOrdersProvider` with `orderType={OrderType.LIMIT}`, memoizing tokens, `marketQuote` (optional `quotedOutputAmountRaw`, `isLoading`, `noLiquidity`), `walletInteractions` and callbacks.

{% code title="LimitOrderForm.tsx" %}
```tsx
import { AdvancedOrdersProvider, OrderType, Partners } from "@orbs-network/spot-react";

<AdvancedOrdersProvider
  partner={Partners.External}
  orderType={OrderType.LIMIT}
  inputAmountUi={inputAmountUi}
  priceProtectionPercent={3} // 3 means 3%
  minTradeSizeUsd={10}
  marketQuote={marketQuote}
  walletInteractions={walletInteractions}
  chainId={chainId}
  account={account}
  inputToken={inputToken}
  outputToken={outputToken}
  wrappedNativeToken={wrappedNativeToken}
  inputBalanceRaw={inputBalanceRaw}
  inputTokenUsdPrice={inputTokenUsdPrice}
  outputTokenUsdPrice={outputTokenUsdPrice}
  errorFallback={ErrorFallback}
>
  <LimitPanel />
</AdvancedOrdersProvider>
```
{% endcode %}
{% endstep %}
{% step %}
### Add the limit price and submit button

`useLimitPrice()` drives the price input, `useSubmitButton()` says whether the order can be placed, and `useExecution().submitOrder()` runs wrap, approve, sign and submit.

{% code title="LimitPanel.tsx" %}
```tsx
import { useExecution, useLimitPrice, useOrderForm, useSubmitButton } from "@orbs-network/spot-react";

function LimitPanel() {
  const limit = useLimitPrice();
  const form = useOrderForm();
  const { disabled, loading, disabledReason } = useSubmitButton();
  const { submitOrder } = useExecution();

  return (
    <>
      <input value={limit.price.ui} onChange={(e) => limit.onInputChange(e.target.value)} />
      <p>You receive at least {form.minOutputAmountTotal.ui}</p>
      <button disabled={disabled || loading} onClick={submitOrder}>
        {disabled ? t(disabledReason) /* your i18n */ : "Place limit order"}
      </button>
    </>
  );
}
```
{% endcode %}
{% endstep %}
{% step %}
### Show progress and open orders

`useExecution()` exposes status, steps and errors for a progress modal. `useOrders()` loads history while mounted; `useCancelOrder(order)` sends the onchain cancel via your `cancelOrder`. Mount `OpenOrders` beneath `AdvancedOrdersProvider` (also when it renders in a modal or portal).

{% code title="OpenOrders.tsx" %}
```tsx
import { OrderStatus, useCancelOrder, useOrders } from "@orbs-network/spot-react";

type Order = NonNullable<ReturnType<typeof useOrders>["data"]>["open"][number];

function CancelButton({ order }: { order: Order }) {
  const { cancelOrder, disabled, isLoading } = useCancelOrder(order);
  if (order.status !== OrderStatus.Open) return null;
  return <button onClick={cancelOrder} disabled={disabled || isLoading}>Cancel</button>;
}

// Render inside AdvancedOrdersProvider: hooks run only inside a component.
export function OpenOrders() {
  const { data: orders } = useOrders();
  const openOrders = orders?.open ?? [];
  if (openOrders.length === 0) return <p>No open orders.</p>;
  return (
    <ul>
      {openOrders.map((order) => (
        <li key={order.historyKey}>
          {order.type} · {order.id} · {order.status} <CancelButton order={order} />
        </li>
      ))}
    </ul>
  );
}
  if (openOrders.length === 0) return <p>No open orders.</p>;
  return (
    <ul>
      {openOrders.map((order) => (
        <li key={order.historyKey}>
          {order.type} · {order.id} · {order.status} <CancelButton order={order} />
        </li>
      ))}
    </ul>
  );
}
```
{% endcode %}
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
The user signs an EIP-712 order that holds the minimum output; the contract refuses any fill below it. Show the minimum received before the signature prompt, and never edit the payload after signing.
{% endhint %}

## Without React: spot-ui

Non React apps and servers use `@orbs-network/spot-ui`: calculate the form, wrap and approve `client.spenderAddress`, then prepare late so start, deadline and nonce stay fresh.

{% code title="limit-order.ts" %}
```ts
import { calculateOrder, createClient, OrderType, Partners } from "@orbs-network/spot-ui";

const form = calculateOrder({
  orderType: OrderType.LIMIT,
  inputTokenDecimals: 6,
  outputTokenDecimals: 18,
  quotedOutputAmountRaw, // current quote for the full input
  inputTokenUsdPrice, // USD per whole input token
  minTradeSizeUsd: 10,
  priceProtectionPercent: 3,
  inputBalanceRaw,
  userInput: { inputAmountUi: "100", isMarketOrder: false, limitPriceUi },
});
if (!form.canSubmit) throw new Error("The Spot order form is not submittable");

const client = await createClient(Partners.External, chainId);
// Wrap and approve client.spenderAddress here, then:
const prepared = client.prepareOrder({ form, account, inputTokenAddress, outputTokenAddress });
const { signerAddress, typedData } = prepared.signingRequest;
const signature = await walletClient.signTypedData({ ...typedData, account: signerAddress });
const order = await client.submitOrder(prepared.order, signature);
```
{% endcode %}

## Check that it works

1. Check the unsigned typed data in the [EIP-712 order preview](https://playground.orbs.network/developers/eip712): what it sells, receives and when it can execute.
2. Place a small order from a development wallet. Show "Order submitted", not "Trade complete": it can stay open, fill partly or expire.
3. Cancel it from `orders.open`, wait for the receipt and confirm history shows it cancelled. Past fills are not undone.

## Next

- [Limit orders in React](../dspot/guides/limit-orders-react.md): review modal, translations and history.
- [Order history and cancel](../dspot/integrate/order-history.md): filters, fills and onchain cancel.
