---
description: "Every Orbs dSPOT integration runs under a partner ID. The partner config, fetched from Order Sink or loaded by the SDK, supplies the signing domain, protocol addresses, exchange adapter and fee reference for each chain."
---

# Partner config and fees

The partner ID tells Orbs dSPOT which integration an order belongs to. It selects the server side configuration for each chain and ties the order history to your app. You do not need to request one to start.

## Choose your partner ID

- **Your DEX already has a partner ID:** use it. In the SDKs, use the matching `Partners` enum member (for example `Partners.Quick` sends `quick`).
- **No partner ID yet:** use `"external"` in API calls, or `Partners.External` in the TypeScript and React SDKs.

Never infer the ID from a DEX name, hostname or chain, and never borrow another DEX's partner ID to make a demo work. Use the same ID for creating, listing and cancelling orders. How to get your own partner ID is on [Get your partner ID](../../partner-id.md).

## Load the config

| Integration | Configuration |
| --- | --- |
| API only | `GET https://order-sink-v2.orbs.network/config?partner={partner}&chain={chainId}`. Preserve the returned domain, types, protocol addresses, adapter and fee reference. |
| TypeScript SDK | `createClient(partner, chainId)`. Reuse the client for that partner and chain. |
| React SDK | Pass `partner` and `chainId` to `AdvancedOrdersProvider`; a partner or chain change reconfigures the client. |
| Agent skill | Follow the [published skill](https://github.com/orbs-network/spot/tree/master/skill) for its configuration workflow. |

The SDK reads the same `/config` endpoint, validates the chain IDs and addresses, and exposes the result as `client.rePermitData`, `client.spenderAddress` and `client.exchangeAddress`. Do not fetch or rebuild the config in host code when you use an SDK.

## What to preserve

The config is the source of truth for everything the user signs. With the API, keep these fields exactly as returned:

- **Signing domain and types:** `domain` (`name`, `version`, `chainId`, `verifyingContract`), `types` and `primaryType`. The wallet receives them unchanged.
- **Protocol addresses:** `domain.verifyingContract` (RePermit: the ERC-20 approval spender and the cancel contract), `order.spender` (the reactor), `order.witness.reactor` and `order.witness.executor`.
- **Exchange block:** `order.witness.exchange` with `adapter` (the adapter that executes the swap), `ref` (an optional referral address), `share` (a server configured uint32 fee or referral share) and `data` (adapter calldata, `0x` when empty).
- **Exclusivity:** `order.witness.exclusivity`.
- **Fee reference:** keep the fee reference supplied by the config and the signed order template. Do not hardcode or replace it.

Reject the config and block signing if an address is missing, malformed or zero (zero is allowed only for `ref`), if `spender` differs from `reactor`, or if the domain or witness chain ID differs from the connected chain. The shared contract addresses are listed on [Contracts and addresses](../../contracts.md), but always use the values from the config at runtime.

## Check chain support

Protocol coverage and partner availability are separate. The dSPOT protocol config covers these networks:

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](../../chains.md)).

A partner may be enabled on only some of them. Confirm the partner supports the connected chain before you enable order creation:

- **SDKs:** the SDKs have no partner chain list; partner discovery and the network selector belong to your app. `createClient(partner, chainId)` reads `/config` for that partner and chain and rejects a missing or invalid config. In React, `AdvancedOrdersProvider` does the same and reports a failure through `useClient()` and `errorFallback`.
- **API only:** validate the partner and chain config response.

If the chain is not supported, show the problem and do not switch to another chain. To enable a partner on a new chain, contact the [dTWAP Support Group](https://t.me/dTWAPSupportGroup) on Telegram, the contact the React SDK README gives for partner configuration.

## Fees

Fee configuration is shared across all integration methods. The [Spot config](https://github.com/orbs-network/spot/blob/master/config.json) lists fee contract addresses, which are not fee percentages, and the integration docs set no universal rate. Confirm the terms for your partner and chain with Orbs.

| Detail | How to handle it |
| --- | --- |
| Fee reference | Preserve the fee reference supplied by the trusted partner config and signed order template. Do not hardcode or replace it. |
| `displayFeePercent` | Optional estimate for the TypeScript and React form layers. It does not collect or subtract a fee. |
| `form.fees` | Display estimate as `raw`, `ui`, `usd` and `percentage`. Not the source of the protocol fee configuration. |
| Wallet gas | Wrapping, approval and onchain cancel cost network gas, separate from any displayed order fee. |

A missing display estimate does not mean an order has no fee. Show estimates that match your agreed partner terms. Integrator rev share is set per partner during onboarding. The step by step setup is in [Set your fee](../guides/set-fee.md), and worked examples are in [Fees and rev share](../../concepts/fees.md).
