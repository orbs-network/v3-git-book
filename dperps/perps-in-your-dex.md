---
description: "Add Orbs dPERPS. Orbs runs the perps stack and a trading interface branded for your DEX, so your users trade perpetual futures next to spot. QuickSwap did this after a governance vote with 81.8% approval."
---

# How do I add perps to an existing DEX?

Perps need a trading engine (pricing, margin, liquidation, settlement) and liquidity behind it. Orbs dPERPS provides both, plus an interface in the DEX's brand, and runs the stack on Orbs L3. The DEX keeps its users and brand.

## How it works

1. **Set up the venue.** Use the no code [partner portal](https://launch.orbs.network/), or agree chain, markets and terms with Orbs at [orbs.com/contact](https://www.orbs.com/contact/).
2. **Orbs assigns a partner lane.** Your DEX gets a partner ID per chain. Signatures, deposits and account state are scoped to that lane.
3. **Your users trade on a branded interface.** Matching, position management and settlement run on Orbs L3; deposits and withdrawals happen on the chain itself.
4. **Orbs hedges and liquidates.** Hedging runs across multiple deep liquidity venues, and positions that breach maintenance margin are liquidated automatically.

Details: [Launch a perps exchange](launch.md).

## The live example: QuickSwap

QuickSwap, a long standing Orbs integration partner, adopted Orbs as its perps provider after a governance vote (81.8% approval). QuickSwap perps, powered by Orbs L3 technology, are live on Robinhood Chain, Arbitrum and BNB Chain since 3 Nov 2026, with up to 150x leverage (QuickSwap's own figure). Traders use it at [qperps.exchange](https://qperps.exchange).

## What your traders get

- **Perps under your DEX's brand**, with TradingView charts.
- **Order types**: market and limit orders, stop loss, take profit and brackets.
- **Markets**: crypto perpetuals and tokenised equity markets. See [Markets](markets.md).
- **Wallet controlled withdrawals**: session keys can trade but cannot withdraw; each withdrawal needs the trader's wallet signature.
- **Execution in a TEE**: every trade, position update and liquidation runs in a Trusted Execution Environment. See [Security](security.md).

## Supported chains

The Perps API documents the Global lane on Arbitrum One (chain ID `42161`) with USDC as collateral. QuickSwap runs on Robinhood Chain, Arbitrum and BNB Chain. Other chains for a new DEX are assigned during onboarding.

## FAQ

### Can the same DEX also add limit orders and stop loss for spot?

Yes, through Orbs dSPOT, a separate integration for limit, TWAP, stop loss and take profit orders next to the swap box. Start at [dSPOT](../dspot.md).

### What does a DEX earn from perps?

A DEX earns a builder share of the trading fees on its venue. Terms are set per partner during onboarding. Contact the Orbs team through [Get help](../help.md). See [Fees and builder share](fees.md).

### Does a DEX need a governance vote to add perps?

That depends on the DEX's own governance. QuickSwap chose to hold one (see above).

## Related

- [dPERPS overview](../dperps.md)
- [For KOLs and groups](kols.md)
- [Perps API](api.md)
