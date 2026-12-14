---
description: "An Orbs dSPOT limit order sells a token only if the user receives at least the minimum output they signed, at any time before the order expires."
---

# Limit orders

Orbs dSPOT limit orders (dLIMIT) let a user say "sell this, but only at my price or better". Instead of swapping from the current quote, the user signs one order with a minimum output and an expiry, and the order waits until the market can meet it.

The price is enforced; the fill is not promised. If the market never reaches the user's price before the deadline, nothing is traded and the funds never leave the wallet.

## When to use it

- **Your users want to buy the dip or sell into strength** without watching the chart.
- **You want a limit tab next to your swap box** that reuses your own token list, quotes and wallet flow.
- **You need the price enforced onchain**, not held by a server that could fill worse.
- **You do not want to run a keeper.** Orbs L3 nodes watch open orders and fill them; you run no bot.

Example intent from the docs: "Exchange 1 WETH only if I can receive at least 3,000 USDC."

## How it works

1. **Quote.** Your app supplies the current market quote for the full input. The user enters a limit price, or a percentage from market, and an order duration. The SDK turns this into the signed minimum output.
2. **Sign.** The user approves the input token once (a normal transaction), then signs the EIP-712 order. Signing and placing the order costs no gas.
3. **Fill.** Orbs L3 nodes fill the order when the input can buy at least the minimum output. The contract refuses any fill below it. The user can cancel with an onchain transaction before it fills.

In protocol terms, a limit order is a single chunk order with `output.limit` above zero: the minimum output, in the output token's smallest unit. A market order is the same shape with `output.limit = 0`. See [How it works](how-it-works.md) for every signed field.

## Code sample

With the React SDK, set the order type to `LIMIT` on the provider; the `useLimitPrice()` and `useDuration()` hooks then drive the price and expiry inputs.

{% code title="LimitOrderForm.tsx" %}
```tsx
import { AdvancedOrdersProvider, OrderType, Partners } from "@orbs-network/spot-react";

<AdvancedOrdersProvider
  partner={Partners.External}
  orderType={OrderType.LIMIT}
  inputAmountUi={inputAmountUi}
  priceProtectionPercent={3}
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
>
  <SpotFormContent />
</AdvancedOrdersProvider>
```
{% endcode %}

`minTradeSizeUsd` must be a finite positive USD value set by your app, and `priceProtectionPercent` uses percent units (`3` means 3%). The full walkthrough, including the wallet adapter and history, is in [Limit orders in React](guides/limit-orders-react.md).

## What users should know

- **Price is the floor, not a target.** The order fills at the signed minimum or better.
- **No fill is guaranteed.** Liquidity, the order's constraints and its deadline all matter. Show the order as open, not as done, after submission.
- **Cancel is onchain.** It needs gas, and it stops future execution only.

## Supported chains

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](../chains.md)).

Check that your partner is enabled on the connected chain before showing the form. Full list: [Supported chains](../chains.md).

## Fees and security

Fees follow your partner configuration; see [Fees and rev share](../concepts/fees.md). Limit orders run on the [Spot protocol](https://github.com/orbs-network/spot) as their own order type, and the Spot contracts were audited by AstraSec ([initial audit](https://github.com/orbs-network/spot/blob/master/Audit-AstraSec.pdf), [updated audit](https://github.com/orbs-network/spot/blob/master/Audit2-AstraSec.pdf)).

## Related

- [Quickstart: place a limit order](../quickstart/limit-order.md)
- [How do I add limit orders to my DEX?](../answers/limit-orders-dex.md)
- [How orders protect users](../concepts/how-orders-protect-users.md)
- [TWAP and DCA](twap.md), which can also carry a limit price per fill
