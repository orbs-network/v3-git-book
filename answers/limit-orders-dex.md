---
description: "Add Orbs dSPOT limit orders (dLIMIT) with the React SDK, the TypeScript SDK or the Order Sink API: the user signs a minimum output once, and the order fills only at that output or better."
---

# How do I add limit orders to my DEX?

A limit order in Orbs dSPOT waits until the user's input can be exchanged for at least the minimum output they chose, and it stays eligible until its deadline. Your DEX keeps its own swap form, token list and wallet connection. dSPOT adds order preparation, submission, history and cancellation, and you can start with the partner ID `external` without asking for anything.

## How it works

1. **Configure.** The SDK, or `GET https://order-sink-v2.orbs.network/config?partner={partner}&chain={chainId}`, returns the protocol addresses and EIP-712 template for your partner and chain.
2. **Prepare funds.** If the user picked a native token, it is wrapped first. Then the RePermit contract is approved if the allowance is too low. Both are normal wallet transactions.
3. **Sign.** The user signs one EIP-712 order. For a limit order, `output.limit` is the minimum destination amount, both triggers are `"0"`, and the order has one fill with `epoch = 0`.
4. **Submit.** The signed order goes to Order Sink, an offchain service that stores orders. Acceptance means "Order submitted", not "filled".
5. **Fill.** Orbs L3 nodes execute the order when the market allows. The contracts refuse any fill that pays less than the signed minimum.
6. **Track and cancel.** History comes from Order Sink. Cancel is an onchain `cancel(bytes32[])` call on RePermit from the user's wallet.

Other limit order APIs use different models. The 1inch Orderbook API is built on the 1inch Limit Order Protocol. The 0x docs say its "Limit Orders" are maker signed RFQ style messages, not traditional limit orders. CoW Protocol users sign intents offchain, and its settlement contract enforces the signed limit price onchain.

## Code

With the React SDK, one `AdvancedOrdersProvider` drives the whole form. Set `orderType` to `OrderType.LIMIT`. The `dex` values, tokens, market quote and wallet adapter come from your existing DEX state, as shown in full in the [React SDK guide](../dspot/integrate/react-sdk.md).

{% code title="advanced-order-form.tsx" %}
```tsx
import { AdvancedOrdersProvider, OrderType, Partners } from "@orbs-network/spot-react";

<AdvancedOrdersProvider
  partner={Partners.External}
  orderType={OrderType.LIMIT}
  account={dex.account}
  chainId={dex.chainId}
  inputToken={inputToken}
  outputToken={outputToken}
  wrappedNativeToken={wrappedNativeToken}
  inputAmountUi={dex.inputAmountUi}
  inputBalanceRaw={dex.inputBalanceRaw}
  inputTokenUsdPrice={dex.inputTokenUsdPrice}
  outputTokenUsdPrice={dex.outputTokenUsdPrice}
  marketQuote={marketQuote}
  minTradeSizeUsd={10}
  priceProtectionPercent={3}
  walletInteractions={walletInteractions}
>
  <SpotFormContent />
</AdvancedOrdersProvider>
```
{% endcode %}

Without React, use `createClient(partner, chainId)` and `calculateOrder()` from `@orbs-network/spot-ui`, then `client.prepareOrder()` and `client.submitOrder()`. Without any Orbs package, build the order yourself with the [API only](../dspot/integrate/api.md) guide.

## Supported chains

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](../chains.md)).

Protocol coverage and partner availability are separate. Check that your partner supports the connected chain before you enable order creation, and never switch the user to another chain silently.

## FAQ

### Does the user pay gas to place a limit order?

No. Signing the order and submitting it to Order Sink cost no gas. Wrapping a native token, approving RePermit and cancelling onchain are normal transactions that need gas.

### Is there a minimum order size?

Yes. Set a positive `minTradeSizeUsd` (your own minimum trade policy, for example `10`) in `AdvancedOrdersProvider` or `calculateOrder()`. There is no default, so the integration must set it.

### Does a submitted limit order always fill?

No. The order fills only if the market reaches the signed minimum output before the deadline and liquidity is available. Show the real order state from history and never show "Trade complete" when the order is created.

## Related

- [Limit orders](../dspot/limit-orders.md)
- [Add limit orders in React](../dspot/guides/limit-orders-react.md)
- [How orders protect users](../concepts/how-orders-protect-users.md)
