---
description: "With Orbs dSPOT, signing and placing an order costs the user no gas; wrapping a native token, approving the spender and cancelling onchain are normal transactions that need gas."
---

# Gas: what is free

"Gasless" in Orbs dSPOT means one thing: the order itself is a wallet signature plus an HTTP request, so placing it costs no gas. A few setup and cancel steps are still normal onchain transactions, and your UI should say so before the user starts.

## Action by action

| Action | Who acts | Gas? |
| --- | --- | --- |
| Fetch config, quote or preview | Your app (HTTP) | No |
| Sign the order (EIP-712) | User's wallet, signature only | No |
| Submit the order to Order Sink | Your app (HTTP) | No |
| Fill the order | Orbs L3 nodes | No transaction from the user |
| Read history and status | Your app (HTTP) | No |
| Wrap native input (for example ETH to WETH) | User's wallet | Yes |
| Approve the spender for the input token | User's wallet | Yes |
| Cancel onchain through RePermit | User's wallet | Yes |

The same split applies to Swap Aggregator swaps: signing and submitting the quote is free, while wrapping and approval are wallet transactions.

How the cost of fill transactions is reflected in what the user receives is [CONFIRM: how fill execution costs are charged or reflected in output].

<figure><img src="../.gitbook/assets/gas-who-pays.svg" alt="Fetching config, signing, submitting, filling and reading history cost the user no gas, while wrapping native input, approving the spender and cancelling onchain are wallet transactions that need gas."><figcaption><p>Placing and filling an order needs no transaction from the user wallet.</p></figcaption></figure>

## What is free

The user signs the prepared EIP-712 order once. Your app then posts that signed order to Order Sink, and Orbs L3 nodes execute every fill. The user's wallet sends no transaction to place the order or to fill it, which is why a TWAP with ten fills still needs only one signature.

## What needs gas

Three wallet operations are real transactions. In the React SDK they are three of the six methods in `WalletInteractions`:

{% code title="use-wallet-interactions.ts" %}
```ts
return useMemo<WalletInteractions>(
  () => ({
    shouldWrap,       // check: free
    shouldApprove,    // allowance read: free
    wrapNativeToken,  // transaction: gas
    approveToken,     // transaction: gas
    signOrder,        // EIP-712 signature: free
    cancelOrder,      // transaction: gas
  }),
  [shouldWrap, shouldApprove, wrapNativeToken, approveToken, signOrder, cancelOrder],
);
```
{% endcode %}

Wrap, approve and cancel must each wait for a successful receipt (and throw on revert) before the flow continues. Full adapter: [React SDK](../dspot/integrate/react-sdk.md#implement-wallet-interactions).

## Approvals: exact or standing

For dSPOT orders the allowance goes to the RePermit contract (the order's `domain.verifyingContract`), never to the reactor. The SDK passes two values to `approveToken`: `amount`, the exact required input, and `approvalAmount`, a suggested cap that defaults to the maximum uint256. Whether to approve the exact amount or a standing cap is your host policy. An exact approval costs gas for every new order whose amount exceeds the current allowance; forwarding `approvalAmount` (a standing approval) saves those transactions for repeat orders, so make it an explicit choice by the user or host. `shouldApprove` should compare the current allowance with the exact `amount`.

## Show gas honestly in your UI

- Label the order step "No gas to place this order", not "Free".
- Before the user starts, check the balance covers gas for wrapping and approval, and leave enough for a later cancel.
- Show wallet gas separately from any displayed order fee. Gas for wrap, approve and cancel is not part of `form.fees`.
- If a wrap or approval succeeds but signing is rejected, tell the user those transactions already happened.

## Related

- [Fees and rev share](fees.md)
- [Order lifecycle](order-lifecycle.md)
- [How do I add gasless swaps?](../answers/gasless-swaps.md)
