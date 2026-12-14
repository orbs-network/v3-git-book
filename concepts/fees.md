---
description: "Orbs dSPOT fees are set by the partner configuration that is signed into each order, the SDK fee fields are display estimates only, and integrators earn a rev share on the orders they bring."
---

# Fees and rev share

Orbs dSPOT fees are part of the protocol configuration for your partner ID and chain. Your app never computes or collects the fee itself: it preserves what the configuration supplies and shows an estimate to the user. Integrators share in the fee revenue from the orders they bring.

## Where the fee comes from

Each partner has an entry in the [Spot configuration](https://github.com/orbs-network/spot/blob/master/config.json) with an exchange adapter and a fee contract address. Those addresses are not fee percentages. The partner configuration (`GET https://order-sink-v2.orbs.network/config?partner={partner}&chain={chainId}`, or the SDK client) returns the order template with these values already set, including the `witness.exchange` fields.

The rules:

- Preserve the fee reference from the trusted partner configuration and signed order template. Do not hardcode or replace it.
- The integration docs do not set one universal rate. The rate for your partner and chain is set during onboarding.
- Swap Aggregator has no documented universal fee percentage either. Use the executable amounts in the quote and compare `quote.minAmountOut` with your DEX route.

## What the SDK fee fields do

| Field | What it is |
| --- | --- |
| `displayFeePercent` | Optional estimate for the TypeScript and React form layers. It does not collect or subtract a fee. |
| `form.fees` | Display estimate exposed as `raw`, `ui`, `usd` and `percentage`. Not the source of the protocol fee. |

A missing display estimate does not mean the order has no fee. Show estimates that match your confirmed partner terms, and never adjust signed amounts with a display value. To set the display value in your app, see [Set your fee](../dspot/guides/set-fee.md).

## Rev share for integrators

Orbs shares fee revenue with integrators: a DEX, wallet or app that brings dSPOT orders earns part of the fee on those orders. Orbs states this policy openly.

- Integrator share, payout method and schedule: set per partner during onboarding.
- Volume terms: talk to the team through the [Orbs contact page](https://www.orbs.com/contact/).

You can start integrating with the partner ID `external`. To agree a rev share, ask the Orbs team for your own partner ID; see [Get a partner ID](../partner-id.md).

## Worked example

No universal rates are published, so this example uses placeholders: *fee rate* and *your share* are the terms agreed for your partner.

A user places a TWAP order: 1,000 USDC into WETH, 10 fills of 100 USDC each.

1. Fee per fill: 100 USDC × *fee rate*.
2. Fee for the whole order: 10 × the fee per fill.
3. Your share as the integrator: total fee × *your share*.

If the order fills only 6 of its 10 chunks before the deadline, ask the Orbs team how your terms treat the unfilled chunks.

## Gas is separate

Wrapping, approval and onchain cancel are wallet transactions with normal network gas, outside any displayed order fee. See [Gas: what is free](gas.md).

## dPERPS fees

dPERPS has its own fee model and builder share. See [dPERPS fees](../dperps/fees.md).

## Related

- [Set your fee](../dspot/guides/set-fee.md)
- [Partner configuration](../dspot/integrate/partner-config.md)
- [Gas: what is free](gas.md)
