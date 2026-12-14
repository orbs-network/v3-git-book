---
description: "Orbs dSPOT ships a React SDK (@orbs-network/spot-react) and a framework neutral TypeScript SDK (@orbs-network/spot-ui) that covers both advanced orders and Swap Aggregator swaps."
---

# SDKs and packages

You need at most one Orbs package in an app: `@orbs-network/spot-react` for React, or `@orbs-network/spot-ui` for anything else. Both talk to the same protocol and Order Sink service, and the API only path needs no package at all. Agents use the agent skill instead.

## Packages

| Package | Version | Use it for |
| --- | --- | --- |
| `@orbs-network/spot-react` | 2.2.6 | React SDK: provider, hooks, form state, submission, history and cancel for dSPOT orders. Re exports the public `spot-ui` API. |
| `@orbs-network/spot-ui` | 2.2.6 | Framework neutral TypeScript SDK: swap quotes, order calculation, signing payloads, submission and order status. Also the Swap Aggregator SDK. |
| `@orbs-network/spot` | 2.13.0 | The protocol package: contracts and configuration for noncustodial advanced order types on EVM chains. |
| `@orbs-network/spot-skill` | 2.13.0 | Agent skill for AI agents that place market, limit, TWAP, stop loss, take profit and delayed start orders. |
| `@orbs-network/swap-ui` | 0.0.66 | Optional UI helper used by the React SDK's full dialog example. |

`@orbs-network/spot-ui` has no React or wallet library dependency and runs in a modern browser or Node.js 18+ with `fetch`, `AbortController` and `BigInt`.

## Install

{% tabs %}

{% tab title="npm" %}

{% code title="Terminal" %}
```bash
npm install @orbs-network/spot-react@latest
# Optional UI helper:
npm install @orbs-network/swap-ui@latest @radix-ui/react-dialog
```
{% endcode %}

{% endtab %}

{% tab title="pnpm" %}

{% code title="Terminal" %}
```bash
pnpm add @orbs-network/spot-react@latest
# optional:
pnpm add @orbs-network/swap-ui@latest @radix-ui/react-dialog
```
{% endcode %}

{% endtab %}

{% tab title="yarn" %}

{% code title="Terminal" %}
```bash
yarn add @orbs-network/spot-react@latest
# optional:
yarn add @orbs-network/swap-ui@latest @radix-ui/react-dialog
```
{% endcode %}

{% endtab %}

{% endtabs %}

For a non React app, install the TypeScript SDK instead:

{% code title="Terminal" %}
```bash
npm install @orbs-network/spot-ui
```
{% endcode %}

The React SDK needs React `^18 || ^19`. Viem, Wagmi and Ethers are not package dependencies: your app supplies the wallet layer.

## Which one to pick

- **React app**: [React SDK](dspot/integrate/react-sdk.md) with `@orbs-network/spot-react`.
- **Vue, Angular, Svelte, vanilla or server side TypeScript**: [TypeScript SDK](dspot/integrate/typescript-sdk.md) with `@orbs-network/spot-ui`.
- **Swaps only**: [Swap Aggregator TypeScript SDK](dspot/swap-aggregator/typescript-sdk.md), also `@orbs-network/spot-ui`.
- **Another language, or full control of HTTP and EIP-712**: [API only](dspot/integrate/api.md), no package.
- **AI agents**: the [Agent skill](ai/skill.md) (`@orbs-network/spot-skill`, also on [ClawHub](https://clawhub.ai/eranp-orbs/spot-advanced-swap-orders)) or the hosted MCP endpoint `https://agents-sink.orbs.network/mcp`.

## Legacy packages

| Old package | Status | Use instead |
| --- | --- | --- |
| `@orbs-network/liquidity-hub-sdk` (1.1.1) | Deprecated on npm | `@orbs-network/spot-ui` |
| `@orbs-network/twap-sdk` | Legacy | `@orbs-network/spot-react` or `@orbs-network/spot-ui` |
| `@orbs-network/twap-ui` | Legacy, repo archived | `@orbs-network/spot-react` |
| `@orbs-network/liquidity-hub-ui` | Legacy | `@orbs-network/spot-react` |

Moving from `liquidity-hub-sdk`: its Permit2 spender, payload, signature and transaction hash result cannot be reused. Install `spot-ui`, fetch a Spot quote, confirm wrapping and approval, prepare the swap, sign inline and submit the exact signed order. The [migration notes](https://github.com/orbs-network/spot-ui/blob/master/packages/spot-ui/README.md#migrating-from-liquidity-hub) cover the details.

## Source repositories

- [orbs-network/spot](https://github.com/orbs-network/spot): protocol contracts, `config.json`, audits and the agent skill.
- [orbs-network/spot-ui](https://github.com/orbs-network/spot-ui): the React and TypeScript SDKs, plus version matched integration skills.
- [orbs-network/orbs-spot](https://github.com/orbs-network/orbs-spot): the reference app behind the [Playground](playground.md).
- [orbs-network/liquidity-hub](https://github.com/orbs-network/liquidity-hub): Swap Aggregator contracts.

## Related

- [Playground](playground.md)
- [Contracts and addresses](contracts.md)
- [Errors and troubleshooting](errors.md)
