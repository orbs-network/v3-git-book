---
description: "A wallet adds Orbs dSPOT stop loss and take profit orders (dSLTP) with the @orbs-network/spot-ui TypeScript SDK: the user signs a trigger and a minimum output once with their existing wallet key, and Orbs L3 nodes execute the order once the trigger makes it eligible."
---

# Add stop loss and take profit to a wallet

Stop loss makes an order eligible when the price falls to a lower trigger; take profit does the same when it rises to an upper trigger. A wallet already holds the user's key and token list, so it only needs the order form, signing and an orders screen. The wallet runs no keeper or bot.

This guide uses the [TypeScript SDK](../integrate/typescript-sdk.md), which suits wallet code in any framework. A React wallet can use the same steps with the [React SDK](../integrate/react-sdk.md) (`orderType={OrderType.STOP_LOSS}` on `AdvancedOrdersProvider` and `useTriggerPrice()`).

## What you need

- The user's account, an RPC client on the active chain and a wallet client that can send transactions and sign EIP-712 typed data.
- For the chosen pair: token addresses and decimals, the wrapped native token, the raw balance, a current quote for the full amount and one token USD prices.
- A partner ID: your `Partners` member, or `Partners.External` to start. See [Partner config and fees](../integrate/partner-config.md).

## Build it

{% stepper %}
{% step %}
### Install the SDK and create a client

Install `@orbs-network/spot-ui` (see [Install and create a client](../integrate/typescript-sdk.md#install-and-create-a-client)), then create the client. `createClient` validates the partner and chain configuration and rejects an unsupported pair.

{% code title="sltp.ts" %}
```typescript
import { createClient, Partners } from "@orbs-network/spot-ui";

const client = await createClient(Partners.External, chain.id);
```
{% endcode %}
{% endstep %}
{% step %}
### Calculate the stop loss form

Use `calculateOrder()` with `OrderType.STOP_LOSS` or `OrderType.TAKE_PROFIT`. Set the trigger as a price (`triggerPriceUi`) or as a percentage from market (`triggerPricePercent`), and how long the order stays open (`orderDuration`).

{% code title="sltp.ts" %}
```typescript
import { calculateOrder, OrderType, TimeUnit } from "@orbs-network/spot-ui";

const form = calculateOrder({
  orderType: OrderType.STOP_LOSS,
  inputTokenDecimals, outputTokenDecimals,
  quotedOutputAmountRaw, // undefined while the quote loads
  inputTokenUsdPrice, outputTokenUsdPrice,
  minTradeSizeUsd: 10,
  priceProtectionPercent: 3,
  inputBalanceRaw,
  userInput: {
    inputAmountUi: "0.5",
    isMarketOrder: true,
    triggerPriceUi,
    orderDuration: { value: 7, unit: TimeUnit.Days },
    isPriceInverted: false,
  },
});
```
{% endcode %}

`isMarketOrder: true` fills at market once triggered. Set it to `false` and pass `limitPriceUi` or `limitPricePercent` to require a separate minimum output after the trigger.
{% endstep %}
{% step %}
### Show the trigger and the minimum

Before the user confirms, show `form.triggerPrice.display.ui`, `form.trades.minOutputAmountPerTrade.ui` ("Minimum received") and `form.schedule.durationMillis`. Show `form.errors.primary` (and `form.errors.triggerPrice`) when `form.canSubmit` is false, and keep the confirm button disabled.
{% endstep %}
{% step %}
### Approve, sign and submit

Call `submitAdvancedOrder()` from the [TypeScript SDK page](../integrate/typescript-sdk.md#prepare-and-submit-an-order). It wraps native input, approves `client.spenderAddress` if needed, prepares the order and signs `prepared.signingRequest` with the wallet's own key.

{% code title="sltp.ts" %}
```typescript
const accepted = await submitAdvancedOrder({ account, form, inputToken, outputToken, wrappedNativeToken, inputIsNative });
// accepted is the accepted Order: show "Order submitted", not "Trade complete"
```
{% endcode %}
{% endstep %}
{% step %}
### Show open orders

List the account's orders with the same partner and chain, keyed by `historyKey`. Stop loss and take profit orders stay open until the trigger fires and the order fills, or until the deadline.

{% code title="sltp.ts" %}
```typescript
const { orders } = await client.getOrders({ account });
```
{% endcode %}
{% endstep %}
{% step %}
### Let the user cancel

`client.getCancelOrderRequest(order)` returns the contract address, ABI and arguments; the wallet sends `cancel`, waits for the receipt and refreshes the list. Cancel needs gas. The full function is `cancelSelectedOrder()` on [Order history and cancel](../integrate/order-history.md#cancel-an-open-order).
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
The wallet signs exactly what `prepareOrder()` returns. Return the original `0x` signature unchanged (do not split it into `v`, `r`, `s`), and show the trigger and minimum output on the signing screen so the user knows what they authorize.
{% endhint %}

## How triggers behave

- A trigger makes the order **eligible**. It does not guarantee a fill at the trigger price: liquidity, the signed minimum output and the deadline still apply.
- Under the hood, stop loss sets `triggerLower` and take profit sets `triggerUpper`, both as output token amounts per fill, not USD prices. The SDK converts your trigger price for you; with the [API only](../integrate/api.md#strategy-recipes) path you set them yourself.
- The contract refuses any fill below the minimum output the user signed. See [How orders protect users](../../concepts/how-orders-protect-users.md).

## Signing with the user's key

The SDK returns standard EIP-712 typed data. Any wallet that signs typed data with the account key (an EOA) can place orders; signing costs no gas. Support for smart contract wallet signatures is [CONFIRM: smart contract wallet (ERC-1271) signature support]. The signer must be the order's owner (`order.witness.swapper`), and the same address sends the cancel.

## Check that it works

With a funded development wallet, set a stop loss trigger a little below market and submit. Approval (if needed) confirms before the signing prompt, the order appears as open in history, and cancel returns a confirmed transaction before the status changes. Also test a rejected signature: nothing is submitted and the form keeps its values.

## Next

- [Stop loss and take profit](../stop-loss-take-profit.md): how dSLTP works.
- [How do I add advanced orders to a wallet app?](../../answers/wallet-advanced-orders.md)
- [Add TWAP or recurring buys to an app](twap-recurring.md)
