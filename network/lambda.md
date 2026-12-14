---
description: "Orbs Lambda is an event driven, serverless and decentralized cloud function, like AWS Lambda, written in JavaScript and executed by the Orbs network validators."
---

# Orbs Lambda

Orbs Lambda runs short JavaScript (or TypeScript) functions on the Orbs network. Validators watch each function's triggers and one of them runs it when a trigger fires, with no servers to manage and no single operator.

## What Orbs Lambda is

Orbs Lambda adds to L1 smart contracts what their sandbox cannot do ([Execution services](execution-services.md)), without a centralized backend. Dapps can move their own backend logic to it. Validators and the L3 stack are described in [How Orbs L3 works](../network.md).

- **JavaScript, not a contract language.** Use npm packages such as web3.js and node-fetch.
- **Triggers.** A time interval, a cron schedule, contract events or new blocks on supported chains.
- **Example uses.** A price feed posting a signed, aggregated price from several sources every minute; push alerts before a lending position nears liquidation; votes on historic balances across Ethereum, Polygon and BNB Chain; auto compounding vaults; TWAP (splitting a large trade into smaller trades every few minutes).

A function can be written and deployed in as little as 30 minutes. For always on services or other languages, use [Orbs VM](vm.md). Check with the Orbs team through [Get help](../help.md) before starting a new deployment.

## Build a lambda

You need Node.js, Git and a GitHub account. Pick a unique ID (lowercase letters, numbers and dashes, for example `unique-example`), check it is free in the [Orbs Lambda repo](https://github.com/orbs-network/orbs-lambda), and fork or clone the repo. The ID is registered on first deployment and is a top level folder holding `index.js`, optional `.js` and `.json` dependencies and an optional `test` folder of `.spec.js` files. Any `package.json` stays in the root.

{% code title="my-lambda-project/" %}
```text
my-lambda-project/
├─ unique-example/
|  ├─ index.js
|  ├─ optional-dependency.js
|  ├─ optional-dependency.json
|  ├─ test/
|  |  ├─ my-tests.spec.js
|  |  ├─ more-tests.spec.js
├─ package.json
```
{% endcode %}

`index.js` must export `register` in CommonJS format and import with `require()`. This v3 docs example checks an Aave position every 10 minutes and closes it near liquidation, via a contract deployed for this lambda.

{% code title="unique-example/index.js" %}
```javascript
const BigNumber = require("bignumber.js");

// config
const aaveAbi = [{/* ... */}];
const closingAbi = [{/* ... */}];
const positionAddress = "0xe93C0f419AF19297D320563214Adbb2f28EF4C0c";

// globals
let aaveContract; // the standard Aave contract
let closingContract; // contract for closing Aave positions, deployed for this lambda

async function checkAavePosition(args) {
  if (!aaveContract) aaveContract = new args.web3.eth.Contract(aaveAbi, "0x7d2768dE32b0b80b7a3454c06BdAc94A69DDc7A9");
  if (!closingContract) closingContract = new args.web3.eth.Contract(aaveAbi, "0xBB51bD166d68c3DC5860190844Dfe1056Cea3122");
  const position = await aaveContract.methods.getPositionData(positionAddress).call();
  if (new BigNumber(position.healthFactor).dividedBy("1e18").toNumber() < 1.05) {
    await closingContract.methods.closePosition(positionAddress).send();
  }
}

module.exports.register = function(engine) {
  engine.onInterval(checkAavePosition, {
    interval: "10m", 
    network: "ethereum"
  });
}
```
{% endcode %}

To deploy, check the folder layout, run your tests, use only allowed packages, fund gas if the lambda sends transactions, and open a pull request to the repo. CI runs sanity checks and comments on the pull request. Validators pick up merged changes several times a day, so a start can take several hours. Logs and exceptions appear on the [network status page](https://status.orbs.network).

## Execution triggers

A lambda registers one or more triggers in `register`. One validator runs each trigger by default; `concurrency: "multiple"` has several run it, for custom consensus. Every handler gets `args.web3` (when a network is set) and `args.guardians`, a map of Guardian name to `weight`, `nodeAddress`, `guardianAddress`, `ip` and `currentNode`.

{% code title="triggers.js" %}
```javascript
// run every 10 minutes on Ethereum mainnet
engine.onInterval(handler, { interval: "10m", network: "ethereum" });

// run every Monday at midnight (00:00) on Polygon mainnet
engine.onCron(handler, { cron: "0 0 * * 1", network: "polygon" });

// run every time there's a swap in the Uniswap V2 pair for ORBS-ETH
engine.onEvent(handler, { network: "ethereum", contractAddress: "0xC98B3B8C7CC0D7D925d1a407347b845D9F001391", abi, eventName: "Swap" });

// run every time there are new blocks on BNB Chain
engine.onBlocks(handler, { network: "bsc" });
```
{% endcode %}

| Trigger | Options and behavior |
| --- | --- |
| onInterval | `interval` as `[integer]m\|h\|d` (`"10m"`, `"6h"`, `"30d"`). At least once per interval, at no exact time, rarely more than once. |
| onCron | Standard cron string, such as `"42 * * * *"` (every hour at minute 42). |
| onEvent | `network`, `contractAddress`, `abi`, `eventName` required; optional `filter` matches web3 `getPastEvents`. One call per new event, in `args.event`. |
| onBlocks | `network` required. New blocks only, as a continuous range in `args.fromBlock` and `args.toBlock`, so no block is missed. |

## Limits and environment

| Item | Limit |
| --- | --- |
| Memory | 100MB of RAM max. Globals are a cache only; a lambda can restart any time and lose them. |
| CPU | For I/O bound work. Over 10% of an average cloud core for long periods risks termination. |
| Disk | No local filesystem access. |
| Logs | `console.log()` output and thrown exceptions show on the status page. |
| Secrets | Code and data are public, like a smart contract. Never store secrets. |
| Networks | `ethereum`, `polygon`, `bsc` (BNB Chain), `avalanche`, `fantom`, all mainnet. |
| Packages | `web3`, `ethereum-multicall`, `bn.js`, `bignumber.js`, `node-fetch`, `axios`, every `@orbs-network/*` package. Versions in the repo's [package.json](https://github.com/orbs-network/orbs-lambda/blob/master/package.json); request more via an issue. |

## Original v3 pages

This page merges the 13 Orbs Lambda v3 pages (What is Orbs Lambda? through Deploying to production), which forward here. The empty pages Sending transactions, Testing locally and Analyzing execution were removed.
