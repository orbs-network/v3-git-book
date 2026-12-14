---
description: "Orbs adds decentralized backend services to existing smart contracts through two execution services, Orbs Lambda and Orbs VM, run by the Orbs PoS validators."
---

# Execution services

Orbs runs as a separate decentralized execution layer between existing L1 and L2 chains and the application layer. It extends EVM and TON smart contracts with backend logic the contract sandbox does not allow.

## What smart contracts cannot do

Smart contracts are decentralized and secure, but the sandboxed L1 security model limits them by design.

- **No outside data.** Contracts cannot query data off their own chain (the "oracle problem"), such as a price feed or a social network.
- **No future actions.** Contracts only react to transactions, so they cannot act later on a condition (a stop loss, protecting a loan from liquidation) triggered by schedules, contract events, state changes or oracle data.
- **Fixed languages.** EVM contracts are written in Solidity and TON contracts in FunC. JavaScript, Python, Go and Rust cannot be used.
- **No history.** Contracts read only the latest state, so logic based on a past snapshot (such as votes by token holdings on a past date) cannot be built.
- **Limited API.** Contracts get basics such as crypto primitives and block time, not a new signature scheme, a complex native algorithm or unsupported math.
- **Limited storage and compute.** Contracts are expensive to run, so CPU heavy work (a neural network, big data analysis) does not fit.

## A decentralized backend

Because of these limits, many DeFi and Web3 projects still run a centralized backend: a single point of failure that exposes users to malicious behavior, adds liability and is costly to maintain. Orbs works as a decentralized serverless cloud: L3 backend services run by the Orbs PoS validators ([Guardians](staking.md)) replace the project's own server.

## Orbs Lambda and Orbs VM

| | Orbs Lambda | Orbs VM |
| --- | --- | --- |
| Similar to | AWS Lambda, decentralized | AWS EC2, decentralized |
| Code | JavaScript or TypeScript, allowed npm packages | Any language, packaged as a Docker image |
| Runs | On triggers: interval, cron, contract events, new blocks | Always on |
| Memory | Up to 100MB RAM | Up to 500MB RAM |
| CPU | Under 10% of an average cloud core | Under 20% of an average cloud core |
| Disk | No local filesystem | Up to 1GB per node |

Start with Orbs Lambda: a function can be written and deployed in as little as 30 minutes. Choose Orbs VM when the service must be always on or needs dependencies outside JavaScript. Orbs Lambda itself is implemented on Orbs VM.

Both run on public infrastructure where community auditors see code and data, so never store secrets or private data in either.

{% hint style="info" %}
Whether Orbs Lambda and Orbs VM still accept new deployments is not stated in the sources: [CONFIRM: Lambda and VM open to new builders, or archive].
{% endhint %}

## Related

- [Orbs Lambda](lambda.md): build and deploy a cloud function.
- [Orbs VM](vm.md): build and deploy a Docker service.
- [How Orbs L3 works](../network.md): validators, PoS and the L3 stack.
