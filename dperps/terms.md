---
description: "What a builder on Orbs dPERPS must keep in place today (partner binding, key handling, beta and risk disclosure, neutral wording) and which terms the Orbs team will publish."
---

# Builder terms and guidelines

These guidelines apply to anyone who runs a venue or backend on Orbs dPERPS, collected from the Perps API and the dPERPS product page. Commercial terms still to be published are listed at the end.

## Product status

dPERPS is beta software under active development: it may contain bugs, have downtime and result in total or partial loss of funds. Full wording: [Risk notice](risk.md). Agree how and where your venue shows this notice with the Orbs team during onboarding.

## Stay on your lane

- **Keep the lane together.** Partner ID, chain ID, partner chain key, verifying contract and deposit contract go together. Signatures, deposits and state are scoped to that lane; never mix them with another partner or a staging deployment.
- **Send the routing header on every request**: `X-Partner-Chain-Key`.
- **Stop on config errors.** Resolve configuration endpoint errors; never substitute a different lane.
- **Use only documented fields.** Do not add undocumented request fields; tolerate extra response fields.
- **Respect your request rate budget.** It is assigned at onboarding; reads and writes are not unlimited.

## Keys and signatures

- **Do not rename the signing domain.** `ProtocolTEE` is the literal domain name the signature format requires; do not change it to your brand.
- **Keep keys in your signing service.** Login sends only the session public key. Never send the session private key.
- **Withdrawals are signed by the account wallet**, never by a session key, and pay only to that wallet.
- **Sign exactly what you submit.** If any signed value changes, create a new signature. Never normalize an order type after signing, and do not automatically re-sign a timed out request: it can create a second order.
- **Agree origins first.** WebSocket connections, and any REST calls made from a browser, need an origin that Orbs has allowlisted.

## Wording and brand

The venue carries your brand. When you credit Orbs, say it is powered by Orbs L3 technology. Describe liquidity and hedging neutrally ("multiple liquidity venues", "deep liquidity sources"), never naming specific venues. Attribution and logo use are agreed with the Orbs team during onboarding.

## Confirm before launch

The Perps API lists these to confirm with Orbs before going live: execution rules per symbol and fees, withdrawal terms and cooldown, request rate (traffic) budget, support contact, funding instructions before the first deposit, and the integration acceptance plan. See [Reliability](api/reliability.md).

## Terms the team will publish

Until published, these are agreed at [orbs.com/contact](https://www.orbs.com/contact/):

- Builder fee share and payout schedule
- Who may launch a venue, and any eligibility or region limits
- Market listing rules for venues
- Venue control over fees and leverage
- Service levels, support hours and incident contact
- Legal terms of use for venues and their traders
