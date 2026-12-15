---
description: "With Orbs dSPOT, the user signs one EIP-712 order that sets the most they spend and the least they accept per fill, and the contract refuses any fill below that signed minimum."
---

# How orders protect users

Every Orbs dSPOT order (limit, TWAP and DCA, stop loss and take profit) is one signed message that fixes token, amounts, minimum output, timing and recipient. Funds stay in the wallet until a fill, and nothing can change after signing.

## What the user signs

The order is EIP-712 typed data with the domain name `RePermit` and the primary type `RePermitWitnessTransferFrom`. The top level holds `permitted` (token and amount), `spender`, `nonce`, `deadline` and a `witness` with the order itself. The witness fields that decide what the user gets:

- **`swapper`**: the user's address. It must be the signer.
- **`input.token`, `input.amount`, `input.maxAmount`**: the token sold, the size of one fill, and the total the order may spend. `permitted.amount` equals `input.maxAmount`.
- **`output.token`, `output.limit`**: the token bought and the minimum output per fill, in the output token's base units. `"0"` means market execution.
- **`output.triggerLower`, `output.triggerUpper`**: stop loss and take profit triggers, as output amounts per fill (not USD prices). `"0"` when unused.
- **`start`, `deadline`, `epoch`**: when the order becomes eligible, when it expires, and the delay in seconds between fills (`0` for single fill orders).
- **`slippage`, `freshness`**: slippage in basis points (`500` means 5%, maximum `5000`) and the maximum age in seconds of the price data used for a fill.
- **`output.recipient`**: where the output goes. It defaults to the swapper; changing it is dangerous.

The protocol fields (`reactor`, `executor`, `exchange`, `exclusivity`, the domain and types) come from the partner configuration. Pass them to the wallet unchanged.

{% hint style="success" %}
Paste unsigned typed data into the [EIP-712 Order Preview](https://playground.orbs.network/developers/eip712) to see what it sells, receives and when it can execute. It runs in your browser and never signs or submits.
{% endhint %}

## What the contracts enforce

- **Signed minimum.** A fill below `output.limit` is refused.
- **Signed spend.** At most `input.amount` per fill and `input.maxAmount` in total.
- **Price checks.** Slippage limits and expiration constrain each fill; higher slippage is still bounded by oracle pricing.
- **Timing.** Nothing fills before `start` or after `deadline`. For TWAP, each chunk can fill once inside its epoch window.
- **Custody.** Funds remain in the user's wallet until a fill. The user approves the RePermit contract, by default for the exact order amount.

## Onchain cancel with RePermit

Cancel is an onchain transaction, not an API call: the swapper calls `cancel(bytes32[])` on RePermit (`domain.verifyingContract`) with `metadata.repermitDigest` from Order Sink. It invalidates only that digest, not other orders from the wallet. Past fills are not undone.

## Worked example

These witness fields come from the limit order example in the agent skill references (on Arbitrum, `chainid` 42161), trimmed to the values that matter here:

{% code title="limit-order-witness.json" %}
```json
{
  "start": "1712345601",
  "deadline": "1712345901",
  "epoch": 0,
  "slippage": 500,
  "input": { "amount": "1000000", "maxAmount": "1000000" },
  "output": {
    "limit": "250000000000000",
    "triggerLower": "0",
    "triggerUpper": "0",
    "recipient": "0x2222222222222222222222222222222222222222"
  }
}
```
{% endcode %}

Read it as: spend exactly 1000000 input base units in one fill (`amount` equals `maxAmount`, `epoch` 0), only for at least 250000000000000 output base units to the swapper, within the 300 seconds between `start` and `deadline`. With 6 and 18 decimals, that is 1 token in for at least 0.00025 out. Otherwise the order expires and funds never leave the wallet.

## What this does not promise

- **Triggers do not guarantee a fill.** They make an order eligible; liquidity, the signed minimum and the deadline decide.
- **Partial fills happen.** TWAP fills can execute at different prices; an order can end partly filled or unfilled.
- **Minimum size.** Each fill must meet the integration's `minTradeSizeUsd`, a positive USD value (for example $10).
- **Gas for setup and cancel.** Placing is gasless; wrap, approve and onchain cancel are not. See [Gas: what is free](gas.md).
- **Accepted is not filled.** Order Sink acceptance means "Order submitted", not "Trade complete".

{% hint style="info" %}
dPERPS uses a different model: its engine runs in a Trusted Execution Environment and trading uses session keys that cannot withdraw. See [dPERPS security](../dperps/security.md).
{% endhint %}

## Related

- [Order lifecycle](order-lifecycle.md)
- [Security and audits](security.md)
- [API only](../dspot/integrate/api.md)
