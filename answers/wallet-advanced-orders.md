---
description: "A wallet adds limit, TWAP, stop loss and take profit orders with one Orbs dSPOT integration; users sign with the wallet they already have, and no smart contract wallet is needed."
---

# How do I add advanced orders to a wallet app?

A dSPOT order is EIP-712 typed data, so any wallet that can sign typed data can place one. The user keeps their normal account (a regular account or an MPC signer), and the funds stay in it until the order fills. One integration covers four order types: limit orders, TWAP and DCA, stop loss and take profit.

## How it works

The wallet app supplies what it already has: the account and chain, a token registry with the wrapped native token, balances, a current quote for the full input amount and token USD prices. dSPOT supplies order calculation, the signing payload, submission, history and cancellation.

In the React SDK, the wallet layer is one `WalletInteractions` adapter with six methods:

- **shouldWrap:** decide from the selected input whether native input needs wrapping.
- **wrapNativeToken:** wrap native input, a normal transaction.
- **shouldApprove:** compare the live allowance for the RePermit contract with the exact input.
- **approveToken:** approve RePermit, a normal transaction.
- **signOrder:** sign the EIP-712 order. This costs no gas.
- **cancelOrder:** send the onchain `cancel` call.

Not using React? The TypeScript SDK (`@orbs-network/spot-ui`) has no React or wallet library dependency and works in Vue, Angular, Svelte, vanilla TypeScript and server side TypeScript. If no Orbs package can run, use the [API only](../dspot/integrate/api.md) path.

Some other order systems need a smart contract wallet. CoW Protocol's stop loss, take profit and TWAP run through its Programmatic Order Framework, which needs an ERC 1271 wallet such as Safe. dSPOT does not.

{% hint style="success" %}
Before the wallet prompt, paste the typed data into the [EIP-712 Order Preview](https://playground.orbs.network/developers/eip712) to check what the order sells, what it receives and when it can execute. The preview does not sign or submit anything.
{% endhint %}

## Code

The signing step forwards the SDK's exact typed data to the wallet. This excerpt is adapted from the `@orbs-network/spot-react` README (Viem and Wagmi).

{% code title="use-wallet-interactions.ts" %}
```ts
const signOrder = useCallback<WalletInteractions["signOrder"]>(
  async ({ signerAddress, typedData }) => {
    if (!walletClient) throw new Error("Connect a wallet first");

    return walletClient.signTypedData({
      ...typedData,
      account: signerAddress,
    });
  },
  [walletClient],
);
```
{% endcode %}

Return the complete `0x` signature unchanged. The SDK supplies the spender, the cancel contract and its arguments, so the wallet forwards those values instead of rebuilding them.

## Supported chains

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](../chains.md)).

The wallet must use the same chain for reads, signatures and transactions, and must check partner availability for that chain.

## FAQ

### Do users need a smart contract wallet?

No. The order is signed with any EIP-712 capable wallet. The signer must be the order's `swapper`, the address that owns the funds.

### Where do users see their open orders?

In history. The React SDK's `useOrders()` hook polls Order Sink while mounted, and the TypeScript SDK uses `client.getOrders({ account })`. Both send your partner ID as `exchange`.

### What does the user pay in gas?

Placing an order is one signature and costs no gas. Wrapping, approving RePermit and cancelling onchain are normal transactions that need gas.

## Related

- [Add stop loss and take profit to a wallet](../dspot/guides/sltp-wallet.md)
- [TypeScript SDK](../dspot/integrate/typescript-sdk.md)
- [Order history and cancel](../dspot/integrate/order-history.md)
