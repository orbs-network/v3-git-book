---
description: "An Orbs partner ID tells dSPOT which partner configuration, chains and fee terms apply to your orders. Start today with the shared ID external; no request is needed."
---

# Get a partner ID

Every dSPOT request names a partner. The partner ID selects the server side configuration for your orders: protocol addresses, exchange adapter, fee reference and the chains enabled for you. It also attributes orders and history to you.

You do not need to ask for anything to start building. Use your DEX partner ID if Orbs already gave you one; otherwise use `external`.

## What a partner ID does

- **Configuration.** The SDK client and the API load the partner's configuration for the connected chain. Signing and approval use the protocol addresses it returns, never hard coded ones.
- **Partner chains.** Protocol coverage and partner availability are separate. A chain in the Spot config is not automatically enabled for every partner, so check the partner and chain pair before enabling order creation.
- **Fees.** The configuration carries the fee reference that the signed order template uses. Fee terms, including those for `external`, are set per partner during onboarding.
- **History.** Order history filters by partner: the API sends it as the `exchange` query parameter, and the SDK sends the exact `Partners` value (for example `Partners.Quick` sends `quick`).

## Use external today

The same value works across every integration method. Keep one partner ID for quotes, orders, history and cancellation.

| Integration | Partner value | Where it goes |
| --- | --- | --- |
| API only | `"external"` | `GET https://order-sink-v2.orbs.network/config?partner={partner}&chain={chainId}` and `exchange` in history |
| TypeScript SDK | `Partners.External` | `createClient(Partners.External, chainId)` |
| React SDK | `Partners.External` | `partner` prop on `AdvancedOrdersProvider` |
| Swap Aggregator | `Partners.External` | `createClient` in `@orbs-network/spot-ui` |

{% code title="client.ts" %}
```ts
import { createClient, Partners } from "@orbs-network/spot-ui";

const client = await createClient(Partners.External, chainId);
```
{% endcode %}

If client initialization fails for a chain, the partner is not configured there. Show the configuration problem and keep submission disabled; do not switch to another chain or another partner. The old docs mention a `getPartnerChains(partner)` helper; the 2.2.x SDKs (2.2.6 included) do not export it. Your app owns partner discovery and its chain selector, and `createClient(partner, chainId)` is the check: it loads and validates the `/config` response and rejects a pair that is not configured.

## When you need your own ID

DEXs with their own configuration have a member in the exported `Partners` enum, such as `Partners.Quick` or `Partners.Thena`. You need one when you want:

- your own fee terms and rev share, agreed with Orbs ([Fees and rev share](concepts/fees.md));
- chains or adapters configured for your DEX;
- history and analytics that show only your orders.

There is no self serve signup for a partner ID today: ask in the Orbs support group named in the SDK docs ([Get help](help.md)) and start building with `external` while you wait.

{% hint style="success" %}
{% endhint %}

{% hint style="warning" %}
Never derive a partner ID from your DEX name, hostname or chain, and never borrow another partner's ID. Use the exact value Orbs gives you, or `external`.
{% endhint %}

## dPERPS uses lane keys instead

The Perps API does not use dSPOT partner IDs. It routes every request with a partner chain key, by default `global:42161` (partner `global` on Arbitrum One), sent in the `X-Partner-Chain-Key` header and hashed into every signature. The partner ID `default` is a separate lane, not an alias for `global`. See [Quickstart: perps](quickstart/perps-exchange.md).

## Related

- [Partner config and fees](dspot/integrate/partner-config.md): the full configuration response and fee fields.
- [Supported chains](chains.md): protocol coverage by chain.
- [Quickstart: limit order](quickstart/limit-order.md): `Partners.External` in a working React form.
