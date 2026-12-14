---
description: "These docs serve a ranked /llms.txt and a Markdown version of every page, so AI models and coding agents read Orbs docs as clean text."
---

# llms.txt and Markdown

Agents read Markdown faster and more accurately than HTML. The Orbs docs offer `/llms.txt`, a ranked index of every page, and a `.md` version of each page, both built from the same page `description` as search previews.

## /llms.txt

`https://docs.orbs.network/llms.txt` lists every page with a one line answer, ranked, not alphabetical:

1. **Start here:** welcome, quickstarts, partner ID, Build with AI.
2. **Products:** dSPOT and its order types, then dPERPS.
3. **Questions developers ask:** one page per question, such as adding limit orders to a DEX or stop loss without keepers.
4. **API reference:** Swap Aggregator, Order Sink and Perps endpoints.
5. **Orbs Network:** staking, Lambda, VM and governance, last.

The file opens with a summary of Orbs and the shared partner ID `external`, enough to start an integration. GitBook generates one index for the whole site, so there are no per-section `llms.txt` files: point agents at `/llms.txt` and let the ranking do the narrowing.

All page text in one file: [https://docs.orbs.network/llms-full.txt](https://docs.orbs.network/llms-full.txt).

{% code title="Read the index" %}
```bash
curl -s https://docs.orbs.network/llms.txt | head -40
```
{% endcode %}

## A Markdown version of every page

Append `.md` to any page URL for the same text, code and tables without navigation or styling. Each page menu also offers "View as Markdown" and "Copy page".

{% code title="Fetch a page as Markdown" %}
```bash
curl -s https://docs.orbs.network/quickstart/limit-order.md
```
{% endcode %}

Code blocks keep language and file titles, and all tab content appears, so React and TypeScript versions of a step sit together.

## The agent directive

Each `.md` page starts with a note for agents, hidden on the site, pointing to:

- `/llms.txt` for the full page index;
- the docs MCP server at `https://docs.orbs.network/_mcp/server` (after the Fern launch);
- the [agent skill](skill.md) for placing orders;
- the order MCP server at `https://agents-sink.orbs.network/mcp`.

Content written only for agents (for example longer field lists) sits inside `<llms-only>` blocks: it appears in the `.md` version and stays hidden on the HTML page.

{% hint style="success" %}
Give your coding agent a `.md` page URL with the task, so Claude Code, Cursor or Codex works from the exact text.
{% endhint %}

## Context7 and other indexes

Context7 is a library docs index that many coding agents query. The Orbs listing there is [CONFIRM: Context7 listing for Orbs, claimed and current]. Until it is confirmed, point agents directly at `/llms.txt`, the `.md` pages or the [MCP servers](mcp.md).

Older `docs.orbs.network/v3/` URLs redirect here. There is no separate v3 index to read: this site's `/llms.txt` covers the archived Orbs Network content too, under [Orbs Network](../network.md).

## Related

- [Build with AI](../ai.md): all the ways agents use Orbs.
- [MCP servers](mcp.md): the order MCP and the docs MCP.
- [Prompt library](prompts.md): prompts that name the right page and package.
