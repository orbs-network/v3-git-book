---
description: "Orbs is a decentralized Layer 3 (L3) network that runs on top of existing chains such as Ethereum and TON and adds execution that smart contracts cannot do alone."
---

# How Orbs L3 works

Orbs is open, decentralized, public blockchain infrastructure run by permissionless Proof of Stake (PoS) validators. As a Layer 3 protocol, it adds execution on top of the L1 or L2 chain where apps keep their liquidity and contracts. dSPOT and dPERPS are built on it.

## A decentralized network

- **Dozens of permissionless validators.** Anyone can join the Orbs consensus protocol. Dozens of independent validators have run Orbs mainnet since early 2019; elected validators are called Guardians.
- **Proof of Stake as EVM smart contracts.** A Guardian committee is elected by PoS. Validators stake ORBS in smart contracts on Ethereum and Polygon and can receive delegated stake. Over 1 billion ORBS is staked in the Orbs PoS contracts, according to the v3 docs.
- **Security backed by Ethereum.** The PoS election runs as smart contracts on Ethereum mainnet, relying on Ethereum's security. Orbs describes this as the first PoS network that does not calculate its own elections, and the elections are [auditable from outside](https://www.orbs.com/pos-external-oversight/).

Staking, delegation and rewards are covered in [Staking and Guardians](network/staking.md).

## Where L3 sits in the stack

Blockchain infrastructure is often modeled as a stack, each layer adding to the one below.

| Layer | Adds | Examples |
| --- | --- | --- |
| Layer 1 | Core security; often holds app liquidity | Ethereum, TON |
| Layer 2 | Throughput, more users, lower fees | Arbitrum, Base |
| Layer 3 | Execution beyond sandboxed L1 and L2 contracts, via external validators and oracle networks | Chainlink, Orbs |
| Application | Dapps serving users directly | Uniswap, Compound |

Orbs works with existing L1 and L2 chains such as Ethereum, TON, Polygon, BNB Chain, Avalanche, Base and Sonic. Apps keep their liquidity where it is. Orbs acts as a decentralized backend for EVM and non EVM contracts and does not compete with the L1s it runs on.

## Running on EVM and TON

Orbs supports two primary L1 families, built for close interoperability with contracts on both.

- **EVM.** Orbs supports the leading EVM chains, including Ethereum mainnet, Polygon, BNB Chain and Avalanche, and contracts written in Solidity. More at [ethereum.org](https://ethereum.org/).
- **TON.** Orbs supports TON mainnet and contracts written in FunC, and is designed to complement TON's asynchronous model. More at [ton.org](https://ton.org/).

Chains where dSPOT orders run today are on [Supported chains](chains.md), generated from the live protocol config.

## Network diagram

The network diagram shows dozens of independent validators running PoS consensus and the Orbs protocol together, between the application layer and the L1 and L2 chains below. Orbs PoS itself is L1 smart contracts on those chains.

Orbs is not an L1 blockchain. It is more accurately described as an oracle network similar to [Chainlink](https://chain.link/), operating at L3.

<figure><img src=".gitbook/assets/v3-network-diagram.png" alt="Orbs Network diagram: ORBS token holders elect validator nodes through PoS and earn protocol fees; the validator nodes form an L3 infrastructure layer that runs Orbs protocols such as TWAP, notifications and DAO voting between dapps and L1 and L2 blockchains."><figcaption><p>The Orbs Network, from the v3 docs. Some protocols shown are now archived.</p></figcaption></figure>

## Built on Orbs L3

Orbs is built for advanced onchain trading: aggregated liquidity, advanced orders and decentralized derivatives. The Build side products run on this network, and dSPOT orders are executed by Orbs L3 nodes ([Who executes orders](concepts/who-executes-orders.md)).

- [Execution services](network/execution-services.md): What smart contracts cannot do, and how Orbs adds it.
- [Staking and Guardians](network/staking.md): Validators, delegators, staking and rewards.
- [Orbs DAO](network/dao.md): How staked ORBS holders govern the protocol.
- [White papers](network/white-papers.md): Papers, protocol spec and contract repositories.
- [dSPOT](dspot.md): Swaps, limit orders, TWAP and stop orders on Orbs L3.
