---
description: "TON Access, TON Vote and the Open DeFi Notification Protocol are earlier community projects that ran on the Orbs network. They are archived and not part of the current Orbs products."
---

# Archive: TON projects

These three projects were listed under Community Projects in the Orbs v3 docs and used the Orbs network validators for decentralized infrastructure. For current products see [dSPOT](../dspot.md) and [dPERPS](../dperps.md).

{% hint style="info" %}
Whether each service still runs is [CONFIRM: live status of TON Access, TON Vote and the Notification Protocol]. Check the linked repositories before relying on them.
{% endhint %}

## TON Access

TON Access gave unthrottled, anonymous RPC access to the TON blockchain through the decentralized nodes of the Orbs network. TON dapp clients made HTTP queries from the browser (getters, balances, block data) with no API key or backend. It supported two TON RPC protocols:

- [TonCenter HTTP API v2](https://toncenter.com/api/v2/), as a replacement for the `https://toncenter.com/api/v2/jsonRPC` endpoint.
- [TonHub HTTP API v4](https://github.com/ton-foundation/ton-api-v4), as a replacement for the `https://mainnet-v4.tonhubapi.com` endpoint.

Benefits listed in the v3 docs: no throttling (public endpoints throttle anonymous users to 1 request per second), no API key to register and hide, no RPC backend to run, and independent nodes instead of one company. Developer docs are in the [ton-access repository](https://github.com/orbs-network/ton-access).

## TON Vote

TON.Vote is a decentralized, onchain and trustless DAO voting platform built for the TON ecosystem, and the v3 docs describe it as the official DAO voting platform of the TON Foundation.

TON.Vote uses Orbs L3 technology for verified results: Orbs Guardians independently check that votes shown in the UI match the smart contract data, on top of independent validators and manual chain checks.

Links: [ton.vote](https://ton.vote/), [GitHub](https://github.com/orbs-network/ton-vote), [white paper](https://www.orbs.com/white-papers/ton-vote/) and [Telegram support](https://t.me/TONVoteSupportGroup).

## Notification Protocol

The Open DeFi Notification Protocol was a community led project for free, decentralized mobile alerts about onchain events in a user's DeFi positions. Goals: always free (no subscription or ads), persistent alarms and even phone calls so liquidation warnings are not missed, support for Ethereum, BNB Chain, Polygon and more, and public alert nodes anyone could run.

A project integrated by writing a small web3 compatible JavaScript class and opening a pull request to the [projects repository](https://github.com/open-defi-notification-protocol/projects). The v3 example warned Aave users when their health factor dropped below 1.1. Type definitions are in [interfaces.ts](https://github.com/open-defi-notification-protocol/projects/blob/master/interfaces.ts).

To test a new integration (the v3 example calls it "SuperLend"):

1. From the repo root, run `npm install`.
2. Create `/_test/dev-keys.json` with an API key for a web3 provider such as Infura or Alchemy.
3. Create `/_test/test-superlend.js`, copying one of the example tests.
4. Run `node ./_test/test-superlend.js`.

The classes ran on alert nodes operated by the public validators of the Orbs network, scanning new blocks to notify subscribers.

## Related

- [Legacy protocol pages](legacy-protocols.md): where the old community project URLs forward.
- [How Orbs L3 works](../network.md): the validator network these projects used.
- [White papers](white-papers.md): includes the TON Vote paper.
