---
description: "Orbs dSPOT does: the user signs the minimum output and any triggers into the order, and the contracts refuse a fill that pays less than the signed minimum."
---

# Which advanced order APIs enforce the price onchain?

"Enforced onchain" means a contract, not a company server, checks the price terms when the trade executes. In Orbs dSPOT the price terms are part of the order the user signs, so no one can fill it on worse terms, including Orbs. This page explains what the user signs and what the contract checks, then summarizes what other APIs say about their own model.

## How it works

### What the user signs

A dSPOT order is an EIP-712 message (`RePermitWitnessTransferFrom`). Besides the tokens and amounts, the signed witness holds:

- `output.limit`: the worst acceptable output for each fill.
- `output.triggerLower` and `output.triggerUpper`: the stop loss and take profit triggers.
- `slippage` and `freshness`: the price tolerance and the maximum age of the price data.
- `input.amount`, `input.maxAmount`, `epoch`, `start` and `deadline`: the size of each fill, the total and the schedule.
- `output.recipient`: where the output goes, normally the user (`swapper`).

### What the contract checks

At fill time the contracts check the fill against these signed values, using a price cosigned by the Cosigner contract. A fill that pays less than `output.limit`, comes before `start`, comes after `deadline` or uses stale price data is refused. Each fill can spend only `input.amount`, and the total can never exceed `input.maxAmount`.

Cancel is also onchain: the user calls `cancel(bytes32[])` on RePermit with the order's digest, and after that no executor can fill it.

### What it does not promise

Enforcement sets a floor; it does not guarantee a fill. An order can stay unfilled or partly filled if the market never meets the signed terms. Order Sink, the service that stores signed orders and serves history, runs offchain.

## How other APIs describe their model

These are summaries of each vendor's own docs. Check their current docs before you rely on them.

| API | What its docs say |
| --- | --- |
| CoW Protocol | Users sign intents offchain; the settlement contract enforces the signed limit price onchain. Conditional orders depend on watch towers posting them when they become valid. |
| Definitive Flash | Limit price, TWAP schedule and trigger price "are held offchain by Flash's execution engine and are not embedded in the signature"; the signature "does not encode a minimum output". |
| 0x | Its "Limit Orders" are maker signed RFQ style messages, "not the same as traditional financial limit orders". |

## Code

The signed witness, from the agent skill's `repermit.template.json`. Placeholders in angle brackets are filled per order; the fixed protocol addresses are shared across chains.

{% code title="repermit.template.json (excerpt)" %}
```json
"witness": {
  "reactor": "0x000000b33fE4fB9d999Dd684F79b110731c3d000",
  "executor": "0x000642A0966d9bd49870D9519f76b5cf823f3000",
  "swapper": "<SWAPPER>",
  "start": "<START>",
  "deadline": "<DEADLINE>",
  "epoch": "<EPOCH_SECONDS>",
  "slippage": 500,
  "freshness": 50,
  "output": {
    "token": "<OUTPUT_TOKEN>",
    "limit": "<OUTPUT_LIMIT>",
    "triggerLower": "<OUTPUT_TRIGGER_LOWER>",
    "triggerUpper": "<OUTPUT_TRIGGER_UPPER>",
    "recipient": "<OUTPUT_RECIPIENT>"
  }
}
```
{% endcode %}

## Supported chains

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](../chains.md)).

The contracts share the same addresses on every chain in the config. See [Contracts and addresses](../contracts.md).

## FAQ

### Does onchain enforcement guarantee my order fills?

No. It guarantees the floor: no fill below the signed minimum, outside the schedule or after the deadline. Whether the order fills depends on the market and liquidity.

### Who checks the price at fill time?

The dSPOT contracts check every fill against the signed values and a price cosigned by the Cosigner contract. Orbs L3 nodes submit the fills, but they cannot change the signed terms.

### How can I see exactly what a user will sign?

Paste the unsigned typed data into the [EIP-712 Order Preview](https://playground.orbs.network/developers/eip712). It shows what the order sells, what it receives and when it can execute, without signing anything.

## Related

- [How orders protect users](../concepts/how-orders-protect-users.md)
- [Security and audits](../concepts/security.md)
- [Contracts and addresses](../contracts.md)
