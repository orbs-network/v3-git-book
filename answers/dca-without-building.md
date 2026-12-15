---
description: "Add Orbs dSPOT TWAP and DCA orders (dTWAP) with one SDK or API: the user signs the total amount, the number of trades and the interval once, and Orbs L3 nodes run each trade."
---

# How do I add DCA to my DEX without building it?

DCA (dollar cost averaging) buys a fixed amount at a regular interval. In Orbs dSPOT this is a TWAP order: the total is split into equal trades spaced over time. Your DEX adds the schedule controls; dSPOT handles the signed order, execution, history and cancel, so there is no scheduler or bot to run.

## How it works

1. The user picks the pair, the total amount, the number of trades and the interval.
2. The DEX wraps a native token if needed and approves RePermit for the total. Both are normal transactions.
3. The user signs one EIP-712 order for the whole schedule. Placing it costs no gas.
4. Orbs L3 nodes run one trade per interval. Each trade can fill once, at any point inside its interval window.
5. History shows each fill and the remaining amount. Cancel stops future trades; completed trades stay.

Rules that apply to every TWAP or DCA order:

- **Minimum per trade:** `minTradeSizeUsd` (a positive USD value your app sets) applies to each trade, not the total. Ten trades at a $25 minimum need at least $250.
- **Even split:** the per trade amount uses integer division. Any remainder stays in the wallet, so show the adjusted total before signing.
- **Optional limit:** `output.limit` can set a minimum output per trade, or `"0"` for market execution within slippage.
- **Schedule fit:** the deadline must cover every trade, and `freshness` must be shorter than the interval.

Other DCA products: Jupiter's Trigger Order API covers limit and DCA orders on Solana. CoW Protocol's TWAP is built on its Programmatic Order Framework, which needs an ERC 1271 smart contract wallet such as Safe. dSPOT works with any EIP-712 wallet on EVM chains.

## Code

With the [API only](../dspot/integrate/api.md) path, the host form builds an `OrderInput` and passes it to `submitOrdersSinkOrder()`. These values are the guide's own TWAP example: 30 USDC in three trades of 10 USDC, one minute apart. For a daily buy, use a one day interval and a deadline that covers the schedule.

{% code title="order-input.ts" %}
```ts
const orderInput = {
  inputToken: { address: usdcAddress },
  dstToken: wethAddress,
  sourceIsNative: false,
  totalInputAmount: "30000000", // 30 USDC (6 decimals)
  srcAmountPerFill: "10000000", // 10 USDC per trade
  totalTrades: 3,
  fillDelayMillis: 60000, // one minute between trades
  freshnessSeconds: 30, // must be shorter than the interval
  dstMinAmountPerFill: "0", // "0" means no limit per trade
  triggerLower: "0",
  triggerUpper: "0",
  slippageBps: 100, // 1%
  deadlineMillis, // Unix ms, late enough for all trades
};
```
{% endcode %}

In React, set `orderType={OrderType.TWAP}` on `AdvancedOrdersProvider` and use the `useTrades()`, `useFillDelay()` and `useDuration()` hooks for the controls.

## Supported chains

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](../chains.md)).

## FAQ

### Is DCA a separate order type from TWAP?

No. In dSPOT both are TWAP orders (dTWAP). A DCA schedule is a TWAP with a longer interval, often hours or days.

### Does every trade get the same price?

No. Each trade fills at the market price of its window, within the signed slippage or per trade limit. That spread over time is the point of DCA.

### Can the user stop a DCA plan?

Yes. Cancel is an onchain call on RePermit from the user's wallet and needs gas. It stops future trades; trades that already filled are not undone.

## Related

- [TWAP and DCA](../dspot/twap.md)
- [TWAP or recurring buys guide](../dspot/guides/twap-recurring.md)
- [API only](../dspot/integrate/api.md)
