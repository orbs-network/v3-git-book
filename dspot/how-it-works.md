---
description: "In Orbs dSPOT, your app builds the order, the user's wallet signs it once, Orbs L3 nodes fill it when its conditions are met, and the contracts check every fill against what the user signed."
---

# How it works

Every Orbs dSPOT order is a signed EIP-712 message. The user signs once in their own wallet, the order waits offchain until its schedule or price condition is met, and funds stay in the wallet until a fill. React SDK, TypeScript SDK and API only share this model; the SDKs just do more of the work.

## The lifecycle in five steps

1. **Resolve configuration.** Load the trusted configuration for your partner and the connected chain. API only: `GET https://order-sink-v2.orbs.network/config?partner={partner}&chain={chainId}`. TypeScript SDK: `createClient(partner, chainId)`. It supplies the EIP-712 domain and types, protocol addresses, exchange adapter and fee reference.
2. **Prepare funds.** Orders spend ERC-20 only: wrap native input first, then approve RePermit if the allowance is too low.
3. **Sign and submit.** The wallet signs one order; submit it unchanged to the Order Sink. Acceptance means "Order submitted", not "filled".
4. **Track.** Read history for the user and chain (over HTTP, partner ID goes in `exchange`, not `partner`) and show actual fills.
5. **Cancel.** Send the onchain cancel, wait for the receipt, refresh history. Past fills are not undone.

See [Order lifecycle](../concepts/order-lifecycle.md) for the order states and [Errors](../errors.md) for recovery.

<figure><img src="../.gitbook/assets/dspot-order-flow.svg" alt="Your app builds an order, the user wallet signs it once and it is sent over HTTP to Order Sink, where it waits until Orbs L3 nodes see its schedule or price condition met and fill it through the RePermit and Reactor contracts, which refuse any fill below the signed minimum output."><figcaption><p>Sign once, wait offchain, fill onchain only within the signed limits.</p></figcaption></figure>

## Who does what

| Role | What it does | Costs gas? |
| --- | --- | --- |
| **Your app** | Strategy controls, token and price data, wallet connection, order review, history and cancel UI. Validates amounts, schedule, limit, trigger and deadline. | No |
| **User's wallet** | Wraps native input and approves RePermit when needed. Signs the EIP-712 order. Sends the cancel transaction. | Wrap, approve and cancel: yes. Signing: no |
| **Order Sink** | Offchain service that accepts signed orders and serves them through the orders API, including fills and cancel metadata. | No |
| **Orbs L3 nodes** | Watch open orders and fill each one when its schedule or price condition is met. The integrator runs no keeper or bot. | Not paid by the user's wallet [CONFIRM: how fill gas is paid and recovered] |
| **Contracts** | Check every fill against the signed order and settle it onchain. | Part of the fill |

Your app always owns wallet access and transaction confirmation. The SDKs own form validation, partner configuration, order building, submission, history and cancel requests.

## What the user signs

The signer is the swapper (`order.witness.swapper`). The same fields express every order type: chunk size and total (`input.amount`, `input.maxAmount`), minimum output per chunk (`output.limit`, `0` for market), triggers (`output.triggerLower`, `output.triggerUpper`), timing (`start`, `epoch` of at least 60 seconds when set, `deadline`) and protection (`slippage` default `500` bps, max `5000`; `freshness` default `50`, lower than `epoch`). Field by field: [How orders protect users](../concepts/how-orders-protect-users.md#what-the-user-signs).

## What the contracts check

All contract addresses come from the partner configuration; never hard code them. The shared addresses are listed on [Contracts](../contracts.md).

- **RePermit** holds the token approval and verifies the user's signature. It is also where cancels happen: `cancel(bytes32[])` with the order digest, called by the swapper. A cancel invalidates only that digest.
- **Reactor** is the `spender` encoded in the signed permit. It is part of the signed order and is not the ERC-20 allowance spender.
- **Each fill** must respect the signed minimum, slippage and expiration, once per epoch window; otherwise the contract refuses it and the order waits or expires. Full list: [What the contracts enforce](../concepts/how-orders-protect-users.md#what-the-contracts-enforce). The Spot contracts were audited by AstraSec ([initial audit](https://github.com/orbs-network/spot/blob/master/Audit-AstraSec.pdf), [updated audit](https://github.com/orbs-network/spot/blob/master/Audit2-AstraSec.pdf)).

{% hint style="info" %}
Swaps through the Swap Aggregator use the same idea with a shorter life: with the current TypeScript SDK, each swap signs one limit trade with a three minute lifetime and the quote's protected minimum as its limit. See [Swap Aggregator](swap-aggregator.md).
{% endhint %}

## Related

- [Who executes orders](../concepts/who-executes-orders.md)
- [Gas: what is free](../concepts/gas.md)
- [Partner configuration](integrate/partner-config.md)
