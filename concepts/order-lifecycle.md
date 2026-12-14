---
description: "An Orbs dSPOT order goes from partner configuration and one wallet signature to an accepted order in Order Sink, then to fills, and ends completed, cancelled or expired."
---

# Order lifecycle

Every Orbs dSPOT order type (limit orders, TWAP and DCA, stop loss and take profit) follows the same lifecycle. The rule to remember: a successful submission starts tracking; it is not proof that a trade happened.

## The five steps

1. **Configure.** Resolve trusted configuration for the partner and the connected chain (`GET https://order-sink-v2.orbs.network/config?partner={partner}&chain={chainId}`, or the SDK client).
2. **Prepare funds.** Orders spend ERC-20 tokens only. Wrap native input and approve RePermit when needed.
3. **Sign and submit.** Build one order attempt, sign its EIP-712 payload, and submit that same signed order to Order Sink as `{ signature, order, status: "pending" }`.
4. **Track.** Fetch history for the swapper and chain, always sending the partner ID as `exchange`, not `partner`.
5. **Cancel (optional).** Send the onchain cancel transaction, confirm its receipt, then refresh history.

## Wallet actions and completion signals

| Stage | User action | Done when |
| --- | --- | --- |
| Configuration and preview | HTTP or local calculation | Partner and chain configuration and the current form are valid. |
| Wrap, if needed | Onchain transaction | Successful receipt for the full input. |
| Approve RePermit, if needed | Onchain ERC-20 transaction | Successful receipt and enough allowance to RePermit, not the reactor. |
| Sign | EIP-712 signature | The exact message and original signature are kept together. |
| Submit | Order Sink HTTP request | Accepted means "Order submitted", not filled. |
| Track | History queries | Real fills and current state come from history. |
| Cancel | Onchain transaction, then history refresh | Receipt confirmed; history shows the result. |

## Status names

Order Sink returns the status in `metadata.status`:

- **`pending`** and **`eligible`**: open. A new order starts as `pending`.
- **`completed`**: filled.
- A cancelled order may show `metadata.description` as `"cancelled by contract"` after the onchain cancel is indexed.

The agent relay documents the full terminal set: `filled`, `completed`, `partially_completed`, `cancelled`, `expired`, `failed` and `rejected`. `partially_completed` means at least one chunk succeeded and at least one did not. A cancel can surface as `cancelled`, or as `failed` with cancellation text.

The React SDK groups orders with the `OrderFilter` values `ALL`, `OPEN`, `COMPLETED`, `CANCELLED` and `EXPIRED`.

Useful tracking fields: `metadata.expectedChunks` (expected fills), `metadata.chunks` (fill details), `metadata.lastPriceCheck` and `metadata.nextEligibleTime`.

{% code title="order-status.sh" %}
```bash
curl -fsS "https://agents-sink.orbs.network/orders?hash=$order_hash" \
  | jq -r '.orders[0] | (.metadata.status // .status // "pending")'
```
{% endcode %}

The agent skill polls every 5 seconds until a terminal status. App integrations query `https://order-sink-v2.orbs.network/orders?swapper={account}&chainId={chainId}&exchange={partner}`, which returns all matching orders in one request.

<figure><img src="../.gitbook/assets/order-lifecycle.svg" alt="A signed order is submitted to Order Sink as pending, becomes eligible, and ends as completed, partially_completed, cancelled, expired, failed or rejected."><figcaption><p>Order states as returned in metadata.status. Accepted is not filled.</p></figcaption></figure>

## Cancel and what it ends

Cancel calls `cancel([metadata.repermitDigest])` on the RePermit contract from the same address that signed. Use `metadata.repermitDigest`, never the Order Sink `hash`. A wallet returning a hash is not the end: wait for the receipt, then refetch until history shows the cancelled state. Fills that already executed stay executed.

## Recover from a lost response

If the submit response times out, treat acceptance as unknown. Check recent history for the original account, chain and order before creating a new attempt, and do not sign a new nonce automatically. If the account or chain changes before submission, throw the attempt away and prepare it again; never reuse its signature.

{% hint style="warning" %}
Execution can spend funds before a cancel confirms. Before retrying any wallet action, re-read history so the user does not place the same order twice.
{% endhint %}

## Related

- [Order history](../dspot/integrate/order-history.md)
- [Errors and troubleshooting](../errors.md)
- [Gas: what is free](gas.md)
