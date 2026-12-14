---
description: "Dated changes to Orbs dSPOT, dPERPS, the Orbs SDK packages and these docs, newest first."
---

# Changelog

This changelog lists dated changes to Orbs dSPOT, dPERPS, the Orbs npm packages and the docs. Package dates come from the npm registry. Each entry has tags for the filter: dSPOT, dPERPS, Chains, SDK, AI tools, Docs.

## 25 Nov 2026: Docs reorganised, dPERPS first

The docs now open with dPERPS: launch a perps exchange with no code in the [partner portal](https://launch.orbs.network/) or through the [Perps API quickstart](quickstart/perps-exchange.md). The header has six sections (Get started, dPERPS, dSPOT, Build with AI, Network, Reference), and every earlier URL still works.

Tags: Docs, dPERPS

## [CONFIRM: launch date]: Docs move to docs.orbs.network

The Orbs developer docs now live in one place, docs.orbs.network. The old docs site (docs.orbs.com) and the old `/v3` and `/orbs-integrations` pages forward to their new homes with permanent redirects, including the `.md` copies; the full map is on [Legacy protocol pages](network/legacy-protocols.md). Liquidity Hub is now Swap Aggregator, Direct API is now API only, MCP Skill is now Agent skill, and Perpetual Hub is now dPERPS (see [Product names](concepts/names.md)).

Tags: Docs

## 17 Nov 2026: Docs synced with the updated old docs site and SDK 2.2.6

The Orbs docs now match the Orbs Spot and Perps guides updated on 17 Nov 2026 and `@orbs-network/spot-react` and `@orbs-network/spot-ui` 2.2.6 (2.2.5 and 2.2.6 were published on 16 Nov 2026).

- **Applied dev review:** 89 placeholders resolved from sources or replaced with clear availability statements (partner terms are set during onboarding, support in the [dTWAP Support Group](https://t.me/dTWAPSupportGroup)); 21 remain open.
- **Swap Aggregator:** the old Liquidity Hub pages now redirect to the Spot swap guide. The [TypeScript SDK](dspot/swap-aggregator/typescript-sdk.md) page adds `getTokenUsd`, `getSwapSlippage`, approval cap semantics and the Liquidity Hub migration skill. The hub.orbs.network [API only](dspot/swap-aggregator/api.md) flow is now marked legacy.
- **Advanced orders:** `minTradeSizeUsd` is now any finite positive value set by the integration (it was 10 or higher). History options `getv1orders` and `legacyOrders`, and `notReadyReason`, are documented. The TypeScript SDK page now names the native input flag `inputIsNative` and describes the 60 second shared client cache. The dSPOT overview mentions Private and Sealed Orders (contact the Orbs team).
- **AI tools:** four integration skills, including `liquidity-hub-to-spot-swap-migration`, each also bundled inside the npm package. See [Agent skill](ai/skill.md).
- **dPERPS API:** exact decimal prices (`priceDecimal`, `stopPriceDecimal`), `requestId` idempotency for order placement, new error codes, and reasons a pending order is not executing. See [Reliability](dperps/api/reliability.md).

Tags: dSPOT, dPERPS, SDK, AI tools, Docs

## 16 Nov 2026: spot-react and spot-ui 2.2.4

`@orbs-network/spot-react` 2.2.4 and `@orbs-network/spot-ui` 2.2.4 are on npm. They follow 2.2.1, 2.2.2 and 2.2.3, all published on 15 Nov 2026. No separate release notes are published; see the package pages on npm.

Tags: dSPOT, SDK

## 11 Nov 2026: spot-react and spot-ui 2.2.0

`@orbs-network/spot-react` and `@orbs-network/spot-ui` moved to the 2.2 line with version 2.2.0. No separate release notes are published; see the package pages on npm. Install with the [React SDK](dspot/integrate/react-sdk.md) or [TypeScript SDK](dspot/integrate/typescript-sdk.md) guide.

Tags: dSPOT, SDK

## 3 Nov 2026: QuickSwap perps on Robinhood Chain, Arbitrum and BNB Chain

QuickSwap perps, built on dPERPS, went multichain on Robinhood Chain, Arbitrum and BNB Chain, with up to 150x leverage by QuickSwap's own figure. QuickSwap chose Orbs as its perps provider after a governance vote with 81.8% approval. See [dPERPS](dperps.md).

Tags: dPERPS, Chains

## 29 Oct 2026: spot and spot-skill 2.13.0

The protocol package `@orbs-network/spot` 2.13.0 and the agent skill `@orbs-network/spot-skill` 2.13.0 are on npm. The previous release, 2.12.1, shipped on 14 Oct 2026. No separate release notes are published; see the package pages on npm. See [Agent skill](ai/skill.md).

Tags: dSPOT, AI tools, SDK

## 25 Oct 2026: Perps API v1 guide updated

The Perps API v1 integration guide was updated on 25 Oct 2026, with read only checks of the Global lane on Arbitrum One (`global:42161`) against `https://perps-api.orbs.network`. The guide is now split into the [Perps API](dperps/api.md) pages and the [Perps REST](api/perps.md) reference.

Tags: dPERPS, Docs

## 8 Sep 2026: liquidity-hub-sdk 1.1.1, last release

`@orbs-network/liquidity-hub-sdk` 1.1.1 is the last release of the old Liquidity Hub SDK. npm now marks the package deprecated and points to `@orbs-network/spot-ui`, which is also the Swap Aggregator SDK. See [Swap Aggregator TypeScript SDK](dspot/swap-aggregator/typescript-sdk.md).

Tags: dSPOT, SDK

RSS: built into Fern changelog.
