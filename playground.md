---
description: "Orbs offers three browser tools for dSPOT development, a developer playground for swaps and every order type, an EIP-712 order preview, and an example swap app in dev mode."
---

# Playground

Use these tools to see Orbs dSPOT working before you write code, and to check the payloads your integration builds. All three connect to real wallets on real chains, so treat every signature and transaction as live.

## Developer playground

[swap.orbs.network/dev](https://swap.orbs.network/dev) is the developer mode of the Orbs reference app, built on the dSPOT TypeScript SDK. It opens with tabs for **Swap**, **TWAP**, **Limit**, **Stop Loss** and **Take Profit**, a wallet connect button, trade settings, and links to dPERPS and to **Activity** (order tools at `/dev/orders`).

A short walkthrough (**Developer mode, 1 of 4**) starts on first visit. Its first step, **Open Spot Docs**, points to client setup, quote freshness, token approval, order signing, submission and settlement, then moves on to **Inspect Quote**. The `/dev` route adds demos, step by step execution, SDK examples and larger data panels on top of the normal trading forms. It uses the `external` partner.

Open a tab directly with a query parameter, for example [swap.orbs.network/dev?tab=twap](https://swap.orbs.network/dev?tab=twap).

## EIP-712 order preview

[playground.orbs.network/developers/eip712](https://playground.orbs.network/developers/eip712) checks an order before anyone signs it. Paste the unsigned typed data JSON, including `domain`, `types`, `primaryType` and `message`, and select **Preview order**. The page shows what the order sells, what it receives and when it can execute; **Load example** fills in a sample.

**Technical details** lists the checks on typed data structure, slippage range, agreement between the permit and the order, timing and input amounts. Pasted JSON alone is not compared with your app's form or SDK configuration, and the preview says when that context is missing. It reads values in your browser and does not sign, place or change an order.

## Example app in dev mode

[orbs-spot.vercel.app/?devMode=true](https://orbs-spot.vercel.app/?devMode=true) is a simple swap screen marked **Dev mode**, with From and To fields, a **Slippage Tolerance** setting and a **Liquidity Hub Docs** link that goes to the old docs site. Use it for a quick swap check; for advanced orders, use the developer playground above.

## Run the reference app locally

The developer playground is the open source [orbs-spot](https://github.com/orbs-network/orbs-spot) app. From the repository root:

{% code title="Terminal" %}
```bash
yarn install --frozen-lockfile
yarn dev
```
{% endcode %}

The app runs on `http://localhost:3000`. Open `/dev` for the developer tools. To test with another partner, open `/?tab=twap&debug=true`: a searchable partner selector appears next to the chain selector, and the network picker then lists only the chains that partner supports. WalletConnect needs `NEXT_PUBLIC_PROJECT_ID` and an allowlisted domain in the Reown dashboard.

{% hint style="warning" %}
Orders placed in these tools are real. Use an explicitly funded development wallet and small amounts: execution can spend funds before you cancel, and cancel does not reverse earlier fills.
{% endhint %}

## Related

- [How orders protect users](concepts/how-orders-protect-users.md)
- [SDKs and packages](sdks.md)
- [Quickstart: limit order](quickstart/limit-order.md)
