---
description: "With Orbs dSPOT, your fee terms live in your partner configuration, not in your frontend: the config carries the fee reference into every signed order, and displayFeePercent only shows the estimate to your users."
---

# Set your fee and earn rev share

Integrators earn a share of the fees on the dSPOT orders their users place. The fee is not a number you type into your app: it is set in the partner configuration that Orbs keeps for your partner ID and chain, and it reaches the signed order through the config.

Your app does two things: it uses the right partner ID, and it shows users an honest fee estimate. This guide covers both and marks what still needs confirmation from Orbs.

## What you need

- A dSPOT integration on any path: [React SDK](../integrate/react-sdk.md), [TypeScript SDK](../integrate/typescript-sdk.md) or [API only](../integrate/api.md).
- Your partner ID, or `"external"` while you start.
- Agreed fee terms for each chain you support.

## Set it up

{% stepper %}
{% step %}
### Start with a partner ID

Use your DEX's partner ID if it has one; otherwise use `"external"` (API) or `Partners.External` (SDKs). You can build and test the whole flow with `"external"`; no request is needed. See [Get your partner ID](../../partner-id.md).
{% endstep %}
{% step %}
### Agree your fee terms with Orbs

The integration docs set no universal fee rate: terms are confirmed per partner and chain. Integrator rev share is set per partner during onboarding. To get a partner ID with custom fees, contact the Orbs team through [Get help](../../help.md).
{% endstep %}
{% step %}
### Load your partner config

Your fee settings arrive with the config for your partner and chain. The SDKs load it in `createClient(partner, chainId)` or `AdvancedOrdersProvider`; with the API, fetch it yourself.

{% code title="config-request" %}
```bash
curl "https://order-sink-v2.orbs.network/config?partner=external&chain=137" \
  -H "Accept: application/json"
```
{% endcode %}

Replace `external` with your partner ID. The response `partner` field shows the partner name the service resolved.
{% endstep %}
{% step %}
### Keep the fee reference intact

Preserve the fee reference supplied by the config and the signed order template; do not hardcode or replace it. With the API, copy `order.witness.exchange` (`adapter`, `ref`, `share`, `data`) from the config into the order unchanged. `share` is a server configured uint32 fee or referral share. The SDKs do this for you.
{% endstep %}
{% step %}
### Show the estimate to users

Pass `displayFeePercent` to `AdvancedOrdersProvider` or `calculateOrder()`. It is a display estimate only: it does not collect or subtract a fee. The SDK returns it as `form.fees` (`raw`, `ui`, `usd`, `percentage`).

{% code title="order-review.tsx" %}
```tsx
{form.fees.percentage > 0 && (
  <>
    <dt>Estimated fee ({form.fees.percentage}%)</dt>
    <dd>{form.fees.ui} {output}</dd>
  </>
)}
```
{% endcode %}

Set `displayFeePercent` to match your agreed partner terms.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
`displayFeePercent` changes only what users see, never what they pay. A wrong value misleads users; a missing value does not mean the order has no fee.
{% endhint %}

## What counts as a fee

| Detail | How to handle it |
| --- | --- |
| Fee reference | Comes from the trusted partner config and signed order template. Do not hardcode or replace it. |
| `displayFeePercent` | Optional estimate for the TypeScript and React form layers. It does not collect or subtract a fee. |
| `form.fees` | Display estimate as `raw`, `ui`, `usd` and `percentage`. Not the source of the protocol fee configuration. |
| Wallet gas | Wrapping, approval and onchain cancel cost network gas, separate from any order fee. |

The [Spot config](https://github.com/orbs-network/spot/blob/master/config.json) lists fee contract addresses per chain. They are addresses, not fee percentages.

## How rev share reaches you

Each order carries the fee reference from your partner config. How and when your share is paid, and where you can see it, is agreed during onboarding. Volume based terms are agreed with the Orbs team.

## Check that it works

Fetch the config for `external` and for your partner ID on the same chain, and check that the `partner` field shows your partner. Place a small order through your app and confirm that the review screen shows the same fee percentage as your agreed terms.

## Next

- [Partner config and fees](../integrate/partner-config.md): every field to preserve.
- [Fees and rev share](../../concepts/fees.md): worked examples.
- [Get your partner ID](../../partner-id.md)
