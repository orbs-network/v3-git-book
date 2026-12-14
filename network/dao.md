---
description: "The Orbs DAO is the collective of staked ORBS holders who govern defined areas of the Orbs protocol through Snapshot votes and an onchain multisig."
---

# Orbs DAO

The Orbs DAO was established through [OIP-9](https://github.com/orbs-network/OIPs/issues/10). It acts through community votes on Snapshot and one onchain multisig wallet that holds hardcoded roles in the Orbs smart contracts.

## How governance works

Governance has three layers:

- **Governance.** Staked ORBS holders vote in the [Orbs Snapshot space](https://snapshot.box/#/s:orbs-network.eth) under [OIP-0](https://github.com/orbs-network/OIPs/issues/1) rules.
- **Execution.** One DAO multisig carries onchain only OIP decisions approved by Snapshot vote.
- **Protocol.** The Orbs PoS contracts and the Certification contract, where decisions take effect as verifiable transactions.

**Voting power** is the ORBS staked in the Orbs PoS contract at each proposal's snapshot block. Later staking or Guardian changes do not count for it. Guardians vote their whole delegated stake by default; any delegator can vote on their own instead. Voting is gasless: signed offchain messages that can be verified onchain.

**Proposals** go from community channels to a draft OIP on GitHub, are reviewed until labelled Final, then go to Snapshot. By default a vote runs 7 days with a quorum of 100M staked ORBS (roughly 10% of total stake). Abstentions count toward quorum, and voters can change their vote until the window closes. A proposal may set its own timing and quorum.

## What the DAO controls

At launch the DAO governs four areas; adding others needs an OIP vote.

1. **Protocol parameters.** The DAO multisig is the Functional Manager in the Orbs PoS contracts, with control over defined parameters including PoS reward rates.
2. **Guardian certification.** The DAO multisig is the Certification Manager on the [Certification contract](https://etherscan.io/address/0x8d2a2a4dbdf9c9d9dff72abc96a2751b70ab3011#code), with authority to certify and revoke Guardians.
3. **Major network upgrades.** All major upgrades, including the remaining Orbs V5 milestones and later versions, need an OIP vote.
4. **New protocol deployments.** New protocols and product modules that use the Orbs network need an OIP vote.

Areas 1 and 2 are enforced onchain by the multisig roles. Areas 3 and 4 are offchain, outside multisig control, resting on a binding commitment that no such change happens without an approved OIP vote. The aim is to enforce every area onchain over time. Future OIPs may extend the DAO to protocol revenue, burn mechanisms, liquidity strategies, grants and tokenomics, each with its own vote.

## The DAO multisig

| Item | Value |
| --- | --- |
| Roles | Functional Manager (Orbs PoS) and Certification Manager (Certification contract) |
| Ethereum address | [`0x95899d7be0eeee6Af05C4D4B90A66B3dd7Aa4369`](https://etherscan.io/address/0x95899d7be0eeee6Af05C4D4B90A66B3dd7Aa4369) |
| Polygon address | [`0x95899d7be0eeee6Af05C4D4B90A66B3dd7Aa4369`](https://polygonscan.com/address/0x95899d7be0eeee6Af05C4D4B90A66B3dd7Aa4369) |
| Threshold | 2 of 4 |
| Owners | `0x551ba5E928860FddE68Bf721730186d4dAC1F367`, `0xee36B237159459bbbae577908010bF1DE9662fB7`, `0xd53a0556d0C24c4Bd56f8b148bb750842Bc9ad4e`, `0x7f2F96597358458D6ac04b8562C6148FC61Fe47b` |

In this initial phase the four owners are Orbs team members. The role transfers to the multisig are recorded onchain: Functional Manager on [Ethereum](https://etherscan.io/tx/0x5edff02107905efe3a5fb1376802bee4a4c20f34ce8c15aed68dc95b03b51e70) and [Polygon](https://polygonscan.com/tx/0xd49923232e02c9afe4a34b35a6ab0aa9fcb3cf2eeb14e25f458311065d50dc1c), Certification Manager on [Ethereum](https://etherscan.io/tx/0x35b27ac4b5768a7b13a616d0655ba4d38b6e8b842680c711ebbd34c47e1da47f) and [Polygon](https://polygonscan.com/tx/0x8be0c9f5369dd1ab02a5414e14a87c983736cd5bc33c0784d0bc989b2359cf58).

## From proposal to execution

{% stepper %}
{% step %}
### Propose and vote

An OIP is drafted and discussed, then staked ORBS holders vote on Snapshot under its stated rules.
{% endstep %}
{% step %}
### Finalise and prepare

Quorum and result are confirmed and recorded. The multisig builds the transaction and checks it against the approved OIP.
{% endstep %}
{% step %}
### Sign, execute and publish

Required signers each review and approve, the transaction runs onchain, and its hash and outcome are published.
{% endstep %}
{% endstepper %}

In an emergency, where waiting risks financial loss or a material adverse effect and a Snapshot vote cannot be held in time, the Orbs core team may act first, only as far as needed. Any such action goes to a Snapshot ratification vote as soon as practicable, with a full explanation.

## Verify it yourself

- **Multisig contract:** verified source on Etherscan and Polygonscan.
- **Owners and threshold:** readable from the multisig contract.
- **Protocol roles:** the Functional Manager and Certification Manager addresses are readable from the PoS and Certification contracts.
- **Every execution:** a public transaction on Etherscan.
- **Every decision:** a public vote in the Snapshot space.

Resources: [OIP repository](https://github.com/orbs-network/OIPs), [OIP-0 governance rules](https://github.com/orbs-network/OIPs/issues/1), [OIP-9](https://github.com/orbs-network/OIPs/issues/10), [Orbs staking](https://staking.orbs.network/) and [Staking and Guardians](staking.md).
