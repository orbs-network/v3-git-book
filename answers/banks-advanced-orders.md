---
description: "Yes. With Orbs dSPOT, a bank or neobank offers limit, TWAP, stop loss and take profit orders while assets stay in the client's wallet: orders are signed from the wallet and settle back to it."
---

# Can a bank or neobank offer limit and stop orders without custody?

Orbs dSPOT gives a bank, neobank or other institution the order types its clients expect (limit, time sliced TWAP, stop loss and take profit) without handing custody to Orbs or to any trading venue. The institution keeps its own wallets, policy engine and approval workflow. The old v3 docs described this offer as Orbs Institutional.

## How it works

- **Assets stay put.** Orders are signed from the client's wallet and settle back to it. Funds remain in the wallet until a fill.
- **Existing signers.** Any EIP-712 capable signer works, including in house MPC. The policy engine can approve or reject each order before it is signed.
- **Signed terms.** The minimum output, triggers and deadline are inside the signed order and checked by the contracts at fill time.
- **No counterparty exposure** to Orbs or to a trading venue.

The flow maps onto a custody stack in five steps:

1. Fetch the partner and chain configuration from Order Sink.
2. Approve the RePermit contract for the input token, sent as a normal transaction by the custody system.
3. Sign the EIP-712 order through the existing signer and policy engine.
4. Submit the signed order with `POST https://order-sink-v2.orbs.network/orders/new`, body `{ signature, order, status: "pending" }`.
5. Track it in history. To cancel, the user or custody system sends `cancel([metadata.repermitDigest])` to the RePermit contract from the signing address.

There are two ways in: direct API access for trading desks, treasuries and execution teams, or embedding dSPOT inside a platform your clients already use, co branded or white labeled. Terms for the embedded option are set per partner. Contact the Orbs team through [Get help](../help.md).

{% hint style="info" %}
Placing an order is gasless: it is a signature. The token approval, wrapping a native token and an onchain cancel are normal transactions, so the sending wallet needs gas for those.
{% endhint %}

## Code

The [API only](../dspot/integrate/api.md) path needs no Orbs package, so it fits any backend language. These two reads are the start and end of every order.

{% code title="order-sink.sh" %}
```bash
# Partner and chain config: EIP-712 domain, types and protocol addresses
curl -s "https://order-sink-v2.orbs.network/config?partner=external&chain=1" \
  -H "Accept: application/json"

# All orders for one wallet (the partner ID goes in exchange)
curl -s "https://order-sink-v2.orbs.network/orders?swapper=$ACCOUNT&chainId=1&exchange=external"
```
{% endcode %}

Server side TypeScript can use `@orbs-network/spot-ui` instead, which wraps the same calls in `createClient(partner, chainId)`.

## Supported chains

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](../chains.md)).

## FAQ

### Does Orbs ever hold client funds?

No. The client wallet signs the order and receives the output. Orbs L3 nodes execute fills against the signed terms; they cannot move more than the order allows or send output anywhere other than the signed recipient.

### Can an existing MPC signer sign orders?

Yes. Any signer that produces an EIP-712 signature works, including in house MPC. The signer address must be the order's `swapper`.

### Which order types are available?

Limit orders, TWAP and DCA, stop loss and take profit, plus best price swaps through the Swap Aggregator.

## Related

- [API only](../dspot/integrate/api.md)
- [Orders without a DEX](../dspot/guides/without-a-dex.md)
- [How orders protect users](../concepts/how-orders-protect-users.md)
