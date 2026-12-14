---
description: "The Orbs agent skill, spot-advanced-swap-orders, teaches any AI agent to build, sign, submit, query and cancel dSPOT orders, and four integration skills teach coding agents to add dSPOT to an app."
---

# Agent skill

A skill is a folder of Markdown instructions an agent loads when a task matches. Orbs publishes the agent skill for placing orders and integration skills for writing integration code. Both are instruction only: they run no helper code and hold no keys.

## Install the agent skill

The agent skill is `spot-advanced-swap-orders`, version 2.13.0, MIT licensed. Pick the surface your agent supports; all carry the same `SKILL.md`.

{% code title="Install" %}
```bash
# OpenClaw, from ClawHub
openclaw skills install @eranp-orbs/spot-advanced-swap-orders

# npm (Markdown files only)
npm install @orbs-network/spot-skill
```
{% endcode %}

- **ClawHub:** [clawhub.ai/eranp-orbs/spot-advanced-swap-orders](https://clawhub.ai/eranp-orbs/spot-advanced-swap-orders)
- **GitHub:** [orbs-network/spot/skill](https://github.com/orbs-network/spot/tree/master/skill)
- **Hosted files:** [orbs-network.github.io/spot](https://orbs-network.github.io/spot/), entry point `https://orbs-network.github.io/spot/skill/SKILL.md` for agents that fetch skills by URL.
- **From these docs:** after the Fern launch, `npx skills add https://docs.orbs.network` installs the hosted skills.

## What the agent skill covers

The skill turns a user's request into a signed order payload on a supported EVM chain, covering six order shapes that can be mixed in one order: market, limit, stop loss, take profit, delayed start, and chunked TWAP.

1. **Params.** Map the request to a params JSON object (`chainId`, `swapper`, `input.token`, `input.amount`, `output.token` are required) and normalize it with `references/params.md`.
2. **Typed data.** Fill only the `<...>` placeholders in `assets/repermit.template.json`; the fixed protocol fields and the shared agent adapter stay unchanged.
3. **Approval and signing.** Default approval is an exact `approve(verifyingContract, input.maxAmount)`. The `swapper` signs the typed data with any EIP-712 wallet or library.
4. **Submit.** Post `{ order, signature, status: "pending" }` to `https://agents-sink.orbs.network/orders/new` and keep the returned `orderHash`.
5. **Query and cancel.** Poll `GET https://agents-sink.orbs.network/orders?hash=<orderHash>` every 5 seconds until a terminal status. Cancel onchain by calling `cancel(bytes32[] digests)` with the order's digest, from the same wallet.

The references are `quickstart.md`, `params.md`, `sign.md`, `examples.md` and `lifecycle.md`, plus `token-addressbook.md` for optional token aliases. The chain list in `SKILL.md` is authoritative for the agent; today it matches the Spot config:

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](../chains.md)).

{% hint style="info" %}
After a timeout or `5xx` on submit, the skill tells the agent to reuse the exact typed data and signature for any retry, and never to rebuild the order from fresh prices until it knows whether the first submit created an order.
{% endhint %}

## Integration skills for coding agents

To add dSPOT to an app, use the `spot-ui` integration skills. Each SDK bundles a version matched copy under `dist/integration-skills/` with a `manifest.json` recording `sdkVersion`.

| Skill | Use it for | Bundled with |
| --- | --- | --- |
| [spot-swap-integration](https://github.com/orbs-network/spot-ui/tree/master/skills/spot-swap-integration) | Swap Aggregator in any framework or DEX router | `@orbs-network/spot-ui` |
| [spot-advanced-orders-integration](https://github.com/orbs-network/spot-ui/tree/master/skills/spot-advanced-orders-integration) | Limit, TWAP, stop loss and take profit without React | `@orbs-network/spot-ui` |
| [spot-advanced-orders-react-integration](https://github.com/orbs-network/spot-ui/tree/master/skills/spot-advanced-orders-react-integration) | The same order types in a React app | `@orbs-network/spot-react` |
| [liquidity-hub-to-spot-swap-migration](https://github.com/orbs-network/spot-ui/tree/master/skills/liquidity-hub-to-spot-swap-migration) | Replacing an existing `liquidity-hub-sdk` swap integration | `@orbs-network/spot-ui` |

Point the agent at the bundled file, for example:

{% code title="Prompt" %}
```text
Read node_modules/@orbs-network/spot-react/dist/integration-skills/spot-advanced-orders-react-integration/SKILL.md
and add a limit order tab to the existing swap form.
```
{% endcode %}

The skills have the agent discover your wallet, state, tokens and networks first, asking only about open product choices or partner activation. More prompts: [Prompt library](prompts.md).

## Related

- [MCP servers](mcp.md): the same order flow as hosted tools.
- [Agent places orders](../dspot/guides/ai-agent.md): a full agent walkthrough.
- [Quickstart: limit order](../quickstart/limit-order.md): what the React integration skill builds.
