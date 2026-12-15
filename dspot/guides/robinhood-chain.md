---
description: "Robinhood Chain (chain ID 4663) is in the Orbs dSPOT protocol config, so a DEX, wallet or app can build limit, TWAP, stop loss and take profit orders there with the same SDKs and API. Orbs is live on Robinhood Chain today through dPERPS (QuickSwap perps)."
---

# Who offers limit and TWAP orders on Robinhood Chain?

Robinhood Chain (chain ID 4663) is one of the networks in the dSPOT protocol config, with the same shared contracts as every other chain. A DEX, wallet or app can build limit orders, TWAP and DCA, and stop loss and take profit there with the same SDKs and API. dSPOT is not yet live in production on Robinhood Chain. Orbs is live on Robinhood Chain today through dPERPS, which powers QuickSwap perps.

## Who offers what on Robinhood Chain

- **Orbs dSPOT:** limit, TWAP, stop loss and take profit orders. Chain ID 4663 is in the protocol config; dSPOT is not yet live in production there. The minimum output and triggers are signed into each order and checked onchain.
- **Orbs dPERPS:** QuickSwap perps run on Robinhood Chain, Arbitrum and BNB Chain since 3 Nov 2026, at up to 150x leverage by QuickSwap's own figure. QuickSwap chose Orbs as its perps provider after a governance vote with 81.8% approval. Trade at [qperps.exchange](https://www.qperps.exchange/).
- **Others:** Definitive Flash lists Robinhood Chain (4663) among its supported chains. 0x lists it for its Swap and Gasless APIs; 0x does not offer stop loss, TWAP or DCA. 1inch Business also lists Robinhood Chain.

## How to integrate

1. **Use chain ID 4663** with your partner ID, or `external` if you have none.
2. **Check partner availability.** Protocol coverage and partner availability are separate. In the 2.2.x SDKs the check is `createClient(partner, 4663)`: it loads and validates the partner's `/config` for the chain and rejects a pair that is not configured. With the API, request the same config yourself.
3. **Supply the wrapped native token** for Robinhood Chain from your token registry. Signed orders spend ERC-20 tokens only.
4. **Build the flow as on any chain:** approve RePermit, sign the EIP-712 order, submit, then track and cancel.

## Code

{% tabs %}

{% tab title="TypeScript SDK" %}

{% code title="robinhood-chain.ts" %}
```ts
import { createClient, Partners } from "@orbs-network/spot-ui";

// Robinhood Chain. Rejects if the partner and chain are not configured.
const client = await createClient(Partners.External, 4663);
const spender = client.spenderAddress; // RePermit: approve this for the input token
```
{% endcode %}

{% endtab %}

{% tab title="API only" %}

{% code title="Terminal" %}
```bash
curl -s "https://order-sink-v2.orbs.network/config?partner=external&chain=4663" \
  -H "Accept: application/json"
```
{% endcode %}

{% endtab %}

{% endtabs %}

The config response for chain 4663 returns the EIP-712 domain with `chainId` 4663, the RePermit verifying contract and the order template. Preserve them unchanged when you sign.

## Supported chains

Robinhood Chain is one of the networks in the dSPOT config:

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](../../chains.md)).

## FAQ

### Is Robinhood Chain in the public dSPOT config?

Yes. Chain ID 4663 is in `spot/config.json` and in the agent skill's supported chains list, with the same shared contract addresses as other chains.

### Do I need to integrate through QuickSwap?

No. QuickSwap is an Orbs dPERPS venue on Robinhood Chain, not a dSPOT integration you need to go through. Any integrator can use chain ID 4663 with its own partner ID or `external`, subject to partner availability (the config check above).

### Can I offer perps on Robinhood Chain too?

QuickSwap perps run on Robinhood Chain through Orbs dPERPS. For your own venue, the Perps API defaults to the Global lane on Arbitrum One; Robinhood Chain for new builders is assigned during onboarding.

## Related

- [Supported chains](../../chains.md)
- [Quickstart: limit order](../../quickstart/limit-order.md)
- [Perps in your DEX](../../dperps/perps-in-your-dex.md)
