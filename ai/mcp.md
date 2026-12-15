---
description: "Orbs runs a hosted MCP server for dSPOT orders at agents-sink.orbs.network/mcp, with tools to describe, prepare, submit and query orders; a docs MCP server follows the Fern launch."
---

# MCP servers

MCP (Model Context Protocol) lets an AI client call tools on a server. Orbs has two: the order MCP (live) for building and tracking dSPOT orders, and the docs MCP after the Fern launch. Order MCP details come from the server descriptor and an `initialize` and `tools/list` call on 16 Nov 2026.

## The order MCP

| Field | Value |
| --- | --- |
| Endpoint | `https://agents-sink.orbs.network/mcp` |
| Transport | HTTP (JSON-RPC over POST) |
| Server name | `spot_advanced_swap_orders` (also the recommended config key) |
| Tools | `describe`, `prepare`, `submit`, `query` |

The probe needed no API key. Authentication and rate limits are not published.

The server also offers eight prompts (`relay_overview`, `relay_market`, `relay_limit`, `relay_stop_loss`, `relay_stop_market`, `relay_take_profit`, `relay_twap`, `relay_delayed_start`) and one resource, `order-sink://skill/spot/bundle`: the agent skill's `SKILL.md` and references as Markdown.

## Tools and call order

The server's instructions: `describe` first, `prepare` once the user's intent is normalized, sign outside the server, `submit` only with a signature, `query` to inspect or poll.

1. **`describe`** (no input): returns the order schema, an order type guide, examples, chain config and the skill resource URI.
2. **`prepare`** (`compact`: a compact relay order that matches `describe.schema`): returns the relay order, `typedData`, `orderHash` and `digest`.
3. **Sign outside the server.** The user's wallet signs `typedData` as the swapper. The MCP server never sees a private key.
4. **`submit`** (`order`, `signature`): sends the signed order to the Orbs relay. The signature is a 0x prefixed 65 byte hex string or a `{ v, r, s }` object, passed exactly as the wallet returned it.
5. **`query`**: filters relay orders by `chainId` (or `chain`), `swapper`, `recipient`, `inputToken`, `outputToken`, `hash`, `executor` or `exchange`, with `page` and `limit` (default 50, max 1000) and `view: "list"` for a compact response.

Cancel is not an MCP tool: it is an onchain `cancel(bytes32[] digests)` call from the swapper's wallet with the `digest` from `prepare` (see [agent skill](skill.md)).

{% hint style="warning" %}
Only call `submit` after the user has seen and approved the order in their own wallet. Show the minimum output, expiry and any trigger before the signature prompt; the contract refuses fills below the signed minimum, but it cannot undo a signature the user did not mean to give.
{% endhint %}

## Connect a client

Use the server name as the config key. For Claude Code:

{% code title="Claude Code" %}
```bash
claude mcp add --transport http spot_advanced_swap_orders https://agents-sink.orbs.network/mcp
```
{% endcode %}

For Cursor, use `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global); other standard MCP JSON clients use the same shape:

{% code title=".cursor/mcp.json" %}
```json
{
  "mcpServers": {
    "spot_advanced_swap_orders": {
      "url": "https://agents-sink.orbs.network/mcp"
    }
  }
}
```
{% endcode %}

To check the server by hand, list its tools:

{% code title="tools/list" %}
```bash
curl -s -X POST https://agents-sink.orbs.network/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```
{% endcode %}

## The docs MCP

After the Fern launch, these docs serve their own MCP server at `https://docs.orbs.network/_mcp/server`. It lets agents that do not browse search and read the docs, and each page menu will offer "Connect MCP". Until then, use the `.md` pages and `/llms.txt`, see [llms.txt and Markdown](llms-txt.md).

## Related

- [Agent skill](skill.md): the same flow as instructions, without a server.
- [Agent places orders](../dspot/guides/ai-agent.md): an agent placing a limit order end to end.
- [Prompt library](prompts.md): a ready prompt for placing an order through the MCP.
