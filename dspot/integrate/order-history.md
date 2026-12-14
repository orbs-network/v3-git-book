---
description: "Orbs dSPOT keeps every signed order in Order Sink, so your app can list a wallet's orders, show fill progress and let the user cancel an open order with one onchain transaction."
---

# Order history and cancel

A submitted dSPOT order is the start of tracking, not a finished trade. Limit, TWAP, stop loss and take profit orders can stay open, fill in parts or expire, so every integration needs a history view and a cancel action.

History and cancel always use the same partner ID and chain that created the order. The query sends your partner ID as `exchange`, never as `partner`.

## What history shows

Each order has a status, the original amounts, the amounts filled so far and a list of fills with transaction hashes.

- **Open:** accepted and waiting for execution. It may already hold partial fills. In raw Order Sink data, `"pending"` and `"eligible"` are open states.
- **Completed:** fully filled (`"completed"` in Order Sink).
- **Cancelled:** the onchain cancel was indexed. The Order Sink description may read `"cancelled by contract"`.
- **Expired:** the deadline passed before the order filled completely.

Amounts in history are raw integer strings: format them with the decimals of the order's own tokens, not the pair currently selected in your swap form. Use `historyKey` as the list and cache key in the SDKs, because legacy numeric IDs can repeat across contract deployments; keep `id` for display and cancellation.

## Fetch orders

{% tabs %}
{% tab title="React SDK" %}

{% code title="orders-list.tsx" %}
```tsx
import { useOrders } from "@orbs-network/spot-react";

export function OrdersList() {
  const { data: orders, error, isLoading, isRefetching, refetch } = useOrders();
  const filters = ["all", "open", "completed", "cancelled", "expired"] as const;
  // render orders?.[filter], keyed by order.historyKey
}
```
{% endcode %}

`useOrders()` polls history while it is mounted and stops when the panel closes. Keep it inside `AdvancedOrdersProvider`, including in a modal or portal. `useHistoryOrder(order, inputToken, outputToken)` formats one order: `inputAmount`, `inputAmountFilled`, `outputAmountFilled`, `progress`, `minOutputAmountPerTrade` and `fills`.

{% endtab %}
{% tab title="TypeScript SDK" %}

{% code title="orders.ts" %}
```typescript
import { createClient, Partners } from "@orbs-network/spot-ui";

export async function fetchOrders(account: Address, signal?: AbortSignal) {
  const client = await createClient(Partners.External, chain.id);
  const { orders, legacyLoaded } = await client.getOrders({ account, signal });
  return orders;
}
```
{% endcode %}

The client adds `chainId` and `exchange` itself, and `swapper` when you pass `account`; `client.getOrders()` without `account` reads every wallet for the configured chain and partner. The result is `{ orders, legacyLoaded }`. Do not add `page`, `limit` or a paging loop: those options apply only to legacy v1 history. Your app owns polling: reuse one client, avoid overlapping requests and refetch after submission or cancel.

{% endtab %}
{% tab title="API only" %}

{% code title="history-request" %}
```bash
curl --get 'https://order-sink-v2.orbs.network/orders' \
  --header 'Accept: application/json' \
  --data-urlencode 'swapper=0x5555555555555555555555555555555555555555' \
  --data-urlencode 'chainId=137' \
  --data-urlencode 'exchange=external'
```
{% endcode %}

v2 returns all matching orders in one request. Keep the raw `metadata.repermitDigest` of every order, even if you normalize the data in your own service: cancel needs it.

{% endtab %}
{% endtabs %}

## Cancel an open order

Cancel is an onchain transaction from the wallet that signed the order. It is not an Order Sink request.

{% tabs %}
{% tab title="React SDK" %}

{% code title="order-details.tsx" %}
```tsx
const cancellation = useCancelOrder(order);

{order.status === OrderStatus.Open && !cancellation.isSuccess && (
  <button
    disabled={cancellation.disabled || cancellation.isLoading}
    onClick={() => void cancellation.cancelOrder()}
    type="button"
  >
    {cancellation.isLoading ? "Cancelling…" : "Cancel order"}
  </button>
)}
```
{% endcode %}

`useCancelOrder()` calls your `walletInteractions.cancelOrder`, tracks the state, updates the cache and exposes `error` and the confirmed `txHash`.

{% endtab %}
{% tab title="TypeScript SDK" %}

{% code title="orders.ts" %}
```typescript
export async function cancelSelectedOrder(order: Order, account: Address) {
  const client = await createClient(Partners.External, chain.id);
  const request = client.getCancelOrderRequest(order);
  const txHash = await walletClient.writeContract({
    address: request.contractAddress as Address,
    abi: request.abi,
    args: request.args,
    functionName: "cancel",
    account,
    chain: walletClient.chain,
  });
  await waitForSuccessfulReceipt(txHash);
  const { orders } = await client.getOrders({ account });
  return { txHash, orders };
}
```
{% endcode %}

`getCancelOrderRequest()` picks the right v1 or v2 contract, ABI and arguments. Send it on `client.chainId`.

{% endtab %}
{% tab title="API only" %}

{% code title="cancel-order.ts" %}
```typescript
const cancelAbi = parseAbi(["function cancel(bytes32[] digests)"]);

export async function cancelOrdersSinkOrder(order: OrderResponse): Promise<Hash> {
  const permitDataResponse = await fetchPartnerConfig();
  const hash = await walletClient.writeContract({
    address: permitDataResponse.domain.verifyingContract,
    abi: cancelAbi,
    functionName: "cancel",
    args: [[order.metadata.repermitDigest]],
    account,
    chain: walletClient.chain,
  });
  const receipt = await publicClient.waitForTransactionReceipt({ hash });
  if (receipt.status !== "success") throw new Error("Order cancellation reverted");
  return hash;
}
```
{% endcode %}

Pass `metadata.repermitDigest`, not the Order Sink `hash`. `fetchPartnerConfig()` reads the same `/config` endpoint used to create the order.

{% endtab %}
{% endtabs %}

## What cancel does

- **It costs gas.** Placing an order is gasless for the user, but cancel, like approval and wrapping, is a normal transaction. Keep enough gas in the wallet. See [Gas: what is free](../../concepts/gas.md).
- **It stops future fills only.** Fills that already executed stay executed. For a partly filled TWAP or a partly filled order, the user keeps the output received so far, and cancel stops the rest.
- **It is not done when the wallet returns a hash.** Wait for a successful receipt, then refetch history until the status changes. Indexing can lag briefly.
- **It should run once.** Disable the button while a cancel is pending, and if history lags after a confirmed receipt, keep the hash and retry reads instead of sending a second cancel.

{% hint style="success" %}
Build explorer links from the fill and cancel transaction hashes with your own chain metadata. The SDKs have no network registry or explorer URLs.
{% endhint %}

## Related

- [Order lifecycle](../../concepts/order-lifecycle.md): from signature to fills, expiry and cancel.
- [Order Sink API reference](../../api/order-sink.md): the history endpoint and fields.
- [React SDK](react-sdk.md#order-history-and-cancel): the full history and detail components.
