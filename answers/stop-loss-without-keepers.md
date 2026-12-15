---
description: "Orbs dSPOT stop loss and take profit orders (dSLTP) are executed by Orbs L3 nodes, so your app runs no keeper or bot: the user signs the trigger and the minimum output once."
---

# How do I add stop loss and take profit without running keepers?

A keeper is a bot that watches a price and sends a transaction when a condition is met. With Orbs dSPOT, Orbs L3 nodes do the watching and the execution, so your app only collects the trigger, asks the wallet for one signature and shows order history. The user's funds stay in their wallet until the order fills.

## How it works

A stop loss becomes eligible when the price falls to a lower trigger. A take profit becomes eligible when the price rises to an upper trigger. Both are single fill orders (`epoch = 0`) signed as EIP-712 typed data.

- **Stop loss:** `output.triggerLower` is set and `output.triggerUpper` is `"0"`.
- **Take profit:** `output.triggerUpper` is set and `output.triggerLower` is `"0"`.
- **After the trigger:** `output.limit` is the minimum output once triggered, or `"0"` for market execution within the signed slippage.
- **Units:** in the API, triggers are output token amounts for one fill, in base units, not USD prices. The SDKs convert from the price the user types.

A trigger makes the order eligible; it does not guarantee a fill at the trigger price. Liquidity, the signed limits and the deadline still apply. Cancel is an onchain call on RePermit and stops the order before it fills.

Other options work differently. CoW Protocol offers stop loss and take profit through its Programmatic Order Framework, which runs on ERC 1271 smart contract wallets such as Safe. dSPOT orders are signed by any EIP-712 wallet.

## Code

In the React SDK, set `orderType` on `AdvancedOrdersProvider` to `OrderType.STOP_LOSS` or `OrderType.TAKE_PROFIT`, then render a trigger field with the `useTriggerPrice()` hook. This excerpt is from the React SDK guide.

{% code title="schedule-and-trigger.tsx" %}
```tsx
import { OrderType, useOrderForm, useTriggerPrice } from "@orbs-network/spot-react";

export function TriggerPriceSettings() {
  const { orderType } = useOrderForm();
  const trigger = useTriggerPrice();

  if (orderType !== OrderType.STOP_LOSS && orderType !== OrderType.TAKE_PROFIT) return null;

  return (
    <fieldset>
      <legend>{orderType === OrderType.STOP_LOSS ? "Stop-loss trigger" : "Take-profit trigger"}</legend>
      <label>
        Trigger price
        <input inputMode="decimal" value={trigger.price.ui} onChange={(event) => trigger.onInputChange(event.target.value)} />
      </label>
      <label>
        Difference from market (%)
        <input inputMode="decimal" value={trigger.percentage} onChange={(event) => trigger.onPercentageChange(event.target.value)} />
      </label>
    </fieldset>
  );
}
```
{% endcode %}

## Supported chains

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](../chains.md)).

Check partner availability for the connected chain before you enable order creation.

## FAQ

### Does a stop loss fill exactly at the trigger price?

No. The trigger only makes the order eligible. The fill price depends on liquidity at that moment, bounded by the signed `output.limit` or slippage.

### Does my app need a server to watch prices?

No. Orbs L3 nodes watch the conditions and execute. Your app polls Order Sink history to show the order state, which the React SDK does with the `useOrders()` hook.

### What does the user pay in gas?

Placing the order is gasless: it is one signature. Wrapping a native token, approving RePermit and cancelling onchain are normal transactions that need gas.

## Related

- [Stop loss and take profit](../dspot/stop-loss-take-profit.md)
- [Add stop loss and take profit to a wallet](../dspot/guides/sltp-wallet.md)
- [Who executes orders](../concepts/who-executes-orders.md)
