---
description: "The six core Orbs dSPOT contracts have the same address on every supported chain, and per chain adapters and partner entries live in the Spot configuration file."
---

# Contracts and addresses

The [Spot configuration](https://github.com/orbs-network/spot/blob/master/config.json) is the source of truth for Orbs dSPOT addresses. The shared contracts sit under its `"*"` key and are deployed at the same address on every supported chain. In code, always take addresses from the partner configuration response or the SDK client rather than from this page.

| Contract | Address (same on every chain) |
| --- | --- |
| WM | `0x0005d5cE0dB57e5BE3b2b8b6FeB75f0ccd015000` |
| RePermit | `0x00002a9C4D9497df5Bd31768eC5d30eEf5405000` |
| Cosigner | `0x000ECFa392ecDEfEE6e2a5C095d39B7A32f1E000` |
| Reactor | `0x000000b33fE4fB9d999Dd684F79b110731c3d000` |
| Executor | `0x000642A0966d9bd49870D9519f76b5cf823f3000` |
| Refinery | `0x000E474c0D7084EAA35A501035E73269f4b009A5` |

Source: the `"*"` entry of [spot/config.json](https://github.com/orbs-network/spot/blob/master/config.json), read on 14 Dec 2026.

## What each contract does

Only what the current docs state:

- **RePermit**: token authorization and cancellation. Users approve it to spend the input token, it is the EIP-712 `domain.verifyingContract` of every order, and `cancel(bytes32[])` on it cancels an order.
- **Reactor**: encoded in the signed order as the permit `spender` and as `witness.reactor`. It is not the ERC-20 allowance spender, so never approve it.
- **Executor**: fixed in every order as `witness.executor`. It is the allowlisted filler contract: it runs the swap venue calls (multicall) and handles surplus.
- **WM, Cosigner, Refinery**: part of the six core contracts every supported chain must have. WM manages the executor allowlist and admin functions (executors must be allowlisted through WM), Cosigner attests to trigger and market prices, and Refinery batches multicalls and sweeps balances by basis points.

The agent skill template hardcodes RePermit as `verifyingContract` and the Reactor and Executor addresses; do not replace them.

## Adapters and partner entries

Each order names an exchange adapter in `witness.exchange.adapter`. Adapters come from two places in `config.json`:

- **Shared partner entries** under `"*".dex`: each partner (for example `external`, `agent`, `quick`) has a `universal` adapter and a fee contract address. Fee contract addresses are not fee percentages.
- **Per chain entries** under each chain ID: an `adapter` map of liquidity source adapters and a `dex` map of partners on that chain. For example, Robinhood Chain (`4663`) lists adapters named Kyber, OpenOcean, LiFi, ZeroX and OKX.

An empty chain specific adapter map still inherits the shared adapters. Read the [current file](https://github.com/orbs-network/spot/blob/master/config.json) for exact per chain addresses; it changes when new adapters are deployed.

## Swap Aggregator contracts

The Swap Aggregator (formerly Liquidity Hub) contracts are in [orbs-network/liquidity-hub](https://github.com/orbs-network/liquidity-hub), with deploy inputs in [script/input/config.json](https://github.com/orbs-network/liquidity-hub/blob/master/script/input/config.json). Shared entries in that file:

| Name | Address |
| --- | --- |
| admin | `0x000066320a467dE62B1548f46465abBB82662331` |
| executor | `0x9B350b26B82F3c088e1C0C345a904ee5EB655E15` |
| reactor | `0xc19E284C8f5ccef721a761d0CA18dc8E9a612aFd` |
| reactor2 | `0x41EECa1CAccD83757c84ad6531B935F4600AA094` |
| reactorPartial | `0x733aB5c10ad6D5183a135C733C135F9aBD4Ef0EA` |
| repermit | `0xbBa2344A886D66f43AC0E9ed980Cc14c82715aEC` |

The same file lists 21 fee contracts (`fee00` to `fee20`) and a few chain specific entries. Which of these contracts serve current swaps is [CONFIRM: which Swap Aggregator contracts are current, now that spot-ui prepares swaps as Spot orders]. The old Swap docs name Permit2 at `0x000000000022D473030F116dDEE9F6B43aC78BA3` as the allowance target for Liquidity Hub swaps.

## dPERPS contract

The dPERPS Global lane on Arbitrum One uses the rollup contract `0xd2c8793397036f6D2F60A93D3eB28295a3F1B102` for both the EIP-712 signing domain and collateral deposits. See [Connection](dperps/api/connection.md).

## Verify on an explorer

1. Compare the address with `config.json` and with the `/config` response for your partner and chain.
2. Open it on the chain's block explorer, for example [RePermit on Etherscan](https://etherscan.io/address/0x00002a9C4D9497df5Bd31768eC5d30eEf5405000), and check there is contract code at that address.
3. For a shared contract, the address must be identical on every chain. A different address for RePermit, Reactor or Executor is a red flag.

Check each address on the chain's block explorer, and compare it with the config file, before relying on it.

## Related

- [Supported chains](chains.md)
- [Security and audits](concepts/security.md)
- [Partner config and fees](dspot/integrate/partner-config.md)
