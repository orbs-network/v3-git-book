---
description: "Orbs dSPOT is one API and SDK family for four order types (Swap Aggregator, limit orders, TWAP and DCA, stop loss and take profit), and Orbs dPERPS is perpetual futures."
---

# Product names

Orbs products have been renamed more than once, so older posts, packages and code use old names. This page maps each to today's name. Use plain names in your UI; protocol names (dLIMIT, dTWAP, dSLTP) are for docs and code.

## Names at a glance

| Plain name | Protocol name | Old names | What it is |
| --- | --- | --- | --- |
| dSPOT | dSPOT | Advanced Orders, Spot | The whole Orbs spot product: one API and SDK family for the four order types below. |
| Swap Aggregator | none | Liquidity Hub, LH, Swap, Swap Routing | Best price swaps from many liquidity sources, with your own DEX route kept as the fallback. |
| Limit orders | dLIMIT | dLIMIT Protocol | The order fills only at the user's price or better, before its deadline. |
| TWAP and DCA | dTWAP | dTWAP Protocol, Scheduled Orders | A large trade is split into smaller trades over time, or a buy repeats on a schedule. |
| Stop loss and take profit | dSLTP | dSLTP Protocol, stop orders | The order becomes eligible when the price falls to a floor or rises to a target. |
| Perpetual futures | dPERPS | Perpetual Hub, Perpetual Hub Ultra, Perps | Anyone can launch a perps exchange under their own brand, or trade from a backend through the Perps API. |
| Orbs L3 | Orbs L3 | Layer 3, decentralized backend | The Orbs execution layer. Orbs L3 nodes execute dSPOT orders, and the dPERPS engine runs on Orbs L3. |

## How the four dSPOT order types relate

All four share one signed order format and the same contracts, differing only in a few signed values:

- **Limit orders (dLIMIT)**: one fill, with a minimum output (`output.limit` above zero).
- **TWAP and DCA (dTWAP)**: several fills, a fixed size per fill and a delay between fills (`epoch`).
- **Stop loss and take profit (dSLTP)**: one fill that becomes eligible at a lower trigger (`triggerLower`) or an upper trigger (`triggerUpper`).
- **Swap Aggregator**: a swap from a current quote, signed with one limit trade and a short lifetime.

In the SDKs, the same four advanced types appear as the `OrderType` values `TWAP`, `LIMIT`, `STOP_LOSS` and `TAKE_PROFIT`. Swaps use quotes directly and have no `OrderType` value.

## Other renamed terms

- **Direct API** is now **API only**: you build the HTTP requests and the EIP-712 payload yourself. See [API only](../dspot/integrate/api.md).
- **MCP Skill** is now **Agent skill**. See [Agent skill](../ai/skill.md).
- **Orbs Agentic** is now the [Build with AI](../ai.md) section of these docs.
- **Advanced Orders** as a group is now **dSPOT order types**.
- **Packages**: `@orbs-network/twap-sdk` and `@orbs-network/twap-ui` are replaced by `@orbs-network/spot-react`. `@orbs-network/liquidity-hub-sdk` is deprecated, and npm points to `@orbs-network/spot-ui`. See [SDKs and packages](../sdks.md).

## Common mix ups

- **"Liquidity Hub is a separate product."** It is not. Swap Aggregator (formerly Liquidity Hub) is one of the four parts of dSPOT and uses the same SDKs.
- **"The docs live on docs.orbs.com."** The docs live on docs.orbs.network. docs.orbs.com is the old docs site, which forwards here.
- **"Guardians or takers execute the orders."** Older pages describe the first dTWAP contracts that way. In these docs, dSPOT orders are executed by Orbs L3 nodes. Guardians appear only on the Network pages about staking. See [Who executes orders](who-executes-orders.md).
- **"dSLTP is not a real name."** It is: dSLTP is the Orbs protocol name for stop loss and take profit. The old orbs.com/dsltp address now forwards to the dSPOT page.
- **"dPERPS is a dSPOT order type."** It is not. dPERPS is a separate product with its own API, signing model and security model. See [dPERPS](../dperps.md).
- **"Partners integrate Orbs L3."** Partner products are powered by Orbs L3 technology. Integrators add dSPOT or dPERPS; Orbs L3 is the infrastructure underneath.

## Related

- [How orders protect users](how-orders-protect-users.md)
- [Who executes orders](who-executes-orders.md)
- [SDKs and packages](../sdks.md)
