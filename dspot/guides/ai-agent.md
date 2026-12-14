---
description: "Yes. With the Orbs agent skill or the hosted order MCP server, an agent prepares a dSPOT order, the user's wallet signs it, and the contracts refuse any fill below the signed minimum."
---

# Can an AI agent place limit or TWAP orders safely?

An agent can place Orbs dSPOT orders without ever holding the user's keys or funds. The agent turns a request such as "buy ETH with 1,000 USDC in 10 trades" into an unsigned order, the user's wallet signs it, and the signed order goes to the Orbs relay. Market, limit, TWAP, stop loss, take profit and delayed start orders all work this way, and shapes can be mixed in one order.

## Why it is safe

- **The agent only prepares.** The agent skill is instruction only: the agent builds the typed data locally and submits only the final signed payload. It runs no Orbs helper code.
- **The wallet signs.** The signer must be the order's `swapper`. Nothing moves without that signature.
- **The terms are enforced onchain.** The minimum output (`output.limit`), triggers, slippage, price freshness and deadline are signed into the order, and the contracts check every fill against them using a cosigned price.
- **Approvals stay tight.** The default is an exact `approve(..., input.maxAmount)` to RePermit. A standing maximum approval is opt in only.
- **Cancel is exact.** An onchain `cancel(bytes32[])` invalidates only the digest passed in.

{% hint style="warning" %}
`output.recipient` should stay equal to `swapper`; the skill flags changing it as dangerous. Show the user the tokens, amounts, recipient and deadline before the wallet prompt, or check the payload in the [EIP-712 Order Preview](https://playground.orbs.network/developers/eip712).
{% endhint %}

## Steps

{% stepper %}
{% step %}
### Install the skill or connect the MCP server

Point the agent at the [skill bundle](https://orbs-network.github.io/spot/) (also on [ClawHub](https://clawhub.ai/eranp-orbs/spot-advanced-swap-orders) and [GitHub](https://github.com/orbs-network/spot/tree/master/skill)), or add the hosted MCP server `https://agents-sink.orbs.network/mcp`. The MCP server exposes four tools: `describe`, `prepare`, `submit` and `query`. After the Fern launch, `npx skills add https://docs.orbs.network` will also install the docs skills.

{% code title="Terminal" %}
```bash
npm install @orbs-network/spot-skill
```
{% endcode %}
{% endstep %}
{% step %}
### Let the agent prepare the order

Required fields are `chainId`, `swapper`, `input.token`, `input.amount` and `output.token`. A limit order sets `output.limit > 0`; a TWAP sets `input.amount < input.maxAmount` with `epoch` of 60 seconds or more. With MCP, the agent calls `describe` first, then `prepare`, which returns the `typedData`, `orderHash` and `digest`.
{% endstep %}
{% step %}
### Have the wallet sign

If the allowance to `typedData.domain.verifyingContract` is below `input.maxAmount`, the user approves first (a normal transaction). Then the user signs the typed data with any EIP-712 wallet.

{% code title="sign.js" %}
```js
const signature = await ethereum.request({
  method: "eth_signTypedData_v4",
  params: [swapper, JSON.stringify(typedData)],
});
```
{% endcode %}
{% endstep %}
{% step %}
### Submit the signed order

Post `{ "order": typedData.message, "signature": signature, "status": "pending" }` to `https://agents-sink.orbs.network/orders/new`, or call the MCP `submit` tool. Send the signature exactly as returned. After a timeout, reuse the same signed payload instead of building a new order.
{% endstep %}
{% step %}
### Track and cancel

Poll every 5 seconds until a terminal status (`filled`, `completed`, `partially_completed`, `cancelled`, `expired`, `failed` or `rejected`). To cancel, the swapper calls `cancel(bytes32[])` on the verifying contract with the order digest.

{% code title="Terminal" %}
```bash
curl -fsS "https://agents-sink.orbs.network/orders?hash=$order_hash" \
  | jq -r '.orders[0] | (.metadata.status // .status // "pending")'
```
{% endcode %}
{% endstep %}
{% endstepper %}

## Supported chains

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](../../chains.md)).

The skill's own chain list is the authority for agents; confirm `chainId` is listed before filling the template.

## FAQ

### Can the agent spend funds without the user?

No. Every order needs the swapper's EIP-712 signature, and each fill is limited to the signed amounts, recipient and price floor. The agent never needs the private key.

### Does the agent pay gas?

Placing an order is a signature, so no. The approval, wrapping a native token and an onchain cancel are normal transactions from the user's wallet.

### Can it do TWAP and a price limit in one order?

Yes. A chunked order (`input.amount < input.maxAmount`, `epoch > 0`) can also carry `output.limit` as a minimum output per chunk.

## Related

- [Agent skill](../../ai/skill.md)
- [MCP servers](../../ai/mcp.md)
- [How orders protect users](../../concepts/how-orders-protect-users.md)
