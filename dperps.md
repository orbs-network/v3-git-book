---
description: "Orbs dPERPS lets anyone launch a perps exchange under its own brand, with no code in the partner portal or through the Perps API."
---

# dPERPS

dPERPS (formerly Perpetual Hub and Perpetual Hub Ultra) puts what a perpetual futures venue needs into one Orbs stack: execution, hedging, liquidation, pricing, settlement and a branded trading interface. A venue offers perps without assembling separate providers.

## Who it is for

- **DEXs** that want perps next to spot, under the same brand. See [Perps in your DEX](dperps/perps-in-your-dex.md).
- **KOLs and trading groups** that want an exchange of their own for their community. See [For KOLs and groups](dperps/kols.md).
- **Apps and wallets** that want a perps trading screen for their users, with crypto perpetuals and tokenised equity markets.
- **Backends** that trade from a server over REST and WebSocket. See [Perps API](dperps/api.md).

## What is in the stack

Every component runs in house on Orbs L3, including matching, position management and settlement; deposits and withdrawals happen on the underlying chain.

- **Pricing**: a signed mark price feed drives risk calculations, funding rates and liquidation decisions.
- **Execution**: market and limit orders, stop loss, take profit and brackets.
- **Position management**: positions, leverage, margin and exposure per account.
- **Hedging**: whitelisted hedgers hedge across multiple deep liquidity venues.
- **Liquidation**: real time solvency checks close positions that breach maintenance margin.
- **Settlement**: state lives in one Merkle tree, and state roots are committed onchain through a rollup contract.

## Two ways in

### No code: the partner portal

Set up the venue in the [partner portal](https://launch.orbs.network/): choose networks, name the app, set a revenue wallet and an optional extra trading fee, fund the trading deposit and submit. Orbs activates the venue and provides the branded trading interface and the infrastructure behind it. Traders connect their own wallets. Steps: [Launch a perps exchange](dperps/launch.md).

### Code: the Perps API

The [Perps API](dperps/api.md) is REST plus WebSocket for a server side trading account. The default lane is `global` on Arbitrum One (chain ID `42161`) with USDC collateral, and every request carries the partner chain key:

{% code title="Check the Global lane" %}
```bash
curl --fail-with-body "https://perps-api.orbs.network/api/v1/config" \
  -H "X-Partner-Chain-Key: global:42161"
```
{% endcode %}

{% code title="Response" %}
```json
{
  "chainId": 42161,
  "contractAddress": "0xd2c8793397036f6D2F60A93D3eB28295a3F1B102",
  "usdcAddress": "0xaf88d065e77c8cC2239327C5EDb3A432268e5831"
}
```
{% endcode %}

Other partner lanes and chains are assigned during onboarding.

## Live on QuickSwap

QuickSwap chose Orbs as its perps provider after a governance vote with 81.8% approval. QuickSwap perps, powered by Orbs L3 technology, are live on Robinhood Chain, Arbitrum and BNB Chain since 3 Nov 2026, with up to 150x leverage (QuickSwap's own figure). Traders use it at [qperps.exchange](https://qperps.exchange).

## Security

The engine runs in an attested Trusted Execution Environment, session keys trade but cannot withdraw, and withdrawals are signed by the account wallet and pay out to that same wallet. Details: [Security model](dperps/security.md).

{% hint style="info" %}
dPERPS is beta software under active development. Read the [Risk notice](dperps/risk.md) before you put funds in.
{% endhint %}

## Next steps

Trading fees come from fee tiers and are reported in basis points. The share a venue earns is set per partner during onboarding; see [Fees and builder share](dperps/fees.md).

- [Launch a perps exchange](dperps/launch.md): Partner portal or Perps API, from setup to a live branded venue.
- [Perps API quickstart](quickstart/perps-exchange.md): Connect a backend and place a first small order.
- [Perps API](dperps/api.md): REST and WebSocket for server side trading.
