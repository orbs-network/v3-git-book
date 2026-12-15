---
description: "AI coding agents and trading agents can use Orbs dSPOT through an agent skill, a hosted order MCP server and Markdown docs, while the user's wallet always gives the final signature."
---

# Build with AI

Agents meet Orbs in two ways. Coding agents (Claude Code, Cursor, Codex) add dSPOT order types to your app from these docs and the integration skills. Trading agents place market, limit, TWAP, stop loss, take profit and delayed start orders for a user through the agent skill or the order MCP server. This section replaces the old v3 Orbs Agentic page.

## Ways agents use Orbs

- **Agent skill.** `spot-advanced-swap-orders` turns a user's intent into a signed Spot order, from parameters to submission, query and cancel. Instruction only; ships on ClawHub, npm (`@orbs-network/spot-skill`), GitHub and as hosted files. The `spot-ui` repo adds integration skills for coding agents.
- **Order MCP server.** `https://agents-sink.orbs.network/mcp` is live today with four tools: `describe`, `prepare`, `submit` and `query`.
- **Docs MCP server.** After the Fern launch, `https://docs.orbs.network/_mcp/server` lets an agent search and read these docs.
- **llms.txt and Markdown.** A ranked `/llms.txt` and a `.md` version of every page, so agents read clean text instead of HTML. The index opens with the short rules for agents: read it first, perps first, and the safety model below.
- **Prompt library.** Copyable prompts for common integration jobs.

## How agents stay safe

Agents never hold the user's keys. The skill and the MCP server split the work the same way:

1. **The agent prepares.** It normalizes the request and builds the EIP-712 typed data for one order, with a minimum output, an expiry and any triggers.
2. **The wallet signs.** The user's wallet signs that exact payload; the signer must equal the order's `swapper`. The agent submits the signature unchanged.
3. **The contract checks.** Orbs L3 nodes execute the order, and the contract refuses any fill below the signed minimum or outside the order's limits and expiry.

Signing and placing an order costs no gas. Token approval and onchain cancel are normal transactions. The skill suggests an exact approval for the order amount by default; a standing unlimited approval is opt in.

{% hint style="success" %}
Before a user signs, an agent can paste the unsigned typed data into the [EIP-712 order preview](https://playground.orbs.network/developers/eip712) to show what the order sells, what it receives and when it can execute.
{% endhint %}

## What agents can do today

The skill and the order MCP cover the Spot protocol order shapes on these networks:

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](chains.md)).

The skill's own chain list in `SKILL.md` is the authority for agents. Query by order hash or swapper; cancel onchain by digest from the same wallet.

dPERPS has no agent tools yet; use the [Perps API](dperps/api.md) directly.

## Pick a tool

- [Agent skill](ai/skill.md): Install lines for ClawHub, npm, GitHub and the hosted skill, plus the integration skills.
- [MCP servers](ai/mcp.md): The live order MCP, its tools and config for Claude Code and Cursor.
- [llms.txt and Markdown](ai/llms-txt.md): How agents read these docs: llms.txt, .md pages and the agent directive.
- [Prompt library](ai/prompts.md): Copyable prompts for limit orders, TWAP, stop loss, swaps and agents.
- [Agent places orders](dspot/guides/ai-agent.md): A full walkthrough of an agent placing a limit order for a user.
