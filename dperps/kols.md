---
description: "Yes. With Orbs dPERPS, a KOL or trading group launches a perps exchange under its own brand, and Orbs runs the trading infrastructure behind it."
---

# Can a KOL or trading group launch its own perps exchange?

A KOL or trading group can run its own venue instead of sending followers to someone else's exchange. Orbs dPERPS provides the stack (execution, hedging, liquidation, pricing, settlement) and a branded interface; the group brings the community and earns a share of trading fees, with terms set during onboarding.

## How it works

1. **Set up in the partner portal.** Open the [partner portal](https://launch.orbs.network/), choose networks, name the venue after the group and set a revenue wallet. For markets or volume questions, contact Orbs at [orbs.com/contact](https://www.orbs.com/contact/).
2. **Orbs activates your lane.** Your venue gets its own partner ID and chain; orders, deposits and account state are scoped to it.
3. **Your venue goes live under your brand.** Orbs provides the branded interface and runs the engine on Orbs L3.
4. **Your community trades.** Traders deposit collateral onchain, trade from the interface, and withdraw with their own wallet signature.

Full sequence: [Launch a perps exchange](launch.md).

## What the community gets

- **A venue that carries the group's name**, not a referral link to another exchange.
- **Familiar order types**: market and limit orders, stop loss, take profit and brackets, with TradingView charts.
- **Markets**: crypto perpetuals and tokenised equity markets. See [Markets](markets.md).
- **Depth from day one**: Orbs hedges across multiple deep liquidity venues, so the group does not need to bring its own liquidity.
- **Funds stay under each trader's wallet**: session keys can trade but cannot withdraw, and every withdrawal needs the trader's wallet signature.

{% hint style="info" %}
dPERPS is beta software. Show your community the [Risk notice](risk.md) before they trade with leverage.
{% endhint %}

## Supported chains

The Perps API documents the Global lane on Arbitrum One (chain ID `42161`, USDC collateral). Other chains for a new venue are assigned during onboarding. Live venue chains are on [Add perps to a DEX](perps-in-your-dex.md#supported-chains).

## FAQ

### How does a KOL or trading group earn from its exchange?

The venue earns a share of the trading fees its community pays. Terms are set per partner during onboarding. Contact the Orbs team through [Get help](../help.md). Tiers and rates: [Fees and builder share](fees.md).

### Does the group need its own developers?

Not to run the engine: Orbs runs execution, hedging, liquidation and settlement, and provides the branded interface. Setup work on the group's side is agreed with the Orbs team during onboarding.

### Is any branded perps venue live on dPERPS today?

Yes. QuickSwap perps, powered by Orbs L3 technology, are live since 3 Nov 2026 at [qperps.exchange](https://qperps.exchange). Details: [Add perps to a DEX](perps-in-your-dex.md#the-live-example-quickswap).

## Related

- [dPERPS overview](../dperps.md)
- [Launch a perps exchange](launch.md)
- [Builder terms](terms.md)
