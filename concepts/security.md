---
description: "Orbs dSPOT is non custodial, so funds stay in the user's wallet until a fill, every fill is bound by the signed order, and the Spot contracts were audited twice by AstraSec."
---

# Security and audits

Orbs dSPOT never takes custody of user funds. The user signs an order with fixed bounds, the tokens stay in their wallet until a fill, and the contracts reject anything outside what was signed. This page lists the audits, the trust model and the checks your integration should keep.

## Audits

The Spot contracts that run limit orders, TWAP and DCA, and stop loss and take profit were audited by AstraSec. Both reports are in the Spot repository:

- [Initial audit (Audit-AstraSec.pdf)](https://github.com/orbs-network/spot/blob/master/Audit-AstraSec.pdf)
- [Updated audit (Audit2-AstraSec.pdf)](https://github.com/orbs-network/spot/blob/master/Audit2-AstraSec.pdf)

Each report states its own scope; compare it with the contract version you integrate. The Spot source is MIT licensed and public at [github.com/orbs-network/spot](https://github.com/orbs-network/spot).

## Trust model

What the user controls with one signature:

- **Spend cap.** The order can spend at most `input.maxAmount`, and at most `input.amount` per fill.
- **Minimum output.** The contract refuses a fill below the signed `output.limit`.
- **Time window.** Nothing fills before `start` or after `deadline`.
- **Recipient.** Output goes to `output.recipient`, which defaults to the swapper.
- **Price checks.** Each fill is checked against oracle pricing within the signed `slippage` (maximum `5000` basis points) and `freshness`.
- **Cancel.** The user can cancel onchain at any time through RePermit with `cancel(bytes32[])`.

What the user relies on Orbs for is liveness: Order Sink must accept the order and Orbs L3 nodes must execute fills. Executors decide when to fill inside the signed bounds; they cannot change the amounts, minimum output, recipient or deadline, because any change breaks the signature.

## Same addresses on every chain

The six core contracts (WM, RePermit, Cosigner, Reactor, Executor, Refinery) are listed once under the shared `"*"` key of `config.json` and have the same address on every supported chain, with a fixed deployment salt for each. Per chain differences are limited to adapters and DEX entries. That makes a wrong address easy to spot: if the `verifyingContract` in a payload is not the RePermit address on [Contracts and addresses](../contracts.md), do not sign.

## Integrator checklist

- Keep private keys out of frontend configuration. The host wallet signs.
- Take protocol addresses and the fee reference from the partner configuration; never hardcode or guess them.
- Preview unsigned payloads in the [EIP-712 Order Preview](https://playground.orbs.network/developers/eip712) during development.
- Default to an exact approval for the order amount. A standing `maxUint256` approval is an explicit, opt in choice.
- Keep `output.recipient` equal to the swapper unless you have a strong reason.
- Submit the signature exactly as the wallet returned it, and keep signatures and full signed payloads out of analytics logs.

{% hint style="warning" %}
Signing a typed data payload you did not build can authorize spending. Check the domain, the spender and the amounts in the wallet prompt before your users see it.
{% endhint %}

## Report a vulnerability

No public bug bounty program is listed. For a security issue, email [hello@orbs.com](mailto:hello@orbs.com) and do not post details publicly. For ordinary bugs and feature requests, open an issue on [github.com/orbs-network/spot/issues](https://github.com/orbs-network/spot/issues).

## dPERPS security

dPERPS uses a different model: the engine runs in a Trusted Execution Environment, session keys can trade but cannot withdraw, and withdrawals need the account wallet's signature. See [dPERPS security model](../dperps/security.md).

## Related

- [How orders protect users](how-orders-protect-users.md)
- [Contracts and addresses](../contracts.md)
- [Who executes orders](who-executes-orders.md)
