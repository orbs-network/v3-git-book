---
description: "Orbs is secured by Proof of Stake. Guardians run the validator nodes, delegators stake ORBS with a Guardian, and both earn staking rewards."
---

# Staking and Guardians

The Orbs network is run by validators elected with Proof of Stake (PoS). The current model, Orbs PoS V3: Multi chain Staking, runs staking contracts on Ethereum and Polygon, with over 1 billion ORBS staked according to the v3 docs. This page covers network security, not who executes dSPOT orders.

## Guardians

Guardians are the elected validators. They run the Orbs validator nodes and subscribed applications, and represent the Orbs community.

- **Run a node.** Keep high uptime, check node services daily, run monitoring, and keep an ETH balance (between 0.5 and 1) on the signer address.
- **Serve delegators.** Accept delegation, set the delegators share of rewards, and communicate with them.
- **Self stake.** Following OGV-1 and OGV-2, a Guardian must hold a self stake of at least 3% of its total delegated stake. Stake above that ratio does not earn rewards.
- **Certified committee (optional).** Certified Guardians can operate virtual chains that require certification and receive a bootstrap fund in DAI, an annual total of 3000 DAI. Certification is managed by the [Orbs DAO](dao.md).

Only the top 22 Guardians by total delegated stake are eligible for staking rewards and bootstrap funds.

## Delegators

Delegators are ORBS holders who assign their stake to a Guardian. Rewards are paid in proportion to stake, only while the chosen Guardian is in the elected committee, and differ between Guardians.

{% stepper %}
{% step %}
### Prepare a wallet

Use an Ethereum and ERC-20 wallet such as MetaMask, holding ORBS and some ETH for gas.
{% endstep %}
{% step %}
### Open Tetra

Open the [Tetra staking wallet](https://staking.orbs.network/) in Chrome on desktop, or install Tetra Mobile, and connect the wallet.
{% endstep %}
{% step %}
### Stake and pick a Guardian

Select **STAKE**, choose a [Guardian](https://staking.orbs.network/?p=/guardians), approve the token transfer and confirm the staking transaction. Staking on Polygon is also available.
{% endstep %}
{% endstepper %}

A delegator can switch Guardian without unstaking. Unstaking has a 14 day cooldown. Delegators can override their Guardian's governance vote: see [Orbs DAO](dao.md).

## Rewards

Each Guardian earns 10% APR on its delegated stake, per the Orbs PoS guide, split as follows:

| Share | Default | Range |
| --- | --- | --- |
| Delegators | Two thirds (6.667% APR) | 0% to 66.667%, set in the [Guardians Portal](https://guardians.orbs.network/) |
| Guardian | One third (3.33% APR) | At least 33.33%, to cover node costs |

The rate each Guardian sets is shown in Tetra.

Reward rates are a protocol parameter the Orbs DAO can change, so check the live values in Tetra. Applications that run virtual chains on Orbs pay fees directly to Guardians for the computing resources used.

## Become a Guardian

1. **Set up a node** on your own infrastructure or on AWS, following the [Orbs PoS guide](https://orbs-doc.gitbook.io/pos/orbs-pos-universe/becoming-the-guardian).
2. **Fund the node address** with 0.1 ETH on Ethereum, and 1 POL on Polygon if you also register there.
3. **Register** in the [Guardians Portal](https://guardians.orbs.network/registration) with your Guardian wallet, a node address, a public IP and a website. Ethereum registration is required for certification.
4. **Stake** ORBS from the Guardian wallet with Tetra, and set the delegators share.
5. **Check** that your Guardian is listed and green on the [network status page](https://status.orbs.network/). Sync can take several hours.

To leave, unregister in the Guardians Portal on each network, then unstake ORBS and withdraw ETH and POL from the node address.

## Related

- [Orbs DAO](dao.md): how staked ORBS governs reward rates and certification.
- [How Orbs L3 works](../network.md): the validator network and PoS.
- [White papers](white-papers.md): staking and PoS contract repositories.
