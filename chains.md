---
description: "Orbs dSPOT orders run on every chain in the Spot configuration, including Robinhood Chain, and dPERPS runs its default Global lane on Arbitrum One."
---

# Supported chains

This table is generated from the [Spot configuration](https://github.com/orbs-network/spot/blob/master/config.json), the source of truth for limit orders, TWAP and DCA, and stop loss and take profit. The `"*"` key in that file holds shared defaults and is not a network.

| Chain ID | Network | Spot config entry |
| --- | --- | --- |
| 1 | Ethereum | [config.json key "1"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 10 | Optimism | [config.json key "10"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 14 | Flare | [config.json key "14"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 56 | BNB Chain | [config.json key "56"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 130 | Unichain | [config.json key "130"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 137 | Polygon | [config.json key "137"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 143 | Monad | [config.json key "143"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 146 | Sonic | [config.json key "146"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 999 | HyperEVM | [config.json key "999"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 1329 | Sei | [config.json key "1329"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 4326 | MegaETH | [config.json key "4326"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 4663 | Robinhood Chain | [config.json key "4663"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 5000 | Mantle | [config.json key "5000"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 8453 | Base | [config.json key "8453"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 9745 | Plasma | [config.json key "9745"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 42161 | Arbitrum | [config.json key "42161"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 43114 | Avalanche | [config.json key "43114"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 57073 | Ink | [config.json key "57073"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 59144 | Linea | [config.json key "59144"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 80094 | Berachain | [config.json key "80094"](https://github.com/orbs-network/spot/blob/master/config.json) |
| 747474 | Katana | [config.json key "747474"](https://github.com/orbs-network/spot/blob/master/config.json) |

Generated from [spot/config.json](https://github.com/orbs-network/spot/blob/master/config.json) on 14 Dec 2026.

A chain counts as supported only when it is listed in the configuration, has all six core contracts deployed and has at least one deployed shared or chain specific adapter. Existing deployments on other chains do not extend this list.

## Protocol coverage and partner availability

The table shows where the protocol runs. Whether your partner ID is enabled on a chain is a separate check:

- **SDK integrations**: initialize with `createClient(partner, chainId)`, which reads and validates the partner config for that chain and fails if it is missing. In React, `AdvancedOrdersProvider` does this and reconfigures the client when the partner or chain changes.
- **API only**: fetch `GET https://order-sink-v2.orbs.network/config?partner={partner}&chain={chainId}`. If it fails or the domain and witness chain IDs differ from the connected chain, block signing.

If the selected chain is not available for the partner, show that clearly and keep order creation disabled. Do not substitute another chain.

## Swap Aggregator chains

Swap Aggregator (formerly Liquidity Hub) coverage is confirmed per partner during onboarding. The chain list on the old docs site dates from September 2026 and is out of date: it still includes Fantom, Polygon zkEVM and Blast and does not include Robinhood Chain. The Orbs reference app now uses the same 23 networks and partner filtering for swaps and advanced orders, excluding Fantom and Polygon zkEVM. A listed network never guarantees a quote for every token pair or amount.

## Robinhood Chain

Robinhood Chain uses chain ID `4663` and is in the Spot protocol config. dSPOT is not yet live in production there. Orbs dPERPS powers QuickSwap perps on Robinhood Chain. See [Robinhood Chain](dspot/guides/robinhood-chain.md).

## dPERPS chains

- **Default Global lane**: Arbitrum One (chain ID `42161`), partner chain key `global:42161`, settled in real USDC. See [Connection](dperps/api/connection.md).
- **QuickSwap perps**: live on Robinhood Chain, Arbitrum and BNB Chain since 3 Nov 2026.

Other dPERPS lanes are assigned per partner during onboarding.

## Related

- [Contracts and addresses](contracts.md)
- [Partner config and fees](dspot/integrate/partner-config.md)
- [Get a partner ID](partner-id.md)
