---
description: "An Orbs dSPOT TWAP order splits one trade into smaller trades spaced over time, and the same order with a longer interval runs as a recurring DCA buy."
---

# TWAP and DCA

Orbs dSPOT TWAP orders (dTWAP) take one total amount and trade it in equal chunks at regular intervals. TWAP stands for time weighted average price: spreading a large trade over time reduces its price impact, especially on thin pairs.

DCA (dollar cost averaging) is the same order used for steady buying: a smaller chunk on a longer interval, so the user buys on a schedule without returning to the app. The user signs once for the whole plan.

## When to use it

- **Large trades** that would move the price if swapped at once.
- **Long tail pairs** with little liquidity, where even modest orders suffer price impact.
- **Recurring buys (DCA)**, for users who want to buy a fixed amount on a schedule.
- **No bot to run.** Orbs L3 nodes fill each chunk when it is due; you run no keeper.

Example intent from the docs: "Exchange 1,000 USDC for WETH in 10 trades of 100 USDC, spaced 10 minutes apart."

## How it works

1. **Quote.** The user sets the total amount, the number of trades and the interval between them. Your app supplies the current market quote; the SDK works out the size of each trade and the schedule.
2. **Sign.** The user approves once and signs one gasless EIP-712 order for the whole schedule.
3. **Fill.** Orbs L3 nodes fill one chunk per interval, each checked onchain against the signed limits. Cancel stops future chunks; past fills stay.

Fills may execute at different prices and an order can end partly filled; track progress in order history.

## Chunks, intervals and limits

In the signed order, `input.amount` is the size of one chunk and `input.maxAmount` is the total. The number of chunks is `floor(input.maxAmount / input.amount)`.

- **Interval.** `epoch` is the delay between chunks, in seconds. The raw protocol and API accept an `epoch` of at least 60 seconds (the API only reference uses a one minute example). It is a window, not an exact time: each chunk can fill once anywhere inside its window. The React and TypeScript SDK forms apply stricter limits, below.
- **Delayed start.** A future `start` delays the first fill.
- **Optional limit per fill.** A market TWAP fills each chunk at the best available price within the signed protection. Add `output.limit` (minimum output per chunk) to make it a limit TWAP: a chunk whose price is not available in its window is skipped, so the total may only partly fill by the deadline.
- **Minimum trade size.** `minTradeSizeUsd` (a positive USD value your app sets) applies to each chunk, not the total. With 10 trades and `minTradeSizeUsd` set to `25`, the order needs at least $250 of input.

### SDK form limits

The SDK order form (`spot-react` and `spot-ui`) validates the schedule with these policies:

| Limit | SDK form policy |
| --- | --- |
| Minimum interval between trades | 5 minutes |
| Maximum order duration | 60 days |
| Maximum number of trades | Total input value in USD divided by your positive `minTradeSizeUsd` |
| Minimum duration | Must cover the scheduled fills, `(trades - 1) × interval`, and the SDK minimum duration |

These are SDK form policies, not protocol limits. For DCA, use a longer interval and enough trades for the plan, within 60 days.

## Code sample

With the React SDK, set `orderType={OrderType.TWAP}` on `AdvancedOrdersProvider`, then let the TWAP panel read `useTrades()` and `useFillDelay()` (adapted from the React SDK docs):

{% code title="TwapSettings.tsx" %}
```tsx
import { TimeUnit, useFillDelay, useTrades } from "@orbs-network/spot-react";

export function TwapSettings() {
  const trades = useTrades();
  const interval = useFillDelay();

  return (
    <fieldset>
      <input type="number" min={1} max={trades.maxTrades} value={trades.totalTrades}
        onChange={(event) => trades.onChange(Number(event.target.value))} />
      <input type="number" min={0} value={interval.fillDelay.value ?? ""}
        onChange={(event) => interval.onInputChange(event.target.value)} />
      <select value={interval.fillDelay.unit}
        onChange={(event) => interval.onUnitSelect(Number(event.target.value) as TimeUnit)}>
        <option value={TimeUnit.Minutes}>Minutes</option>
        <option value={TimeUnit.Hours}>Hours</option>
        <option value={TimeUnit.Days}>Days</option>
      </select>
    </fieldset>
  );
}
```
{% endcode %}

An explicit trade count is kept when the amount changes. If it goes above the new `maxTrades`, show `trades.error` and keep submit disabled rather than clamping it silently. Add the optional limit price with `useLimitPrice()`.

## Supported chains

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](../chains.md)).

Check that your partner is enabled on the connected chain. Full list: [Supported chains](../chains.md).

## Fees

Fees follow your partner configuration, with no universal rate; see [Fees and rev share](../concepts/fees.md).

## Related

- [TWAP or recurring buys](guides/twap-recurring.md)
- [How do I add DCA to my DEX without building it?](../answers/dca-without-building.md)
- [Limit orders](limit-orders.md)
- [Order lifecycle](../concepts/order-lifecycle.md)
