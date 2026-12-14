---
description: "Copyable prompts for Claude Code, Cursor or Codex that add Orbs dSPOT limit orders, TWAP, stop loss, take profit and swaps to an app, or let an agent place an order safely."
---

# Prompt library

Each prompt names the package, the Markdown docs page and the bundled integration skill, so the agent follows instructions for the installed version. Paste one into your coding agent and fill in the brackets.

Order type prompts assume an existing swap form with tokens, quotes and a connected wallet. Agents should ask before anything that signs or spends funds.

## Add order types to an app

### Limit orders in a React DEX

{% code title="Prompt: limit orders in React" %}
```text
Add a Limit tab to the existing swap form using @orbs-network/spot-react.
Read https://docs.orbs.network/quickstart/limit-order.md and
node_modules/@orbs-network/spot-react/dist/integration-skills/spot-advanced-orders-react-integration/SKILL.md first.
Use AdvancedOrdersProvider with orderType={OrderType.LIMIT}, partner={Partners.External}
(or our DEX's Partners member: [member]) and a positive minTradeSizeUsd (for example 10).
Reuse the current form state, wallet, quote and balances. Show the minimum received before signing.
Add an open orders list with cancel. Do not run live wallet transactions.
```
{% endcode %}

### Stop loss and take profit in a wallet

{% code title="Prompt: SL and TP in a wallet" %}
```text
Add stop loss and take profit orders to this wallet app using
@orbs-network/spot-react (React) or @orbs-network/spot-ui (other frameworks).
Read https://docs.orbs.network/dspot/guides/sltp-wallet.md and the bundled integration skill.
Use OrderType.STOP_LOSS and OrderType.TAKE_PROFIT with a trigger price and an optional limit.
Explain in the UI that a trigger makes the order eligible and does not guarantee a fill at the trigger price.
Users sign with their existing wallet; approval and cancel are normal transactions that need gas.
```
{% endcode %}

### TWAP or recurring buys

{% code title="Prompt: TWAP" %}
```text
Add a TWAP order type to the swap form using @orbs-network/spot-react with orderType={OrderType.TWAP}.
Read https://docs.orbs.network/dspot/guides/twap-recurring.md first.
Render the trades, fill delay and limit price panels from useTrades, useFillDelay and useLimitPrice.
minTradeSizeUsd applies to each trade, not the total. Show useInputErrors() messages,
and keep the user's trade count when the amount changes.
```
{% endcode %}

### Swap Aggregator with your route as fallback

{% code title="Prompt: swap with fallback" %}
```text
Add Orbs Swap Aggregator as one more route in our existing router using @orbs-network/spot-ui.
Read https://docs.orbs.network/quickstart/swap.md and
node_modules/@orbs-network/spot-ui/dist/integration-skills/spot-swap-integration/SKILL.md.
Quote with client.getQuote, compare quote.minimumAmountOut with our route's protected minimum,
and keep our route when the Orbs quote is missing or lower. Use prepareSwap, sign inline, submitSwap,
then poll getOrder until OrderStatus.Completed. Never start the fallback while a submission is uncertain.
```
{% endcode %}

## Agents and migrations

### An agent places a limit order through the MCP

{% code title="Prompt: limit order via MCP" %}
```text
Using the MCP server spot_advanced_swap_orders (https://agents-sink.orbs.network/mcp),
prepare a limit order on [chain]: sell [amount] [input token] for at least [minimum] [output token],
expiring in [duration]. Call describe first, then prepare. Show me the typedData summary
(input, minimum output, deadline) and wait. I will sign it in my wallet and paste the signature.
Then call submit with the signature unchanged and poll query by orderHash until a terminal status.
```
{% endcode %}

### Migrate from liquidity-hub-sdk

{% code title="Prompt: migrate to spot-ui" %}
```text
This app uses the deprecated @orbs-network/liquidity-hub-sdk. Migrate it to @orbs-network/spot-ui.
Read https://docs.orbs.network/dspot/swap-aggregator/typescript-sdk.md and the bundled spot-swap-integration skill.
The Permit2 spender, payload, signature and transaction hash result cannot be reused:
approve client.spenderAddress, prepare with prepareSwap, sign inline, submit with submitSwap
and track with getOrder. Keep our route comparison, balance checks and UI.
```
{% endcode %}

### Check an order before signing

{% code title="Prompt: check before signing" %}
```text
Before I sign, check this unsigned EIP-712 order from Orbs dSPOT: [paste typed data].
Confirm the signer equals witness.swapper, the chain ID matches the domain and my wallet,
the input token and amount, the minimum output in witness.output.limit, the deadline and any triggers.
Compare them with what I asked for: [intent]. Point out anything that differs.
I can also paste it into https://playground.orbs.network/developers/eip712.
```
{% endcode %}

## Tips for better results

- **Name the version.** Have the agent read the skill bundled in `node_modules` (it matches the installed package) before any repo copy.
- **Keep signing manual.** Stop agents before wallet prompts during development; test with a funded development wallet and small amounts.
- **Give it the Markdown.** `.md` links give the full page text, see [llms.txt and Markdown](llms-txt.md).

Tool details: [Agent skill](skill.md) and [MCP servers](mcp.md).
