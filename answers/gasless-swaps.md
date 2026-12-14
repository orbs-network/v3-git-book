---
description: "With the Orbs dSPOT Swap Aggregator, the user signs an EIP-712 quote and never sends the swap transaction, so the swap itself costs the user no gas; only wrapping a native token and a token approval do."
---

# How do I add gasless swaps?

The Swap Aggregator (formerly Liquidity Hub) is the market swap part of Orbs dSPOT. It fetches a quote, the user signs the quote's EIP-712 data, and the signed swap is submitted for execution. The user signs instead of sending the swap transaction, which is what makes the swap gasless. Two setup steps are still normal transactions.

## How it works

| Step | What the user does | Gas |
| --- | --- | --- |
| Fetch quote | Nothing; HTTP request | No |
| Wrap native input, if needed | Sends a wrap transaction | Yes |
| Approve the token, if allowance is low | Sends an ERC-20 approval | Yes |
| Sign the quote | Signs EIP-712 typed data | No |
| Submit and confirm | Nothing; the service submits, the app confirms the receipt | No |

The approval only repeats when the allowance no longer covers the input, so a returning user with enough allowance swaps an ERC-20 token with one signature.

In the Swap API, the quote shows the estimated execution gas in output token units (`gasAmountOut`) and an output after that gas (`outAmountWsMinusGas`). Whether the current SDK quote nets gas the same way is [CONFIRM: gas netting in the spot-ui swap quote].

The same rule covers the other dSPOT order types: placing a limit, TWAP or stop loss order is a signature, while wrapping, approval and onchain cancel need gas. Other providers also sell gasless flows: 0x has a Gasless API, and KyberSwap offers gasless limit orders.

## Code

Use `@orbs-network/spot-ui`. The older `@orbs-network/liquidity-hub-sdk` is deprecated, and its Permit2 spender and payload cannot be reused. This is the inline signing flow from the SDK README, run after any wrap and approval to `client.spenderAddress` are confirmed.

{% code title="swap.ts" %}
```ts
const quote = await client.getQuote({
  inToken, outToken, inAmount: inputAmountRaw, user: account,
  slippage: slippagePercent, signal,
});

const prepared = await client.prepareSwap({ quote, account, signal });
const { signerAddress, typedData } = prepared.signingRequest;
const signature = await walletClient.signTypedData({
  ...typedData,
  account: signerAddress,
});
const accepted = await client.submitSwap(prepared.order, signature, { signal });
```
{% endcode %}

`client.submitSwap()` resolves when the swap is accepted, not when it fills. Read `client.getOrder({ orderId: accepted.id })` until it completes before you show the swap as done. If your DEX has its own router, compare `quote.minimumAmountOut` with your route's protected minimum and keep your route as the fallback.

## Supported chains

Swap Aggregator chain coverage is confirmed per partner during onboarding. dSPOT orders are configured on these networks:

The Spot protocol config lists these networks: Ethereum, Optimism, Flare, BNB Chain, Unichain, Polygon, Monad, Sonic, HyperEVM, Sei, MegaETH, Robinhood Chain, Mantle, Base, Plasma, Arbitrum, Avalanche, Ink, Linea, Berachain and Katana (see [Supported chains](../chains.md)).

## FAQ

### Is the token approval gasless too?

No. The approval is a normal ERC-20 transaction from the user's wallet. It is needed only when the current allowance is below the swap amount.

### Can a user swap native ETH without gas?

No. Native input is wrapped first, which is a normal transaction. Swaps from an ERC-20 token with enough allowance need only the signature.

### What should my app do if submission times out?

Treat the result as unknown. Check the status of the original signed swap before you offer another attempt, and never send a DEX fallback after a swap that may have been accepted.

## Related

- [Swap Aggregator](../dspot/swap-aggregator.md)
- [Gas: what is free](../concepts/gas.md)
- [Swap Aggregator TypeScript SDK](../dspot/swap-aggregator/typescript-sdk.md)
