---
description: "With Orbs dPERPS, a DEX, app, KOL or trading group launches a perps exchange under its own brand, with no code in the partner portal or through the Perps API, while Orbs runs the engine."
---

# Launch a perps exchange

A dPERPS venue is a perps exchange with your name on it and the Orbs stack underneath. Set it up with no code in the Orbs partner portal, or connect a backend through the Perps API. Orbs activates each venue.

## Two ways to launch

- **No code**: the [partner portal](https://launch.orbs.network/) (dPERPS Creator Studio) walks through setup in five steps, then Orbs activates the venue.
- **Code**: the [Perps API](api.md) for a backend that trades over REST and WebSocket. Start with the [Perps API quickstart](../quickstart/perps-exchange.md).

## What you need

- **A wallet** to connect to the partner portal.
- **A venue plan**: who will trade (your DEX users, your community, your app's users) and on which networks.
- **For the API route only**: a backend signing service, and a funding wallet that holds the collateral token and native gas on the assigned chain.

## What a venue gets

- **A branded trading interface** with TradingView charts, market and limit orders, stop loss, take profit and brackets.
- **The full engine** on Orbs L3, run by Orbs. See [What is in the stack](../dperps.md#what-is-in-the-stack).
- **Liquidity from day one**: hedging across multiple deep liquidity venues, so no order book to bootstrap.
- **Markets**: crypto perpetuals and tokenised equity markets. See [Markets](markets.md).
- **Wallet controlled funds**: traders deposit onchain and only their own wallet signature can withdraw. See [Security model](security.md).

## What the venue decides

| Decision | What is known today |
|---|---|
| Brand | The app name set in the partner portal brands the interface. |
| Networks | Chosen in the partner portal; a venue can pick more than one. <!-- [CONFIRM] networks offered in the portal --> |
| Earnings | A revenue wallet and an optional extra trading fee on top of the protocol fee, set in the portal and confirmed at activation. |
| Markets | A symbol is tradable only when your lane has filters for it. The list is agreed with the Orbs team. |
| Leverage | Each symbol has a `maxLeverage` in `/api/v1/risk-config`. Venue limits are agreed with the Orbs team. |

## Launch with the partner portal

{% stepper %}
{% step %}
### Choose your network

Open the [partner portal](https://launch.orbs.network/), connect a wallet and choose the networks for the exchange.
{% endstep %}
{% step %}
### Name the app

The app name brands the trading interface your traders see.
{% endstep %}
{% step %}
### Plan your earnings

Set the revenue wallet, where earnings are paid, and optionally an extra trading fee added on top of the protocol fee. Both are confirmed at activation.
{% endstep %}
{% step %}
### Deposit funds

Fund the trading deposit. The deposit is available for leveraged trading.
{% endstep %}
{% step %}
### Review and submit

Review the setup, accept the dPERPS Terms of Use and submit. The Orbs team then activates the venue. <!-- [CONFIRM] activation time and what the team checks -->
{% endstep %}
{% endstepper %}

## Launch with the Perps API

{% stepper %}
{% step %}
### Receive your partner lane

Orbs assigns a partner ID and chain, forming your partner chain key (`PARTNER_ID:CHAIN_ID`). Signatures, deposits and state are scoped to that lane. The Global lane:

{% code title=".env" %}
```bash
export API_BASE_URL='https://perps-api.orbs.network'
export WS_URL='wss://perps-api.orbs.network/ws'
export PARTNER_ID='global'
export CHAIN_ID='42161'
export PARTNER_CHAIN_KEY='global:42161'
export VERIFYING_CONTRACT='0xd2c8793397036f6D2F60A93D3eB28295a3F1B102'
export DEPOSIT_CONTRACT='0xd2c8793397036f6D2F60A93D3eB28295a3F1B102'
export COLLATERAL_TOKEN='0xaf88d065e77c8cC2239327C5EDb3A432268e5831'
```
{% endcode %}
{% endstep %}
{% step %}
### Verify the lane

Read the config, market list and risk config for your lane. On any error, stop and resolve it; do not switch lanes.

{% code title="verify-lane.sh" %}
```bash
curl --fail-with-body "$API_BASE_URL/api/v1/config" \
  -H "X-Partner-Chain-Key: $PARTNER_CHAIN_KEY"
curl --fail-with-body "$API_BASE_URL/api/v1/markets" \
  -H "X-Partner-Chain-Key: $PARTNER_CHAIN_KEY"
curl --fail-with-body "$API_BASE_URL/api/v1/risk-config" \
  -H "X-Partner-Chain-Key: $PARTNER_CHAIN_KEY"
```
{% endcode %}
{% endstep %}
{% step %}
### Run a small funded test

Deposit a test sized amount, place a small order, add a stop loss and take profit, close the position, then withdraw. The [acceptance checklist](api/reliability.md) lists what each flow must prove.
{% endstep %}
{% step %}
### Go live

Confirm execution rules, withdrawal terms, request rate budget and the support contact with Orbs, then open the venue to traders with the [Risk notice](risk.md) in view.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
The Global lane uses real USDC on Arbitrum One. Confirm funding instructions with the Orbs team before the first deposit.
{% endhint %}

## Time and cost

The stack, liquidity and interface already exist, so the portal route needs no code. Activation time and fee terms are confirmed by Orbs at activation. Questions: [Get help](../help.md).

## Next

- [Perps in your DEX](perps-in-your-dex.md): adding perps next to spot.
- [For KOLs and groups](kols.md): launching for a community.
- [Builder terms](terms.md): what a venue must keep in place.
