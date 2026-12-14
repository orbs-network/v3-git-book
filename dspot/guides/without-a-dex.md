---
description: "Wallets, apps and backends with no swap form of their own can still offer Orbs dSPOT limit, TWAP, stop loss and take profit orders: Orbs supplies quotes, order calculation and execution, and you build the thin host layer around them."
---

# Add advanced orders without running a DEX

The dSPOT SDKs assume a host that already has a token list, balances, a wallet and a quote, as every DEX does. If your product has none of these, you can still offer dSPOT orders. You build a small host layer first, then connect it to the SDK.

Orbs provides quotes, order calculation and the order execution APIs. It does not provide a token catalog, an RPC service, account balances, wallet connection or a rendered trading app.

## Who this is for

- **Wallets** that hold keys and tokens but have no swap screen.
- **Apps** (portfolio trackers, neobank style apps, community apps) that want to add orders without building a DEX.
- **Backends and agents** that place orders for users from a server or a custody system. Server side TypeScript can use the [TypeScript SDK](../integrate/typescript-sdk.md); other languages use [API only](../integrate/api.md). For AI agents, see [Build with AI](../../ai.md).

## What you need

- A decision on scope: which order types, which networks, and any token restrictions. Start small; you do not need every order type, history, charts, bridging or a backend on day one.
- A partner ID: `"external"` or `Partners.External` to start. See [Get your partner ID](../../partner-id.md).
- A wallet and read stack you choose (the SDKs do not pick one), and a source of one token USD prices for your chains.

## Build it

{% stepper %}
{% step %}
### Set up chains and RPC

Keep one registry for chain IDs, RPC read clients, the native coin's symbol and decimals, the verified wrapped native token and explorer links. Share it with the wallet, balance reads and token selectors. Verify the RPC chain ID, and keep any private RPC credentials on the server.
{% endstep %}
{% step %}
### Connect the wallet

Support connect and disconnect, the active account and chain, network switching, typed data signing and transactions that wait for receipts. A disconnected preview address may be used for quotes, never for signing.
{% endstep %}
{% step %}
### Load tokens and balances

Use a maintained chain specific token list or a small verified set. Key tokens by chain plus normalized address, never by symbol, and never default missing decimals to 18. Read the native balance and ERC-20 `balanceOf(account)` as raw integer strings. A confirmed zero is `"0"`; a failed or loading read is unavailable, not zero.
{% endstep %}
{% step %}
### Get quotes without a router

With no DEX route of your own, use the Orbs quote from the SDK (`client.getQuote` in `@orbs-network/spot-ui` 2.2.6) for the complete raw input, using the wrapped token address for native input. Map its `netAmountOut` into `quotedOutputAmountRaw`. This quote gives market context for the form; it is not the order itself.
{% endstep %}
{% step %}
### Add USD prices

Fetch positive, finite one token USD prices for the selected tokens and pass them as `inputTokenUsdPrice` and `outputTokenUsdPrice`. Keep a missing price missing: never assume $1, and never derive output from a USD ratio. Without the input price the form stays not ready.
{% endstep %}
{% step %}
### Connect the services to dSPOT

Create one client for your partner and chain, derive `calculateOrder()` from your inputs and the current quote, and require `form.canSubmit`. Then confirm wrapping and approval, call `prepareOrder` just before signing, and submit once.

{% code title="connect.ts" %}
```typescript
import { createClient, Partners, calculateOrder } from "@orbs-network/spot-ui";

const client = await createClient(Partners.External, chain.id);
// form = calculateOrder({ orderType, ...host inputs, quotedOutputAmountRaw: quote.netAmountOut })
// then submitAdvancedOrder(): wrap, approve client.spenderAddress, prepareOrder, sign, submitOrder
```
{% endcode %}

In React, pass the same values to `AdvancedOrdersProvider` instead. See [React SDK](../integrate/react-sdk.md) or [TypeScript SDK](../integrate/typescript-sdk.md#prepare-and-submit-an-order).
{% endstep %}
{% step %}
### Build the review and history screens

Show the selected tokens, input and output, the exact protected minimum, disclaimers, wallet actions, validation and pending, success and failure states. Keep the input on failure. Add history and cancel if your scope includes them; see [Order history and cancel](../integrate/order-history.md).
{% endstep %}
{% endstepper %}

{% hint style="info" %}
Use your real partner and chains. Do not borrow another DEX's partner ID to make a demo look live. If a chain is not yet enabled for your partner, finish the other services and keep submission off until it is: contact Orbs in the [dTWAP Support Group](https://t.me/dTWAPSupportGroup).
{% endhint %}

## Check that it works

Run your build and type checks, then test in a browser:

- a disconnected preview, connect and switch network controls;
- a token list that fails to load, and a real zero balance next to a failed RPC read;
- amounts for tokens with different decimals, and stale quotes cleared when the pair or amount changes;
- missing USD price and missing config states keep submission off.

A mocked token list, balance or quote is a prototype, not a live integration. Signing, submission and cancel need a funded wallet and explicit approval for a live test.

## Next

- [Add stop loss and take profit to a wallet](sltp-wallet.md)
- [How do I add advanced orders to a wallet app?](../../answers/wallet-advanced-orders.md)
- [Can a bank or neobank offer limit and stop orders without custody?](../../answers/banks-advanced-orders.md)
