---
description: "An Orbs dSPOT stop loss or take profit order becomes eligible to sell when the price falls to the user's lower trigger or rises to their upper trigger, and Orbs L3 nodes execute it, so you run no keeper."
---

# Stop loss and take profit

Orbs dSPOT stop loss and take profit orders (dSLTP) let a user protect a position or lock in a gain without watching the market. A stop loss sells when the price falls to a floor. A take profit sells when the price rises to a target.

The user signs once and Orbs L3 nodes execute the order when it becomes eligible, so nobody runs a keeper, bot or server.

## When to use it

- **Risk control.** Cap the loss on a position in a volatile market.
- **Taking gains.** Sell automatically when a breakout reaches the user's target.
- **Replacing keeper based automation.** Signed orders executed by Orbs L3 nodes replace a keeper bot you would otherwise run.
- **Any wallet.** Users sign with the wallet they already have; no smart contract wallet is needed.

Example intents from the docs: "Trigger a sale of my WETH if its price falls to my lower threshold" (stop loss) and "Trigger a sale of my WETH if its price rises to my target" (take profit).

## How it works

1. **Quote.** Your app supplies the current market quote. The user sets a trigger price, or a percentage from market, an optional limit price and an order duration.
2. **Sign.** The user approves once and signs one gasless EIP-712 order.
3. **Fill.** At the trigger, Orbs L3 nodes execute it and the contract checks the signed limits. The user can cancel onchain before it fills.

## Triggers and minimum output

In the signed order, triggers are output token amounts per chunk, in the output token's smallest unit:

- **Stop loss:** `output.triggerLower` above zero. The order becomes eligible when the output for the input falls to the lower trigger.
- **Take profit:** `output.triggerUpper` above zero. The order becomes eligible when the output rises to the upper trigger.
- When both are set, `output.triggerLower` must not be higher than `output.triggerUpper`.

After the trigger, the order can use **market execution**, bounded by the signed oracle price protection, or a separate **minimum output** (`output.limit`). A market stop is more likely to fill in a fast drop but may fill well below the trigger. A stop with a minimum output never fills below that floor, but it may not fill at all if the price falls straight through it.

Example from the old dSLTP walkthrough: trigger 5% below the market price, limit 8% below. The order becomes eligible at the trigger and fills only while the price is at or above the limit.

{% hint style="info" %}
A trigger makes an order eligible; it does not guarantee a fill at the trigger price. Liquidity, the order's limits and its deadline still apply, and an order can stay unfilled.
{% endhint %}

## Code sample

With the React SDK, set `orderType` to `OrderType.STOP_LOSS` or `OrderType.TAKE_PROFIT` on `AdvancedOrdersProvider`, then drive the trigger with `useTriggerPrice()` (adapted from the React SDK docs):

{% code title="TriggerSettings.tsx" %}
```tsx
import { OrderType, useOrderForm, useTriggerPrice } from "@orbs-network/spot-react";

export function TriggerSettings() {
  const { orderType } = useOrderForm();
  const trigger = useTriggerPrice();
  if (orderType !== OrderType.STOP_LOSS && orderType !== OrderType.TAKE_PROFIT) return null;

  return (
    <fieldset>
      <legend>{orderType === OrderType.STOP_LOSS ? "Stop loss trigger" : "Take profit trigger"}</legend>
      <input inputMode="decimal" value={trigger.price.ui}
        onChange={(event) => trigger.onInputChange(event.target.value)} />
      <input inputMode="decimal" value={trigger.percentage}
        onChange={(event) => trigger.onPercentageChange(event.target.value)} />
    </fieldset>
  );
}
```
{% endcode %}

Add the optional minimum output with `useLimitPrice()` and the order duration with `useDuration()`.

## Supported chains

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](../chains.md)).

Check that your partner is enabled on the connected chain. Full list: [Supported chains](../chains.md).

## Fees

Fees follow your partner configuration, with no universal rate; see [Fees and rev share](../concepts/fees.md).

## Related

- [Stop loss and take profit in a wallet](guides/sltp-wallet.md)
- [How do I add stop loss and take profit without running keepers?](../answers/stop-loss-without-keepers.md)
- [Who executes orders](../concepts/who-executes-orders.md)
