---
description: "Orbs L3 nodes watch signed Orbs dSPOT orders and fill them onchain when their conditions are met, so the integrator runs no keepers, bots or price watchers."
---

# Who executes orders

A smart contract cannot act on its own: it cannot wake up when a price is reached or when a TWAP interval passes. With Orbs dSPOT, that job is done by Orbs L3 nodes, the Orbs execution layer. Your app collects a signed order and submits it; the fill happens later without anything running on your side.

## What you run and what you do not

Your app provides the order controls, token and price data, wallet connection, order review, history and the cancel button. The protocol and order service handle the signed order from there.

You do not run:

- keepers or bots that watch prices or timers,
- a server that sends fill transactions,
- a wallet that pays gas for fills.

The user also sends no transaction for a fill. Their wallet signs once, and only wrapping, approval and cancel need their own transactions.

## How a fill happens

1. **Submit.** Your app (or an agent) submits the signed order to Order Sink, the offchain service that accepts signed RePermit orders and exposes them through the orders API.
2. **Watch.** The order is evaluated against its signed conditions: `start`, `epoch`, triggers, minimum output and deadline. Order Sink reports progress in `metadata.lastPriceCheck` and `metadata.nextEligibleTime`.
3. **Fill.** When a fill is allowed, Orbs L3 nodes execute it onchain through the contracts named in the signed order and the exchange adapter in `witness.exchange.adapter`. Price checks, slippage limits and expiration constrain each fill.
4. **Report.** History shows each fill in `metadata.chunks` and the order status in `metadata.status`.

Settlement stays onchain: Orbs L3 reduces onchain overhead, and the swap itself settles transparently on the chain the order was signed for.

## Protocol parts involved

| Part | What the docs say it does |
| --- | --- |
| Swapper | The user address that owns the order and signs it (`witness.swapper`). |
| Order Sink | Offchain service that accepts signed orders and serves them through the orders API. |
| RePermit | Onchain contract for token authorization and cancellation. Users approve it to spend the input token. |
| Reactor | Contract encoded as the signed permit `spender` and as `witness.reactor`. It is not the ERC-20 allowance spender. |
| Executor | Contract address fixed in every order as `witness.executor`. Allowlisted filler that runs the swap venue calls and handles surplus. |
| Exchange adapter | Per partner or shared adapter that routes the fill, taken from the partner configuration. |
| Oracle | Price checks. Every supported chain must exist in the tested oracle configuration. |

A supported chain must have all six core contracts and at least one deployed adapter. See [Contracts and addresses](../contracts.md).

## Older names for the same job

Older Orbs pages and FAQs describe executors of the first dTWAP and dLIMIT contracts as Guardians or takers bidding on each order chunk. That describes earlier protocol versions. In these docs, the executors of dSPOT orders are Orbs L3 nodes, and Guardians appear only on the [Network](../network.md) pages about staking.

The number of Orbs L3 nodes that execute dSPOT orders is [CONFIRM: node count and any execution service level].

## Swap Aggregator and dPERPS

- **Swap Aggregator** requests quotes from onchain and offchain liquidity providers, called solvers, and coordinates execution of the selected quote. The user signs the quote once; nobody on your side sends the swap.
- **dPERPS** runs matching, position management and settlement on Orbs L3, inside a Trusted Execution Environment, while deposits and withdrawals happen on the underlying chain. See [dPERPS](../dperps.md).

## Related

- [How orders protect users](how-orders-protect-users.md)
- [Order lifecycle](order-lifecycle.md)
- [Gas: what is free](gas.md)
