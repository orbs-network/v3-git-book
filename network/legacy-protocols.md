---
description: "Where every old Orbs docs page now lives. Old v3, orbs-integrations and docs.orbs.com URLs forward to the pages listed here."
---

# Legacy protocol pages

The Orbs docs used to live on three sites: the v3 GitBook at docs.orbs.network/v3, the orbs-integrations pages, and the old docs site (docs.orbs.com, which forwards here). Each old page permanently redirects to its closest new page, never the home page, and Markdown copies forward too (`/v3/<path>.md` to `/<newpath>.md`). Renamed products (Liquidity Hub is now Swap Aggregator, Perpetual Hub Ultra is dPERPS) are listed on [Product names](../concepts/names.md).

## v3 and orbs-integrations pages

| Old page | New page |
| --- | --- |
| `/v3` What is Orbs? | [How Orbs L3 works](../network.md) |
| `/v3/overview/layer-3-protocol`, `running-on-evm-and-ton`, `network-diagram` | [How Orbs L3 works](../network.md) |
| `/v3/overview/enhanced-execution` | [Execution services](execution-services.md) |
| `/v3/overview/l3-for-advanced-trading` | [Who executes orders](../concepts/who-executes-orders.md) |
| `/v3/overview/white-papers-and-spec` | [White papers](white-papers.md) |
| `/v3/orbs-lambda/*` (16 pages) | [Orbs Lambda](lambda.md) |
| `/v3/orbs-vm/*` (15 pages) | [Orbs VM](vm.md) |
| `/v3/protocols/liquidity-hub` | [Swap Aggregator](../dspot/swap-aggregator.md) |
| `/v3/protocols/liquidity-hub/integration-spec` | [Swap Aggregator TypeScript SDK](../dspot/swap-aggregator/typescript-sdk.md) |
| `/v3/protocols/perpetual-hub` | [dPERPS](../dperps.md) |
| `/v3/protocols/dtwap-protocol` | [TWAP and DCA](../dspot/twap.md) |
| `/v3/protocols/dtwap-protocol/integration-spec` | [React SDK](../dspot/integrate/react-sdk.md) |
| `/v3/protocols/dtwap-protocol/network-diagram` | [How orders protect users](../concepts/how-orders-protect-users.md) |
| `/v3/protocols/dtwap-protocol/dtwap-tutorial` | [TWAP or recurring buys](../dspot/guides/twap-recurring.md) |
| `/v3/protocols/dlimit-protocol` | [Limit orders](../dspot/limit-orders.md) |
| `/v3/protocols/dlimit-protocol/integration-spec` | [React SDK](../dspot/integrate/react-sdk.md) |
| `/v3/protocols/dlimit-protocol/dlimit-tutorial` | [Quickstart: limit order](../quickstart/limit-order.md) |
| `/v3/protocols/dtwap-protocol/faq`, `/v3/protocols/dlimit-protocol/faq` | [FAQ and questions](../questions.md) |
| `/v3/protocols/dsltp-protocol` | [Stop loss and take profit](../dspot/stop-loss-take-profit.md) |
| `/v3/protocols/orbs-agentic` | [Build with AI](../ai.md) |
| `/v3/protocols/orbs-institutional` | [Banks and neobanks](../answers/banks-advanced-orders.md) |
| `/v3/governance/orbs-dao` | [Orbs DAO](dao.md) |
| `/v3/community-projects/*` (Notification Protocol, TON Access, TON Vote) | [Archive: TON projects](archive.md) |
| `/orbs-integrations` index | [dSPOT](../dspot.md) |
| `/orbs-integrations/liquidity-hub-sdk*` (5 pages) | [Swap Aggregator TypeScript SDK](../dspot/swap-aggregator/typescript-sdk.md) |
| `/orbs-integrations/swap-ui-library*` (4 pages) | [React SDK](../dspot/integrate/react-sdk.md) |
| `/orbs-integrations/twap-sdk*` (4 pages) | [React SDK](../dspot/integrate/react-sdk.md) |

Three empty placeholder pages in each of the v3 Lambda and VM sections forward to the merged page. Forwards stay in place for [CONFIRM: months to keep forwards].

## Old docs site (docs.orbs.com)

| Old page | New page |
| --- | --- |
| `/` | [Welcome](../README.md) |
| `/liquidity-hub/shared` | [Swap Aggregator](../dspot/swap-aggregator.md) |
| `/liquidity-hub` | [Swap Aggregator TypeScript SDK](../dspot/swap-aggregator/typescript-sdk.md) |
| `/liquidity-hub/direct` | [Swap Aggregator API only](../dspot/swap-aggregator/api.md) |
| `/advanced-orders/shared` | [dSPOT](../dspot.md) |
| `/advanced-orders/react` | [React SDK](../dspot/integrate/react-sdk.md) |
| `/advanced-orders/typescript` | [TypeScript SDK](../dspot/integrate/typescript-sdk.md) |
| `/advanced-orders/direct` | [API only](../dspot/integrate/api.md) |
| `/perps/api` | [Perps API](../dperps/api.md) |
| `/llms.txt` | [llms.txt](../ai/llms-txt.md) |

The Vercel mirror (`spot-integration-docs.vercel.app`) forwards on the same paths. Servers cannot redirect anchors, so a small script maps old `/perps/api` anchors (such as `#connection-and-conventions`) to the new Perps API child pages.

## Legacy packages

These npm packages belong to the old docs and are not used in new integrations.

| Legacy package | Replacement | Notes |
| --- | --- | --- |
| `@orbs-network/liquidity-hub-sdk` (last release 1.1.1) | `@orbs-network/spot-ui` (also the Swap Aggregator SDK) | Deprecated on npm, which links a [migration guide](https://github.com/orbs-network/spot-ui/blob/master/packages/spot-ui/README.md#migrating-from-liquidity-hub) |
| `@orbs-network/twap-sdk`, `@orbs-network/twap-ui` | `@orbs-network/spot-react` (React), `@orbs-network/spot-ui` (TypeScript) | twap-ui repository archived |
| `@orbs-network/liquidity-hub-ui` | `@orbs-network/spot-ui` | |

{% hint style="info" %}
Only liquidity-hub-sdk carries an npm deprecation notice today. twap-sdk, twap-ui and liquidity-hub-ui are legacy in these docs but not yet flagged on npm, so treat them as legacy even without a notice.
{% endhint %}

Current packages and versions are on [SDKs](../sdks.md).
