---
description: "Orbs dSPOT TWAP orders (dTWAP) split one signed order into smaller trades spaced over time. Set the number of trades and the interval, and the same order covers a TWAP over minutes or a recurring buy over days."
---

# Add TWAP or recurring buys to an app

A TWAP order splits a total amount into smaller trades spaced over time, so a large trade spreads across many fills. Give it a long interval, such as one trade per day, and it works as a recurring buy (DCA). The user signs once; no further signatures are needed for each trade.

This guide uses the [React SDK](../integrate/react-sdk.md). The same inputs exist in the [TypeScript SDK](../integrate/typescript-sdk.md) and the [API only](../integrate/api.md) path, shown at the end.

## What you need

- A React app with the React SDK installed, a wallet adapter and `AdvancedOrdersProvider` set up as in the [React SDK reference](../integrate/react-sdk.md#configure-advancedordersprovider).
- A current quote for the full input amount, the input balance and token USD prices.
- A positive `minTradeSizeUsd` set by your app's policy (for example `10`). It applies to **each** trade, so it caps the number of trades for a given amount.

## Build it

{% stepper %}
{% step %}
### Mount the form for TWAP

Pass `OrderType.TWAP` to the provider wrapper from the reference.

{% code title="twap-panel.tsx" %}
```tsx
import { OrderType } from "@orbs-network/spot-react";
import { AdvancedOrderForm } from "./advanced-order-form";

export const TwapPanel = () => <AdvancedOrderForm orderType={OrderType.TWAP} />;
```
{% endcode %}
{% endstep %}
{% step %}
### Add the number of trades

`useTrades()` returns `totalTrades`, `maxTrades`, `onChange` and `error`. The maximum depends on the amount and `minTradeSizeUsd`.

{% code title="order-settings.tsx" %}
```tsx
const trades = useTrades();

<input
  max={trades.maxTrades}
  min={1}
  onChange={(event) => trades.onChange(Number(event.target.value))}
  type="number"
  value={trades.totalTrades}
/>
{trades.error ? <p role="alert">{t(trades.error.type, trades.error.args)}</p> : null}
```
{% endcode %}

An explicit trade count persists when the amount changes. If it rises above the new maximum, show `trades.error` and keep submission disabled; do not clamp it silently.
{% endstep %}
{% step %}
### Add the interval

For TWAP, the schedule control is the delay between trades: `useFillDelay()` with `fillDelay`, `onInputChange`, `onUnitSelect` and `error`. Offer `TimeUnit.Minutes`, `TimeUnit.Hours` and `TimeUnit.Days`; days give a recurring buy.

{% code title="schedule-and-trigger.tsx" %}
```tsx
const interval = useFillDelay();

<input type="number" min={0} value={interval.fillDelay.value ?? ""} onChange={(event) => interval.onInputChange(event.target.value)} />
<select value={interval.fillDelay.unit} onChange={(event) => interval.onUnitSelect(Number(event.target.value) as TimeUnit)}>
  <option value={TimeUnit.Hours}>Hours</option>
  <option value={TimeUnit.Days}>Days</option>
</select>
```
{% endcode %}

The SDK validates the schedule and returns errors such as a minimum or maximum fill delay. SDK form limits: the interval is at least 5 minutes, the order lasts at most 60 days, the maximum trade count is the total input value in USD divided by your positive `minTradeSizeUsd`, and the duration must cover `(trades - 1) × interval` and the SDK minimum duration. See [TWAP and DCA](../twap.md#chunks-intervals-and-limits).
{% endstep %}
{% step %}
### Add an optional price limit

Without a limit, trades execute at market. `useLimitPrice()` exposes `isEnabled` and `toggle`; when the limit is on, each trade must return at least the signed minimum output per trade.
{% endstep %}
{% step %}
### Review the schedule

The review screen shows the values the user signs: `form.trades.totalTrades` (number of trades), `form.trades.inputAmountPerTrade` (input per trade), `form.schedule.fillDelayMillis` (trade interval), `form.trades.minOutputAmountPerTrade` (minimum received per trade) and `form.schedule.durationMillis`. Then `useExecution().submitOrder()` starts the attempt.
{% endstep %}
{% step %}
### Track fills and cancel

`useOrders()` lists the order; `useHistoryOrder()` shows `progress`, `inputAmountFilled`, `outputAmountFilled` and each fill. `useCancelOrder()` stops the remaining trades with one onchain transaction that needs gas. See [Order history and cancel](../integrate/order-history.md).
{% endstep %}
{% endstepper %}

{% hint style="success" %}
Show the total the minimum implies: 10 trades with `minTradeSizeUsd` set to `25` need at least $250 of input at the validation price.
{% endhint %}

## The same order without React

With the TypeScript SDK, pass `orderType: OrderType.TWAP` to `calculateOrder()` with `userInput.tradeCount`, `userInput.tradeInterval` and `userInput.orderDuration` (both `{ value, unit: TimeUnit }`). Then call `client.prepareOrder()`, sign `prepared.signingRequest` and submit with `client.submitOrder()`.

With the API, a TWAP order uses `totalTrades > 1`, `epoch` (the interval in seconds) and `freshness` below `epoch`. For example, 30 USDC in three trades of 10 USDC one minute apart:

{% code title="twap-order-input.ts" %}
```typescript
const orderInput = {
  totalInputAmount: "30000000", // 30 USDC, 6 decimals
  srcAmountPerFill: "10000000",
  totalTrades: 3,
  fillDelayMillis: 60000,
  freshnessSeconds: 30,         // must be below the 60 second epoch
  triggerLower: "0",
  triggerUpper: "0",
  // ...tokens, dstMinAmountPerFill, deadlineMillis, slippageBps
};
```
{% endcode %}

The total must equal the per trade amount times the trade count, and the deadline must leave room for every trade (`deadline >= start + epoch × (totalTrades - 1)`). When the amount does not divide evenly, the remainder stays in the wallet; show the adjusted total before signing.

## What to tell users

- TWAP trades can fill at different prices, and an order can stay partly filled or unfilled until its deadline.
- Cancel stops future trades only. Trades that already filled are not reversed.
- The order spends the approved input over time, so the wallet needs the full amount from the start.

## Check that it works

Create a three trade order with a short interval on a funded development wallet. History should show one open order whose `progress` rises as each trade fills. Cancel it after the first fill: the first output stays in the wallet and no further trades run.

## Next

- [TWAP and DCA](../twap.md): how dTWAP works.
- [How do I add DCA to my DEX without building it?](../../answers/dca-without-building.md)
- [Set your fee and earn rev share](set-fee.md)
