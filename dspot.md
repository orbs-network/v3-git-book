---
description: "Orbs dSPOT is one API and SDK family for four spot order types: Swap Aggregator, limit orders, TWAP and DCA, and stop loss and take profit."
---

# dSPOT

Orbs dSPOT gives your users full venue spot trading tools without you building or running them. You keep your interface, tokens, prices and wallet connection; dSPOT supplies quotes, order logic, signing payloads and execution, powered by Orbs L3 technology. Funds stay in the user's wallet until a fill.

## When to use it

- **You run a DEX** and want limit, TWAP, stop loss and take profit next to your swap box, or better swap prices with your own router kept as the fallback.
- **You run a wallet or app** and want advanced orders that users sign with the wallet they already have, with no smart contract wallet.
- **You build agents or a backend** that turn a trading intent into a signed order through the API or the [agent skill](ai/skill.md).
- **You do not want to run keepers or bots.** Orbs L3 nodes watch open orders and fill them when their conditions are met.

## The four order types

| Order type | What it does | Example intent (from the docs) | Protocol name |
| --- | --- | --- | --- |
| [Swap Aggregator](dspot/swap-aggregator.md) | Swaps now from a current quote, compared against your own route. | "Exchange 100 USDC for WETH." | Formerly Liquidity Hub |
| [Limit orders](dspot/limit-orders.md) | Waits until the input buys at least the user's minimum output, until it expires. | "Exchange 1 WETH only if I can receive at least 3,000 USDC." | dLIMIT |
| [TWAP and DCA](dspot/twap.md) | Splits a total amount into smaller trades spaced over time, with an optional limit per fill. | "Exchange 1,000 USDC for WETH in 10 trades of 100 USDC, spaced 10 minutes apart." | dTWAP |
| [Stop loss and take profit](dspot/stop-loss-take-profit.md) | Becomes eligible when a lower (stop loss) or upper (take profit) price trigger is reached. | "Trigger a sale of my WETH if its price falls to my lower threshold." | dSLTP |

Use the Swap Aggregator to trade now, the other three when execution depends on time or price. Triggers make an order eligible but do not guarantee a fill at the trigger price; orders can stay partly filled or unfilled.

## How it works

1. **Quote.** Read the partner configuration and get a current quote (a swap quote, or your market quote turned into order values).
2. **Sign.** The user approves once and signs one EIP-712 order. Placing is gasless; approval, wrap and onchain cancel need gas.
3. **Fill.** Orbs L3 nodes fill the order when its conditions are met, and the contracts refuse any fill that breaks the signed minimum output, oracle price protection or deadline.

Your app then shows fills from history and lets the user cancel future fills. Details: [How it works](dspot/how-it-works.md).

## Supported chains

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](chains.md)).

Protocol coverage and partner availability are separate: `createClient(partner, chainId)` fails for a partner and chain that are not configured, so check before showing order forms. Swap Aggregator chain coverage is listed on [its own page](dspot/swap-aggregator.md#supported-chains). Full list with chain IDs: [Supported chains](chains.md).

Private and Sealed Orders are also available for integrations that need them. Contact the Orbs team to discuss access.

## Fees

Fees come from the partner configuration and signed order template, with no universal rate; terms are set per partner during onboarding. `displayFeePercent` only displays an estimate. See [Fees and rev share](concepts/fees.md).

## Integrate

Start with your partner ID, or `"external"` (API) / `Partners.External` (SDK); no request needed. See [Partner ID](partner-id.md).

- [React SDK](dspot/integrate/react-sdk.md): Provider and hooks for limit, TWAP, stop loss and take profit forms in a React app.
- [TypeScript SDK](dspot/integrate/typescript-sdk.md): Framework neutral client for quotes, order calculation, signing payloads and history.
- [API only](dspot/integrate/api.md): Build the HTTP requests and EIP-712 payloads yourself, from any language.

Common integration questions, each with its own page: [FAQ and questions](questions.md).
