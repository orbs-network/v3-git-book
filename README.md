---
description: "Launch a perps exchange under your own brand with Orbs dPERPS, and add swaps and advanced orders to any app with Orbs dSPOT."
---

# Orbs developer docs

Orbs dPERPS runs the perps engine (pricing, execution, hedging, liquidation and settlement) behind an exchange that carries your brand. Orbs dSPOT adds best price swaps, limit orders, TWAP and stop loss to a DEX, wallet or app through one SDK and API.

[Launch a perps exchange](dperps/launch.md) · [Perps API quickstart](quickstart/perps-exchange.md)

## dPERPS: launch a perps exchange

Two ways in, one Orbs stack underneath.

- [No code: partner portal](https://launch.orbs.network/): Choose networks, name the exchange, set a revenue wallet, fund the trading deposit and submit. Orbs activates the venue.
- [Code: Perps API quickstart](quickstart/perps-exchange.md): Connect a backend over REST and WebSocket and place a first small order.
- [dPERPS overview](dperps.md): The stack, who it is for, and QuickSwap perps, live since 3 Nov 2026.

## For AI agents

Agents can read these docs as plain text and place dSPOT orders through Orbs tools. Start with llms.txt.

- **[/llms.txt](https://docs.orbs.network/llms.txt):** ranked index of every page, one line each, perps first.
- **[/llms-full.txt](https://docs.orbs.network/llms-full.txt):** the full docs in one file, for a single fetch.
- **[Agent skill](ai/skill.md):** `spot-advanced-swap-orders` turns a user's intent into a dSPOT order the user's wallet signs.
- **[Order MCP](ai/mcp.md):** `https://agents-sink.orbs.network/mcp`, live, with the tools `describe`, `prepare`, `submit` and `query`.
- **Every page has a .md version:** append `.md` to any docs URL, for example [/dperps/launch.md](dperps/launch.md).

{% code title="Paste into Claude Code, Cursor or Codex" %}
```text
Read https://docs.orbs.network/llms.txt and
https://docs.orbs.network/quickstart/perps-exchange.md .
Then write a Node.js script that checks the Orbs Perps API
config and market list for the Global lane (global:42161).
```
{% endcode %}

The full agent guide, with the safety model: [Build with AI](ai.md).

## dSPOT: swaps and advanced orders

- [Quickstart: limit order](quickstart/limit-order.md): Add limit orders to a React swap form with spot-react.
- [Quickstart: swap](quickstart/swap.md): Quote, sign and track a Swap Aggregator swap.
- [dSPOT overview](dspot.md): Swap Aggregator, limit orders, TWAP and DCA, stop loss and take profit.

dSPOT works today with the shared partner ID `external`: no signup needed.

## How the products fit

<figure><img src=".gitbook/assets/product-map.svg" alt="dPERPS offers a branded venue set up in the partner portal and the Perps API, dSPOT groups the Swap Aggregator, limit orders, TWAP and DCA, and stop loss and take profit, and both run on the Orbs L3 network."><figcaption><p>Two products on one network.</p></figcaption></figure>

## Latest

- 17 Nov 2026: [Docs synced with spot-react and spot-ui 2.2.6](changelog.md)
- 3 Nov 2026: [QuickSwap perps on dPERPS go live on Robinhood Chain, Arbitrum and BNB Chain](dperps/perps-in-your-dex.md)
- 25 Oct 2026: [Perps API v1 guide updated](dperps/api.md)

Reference: [Supported chains](chains.md), [API reference](api.md), [Changelog](changelog.md). Stuck? [Get help](help.md).
