---
description: "The Orbs Order Sink API serves the signing template for dSPOT orders, accepts signed limit, TWAP and DCA, stop loss and take profit orders, and returns order history."
---

# Order Sink API

Order Sink is the HTTP service that accepts and tracks dSPOT orders: limit orders (dLIMIT), TWAP and DCA (dTWAP), and stop loss and take profit (dSLTP). Fetch config, sign one RePermit order, post it, read history, cancel onchain; the step by step flow is in [API only](../dspot/integrate/api.md).

{% hint style="info" %}
This page is a Markdown draft. Fern will generate it from an OpenAPI spec that still has to be written and checked by engineers ([CONFIRM: OpenAPI owner]).
{% endhint %}

## Base URL and conventions

Base URL: `https://order-sink-v2.orbs.network`. Send `Accept: application/json` (plus `Content-Type: application/json` on writes). No API key is documented.

- Amounts are integer base unit strings (1 USDC is `"1000000"`).
- ERC-20 only: wrap native input first. Approve `domain.verifyingContract` (RePermit), not `order.spender` (the reactor).
- Each fill must meet the host's `minTradeSizeUsd`, a finite positive USD value (for example 10, 25 or 50).
- Partner: your ID or `"external"` ([Partner config](../dspot/integrate/partner-config.md)).

## GET /config

Returns the server controlled EIP-712 `domain`, `types`, `primaryType` and a base `order` template for one partner and chain. Fetch it at the start of every create attempt and before a cancel.

| Parameter | In | Required | Meaning |
| --- | --- | --- | --- |
| `partner` | query | Yes | Your partner ID, or `external`. URL encode it. |
| `chain` | query | Yes | Chain ID of the connected wallet, for example `137`. |

{% code title="config-request.sh" %}
```bash
curl "https://order-sink-v2.orbs.network/config?partner=external&chain=137" \
  -H "Accept: application/json"
```
{% endcode %}

Placeholder addresses; always fetch your own. `types` is shortened (`RePermitWitnessTransferFrom`, `TokenPermissions`, `Order`, `Exchange`, `Input`, `Output`).

{% code title="config-response.json (excerpt)" %}
```json
{
  "domain": {
    "chainId": 137,
    "name": "RePermit",
    "verifyingContract": "0x7777777777777777777777777777777777777777",
    "version": "1"
  },
  "order": {
    "permitted": { "token": "0x0000000000000000000000000000000000000000", "amount": "0" },
    "spender": "0x3333333333333333333333333333333333333333",
    "nonce": "0",
    "deadline": "0",
    "witness": {
      "reactor": "0x3333333333333333333333333333333333333333",
      "executor": "0x4444444444444444444444444444444444444444",
      "exchange": { "adapter": "0x8888888888888888888888888888888888888888", "ref": "0x9999999999999999999999999999999999999999", "share": 0, "data": "0x" },
      "swapper": "0x0000000000000000000000000000000000000000",
      "nonce": "0", "start": "0", "deadline": "0", "chainid": 137,
      "exclusivity": 0, "epoch": 0, "slippage": 0, "freshness": 0,
      "input": { "token": "0x0000000000000000000000000000000000000000", "amount": "0", "maxAmount": "0" },
      "output": { "token": "0x0000000000000000000000000000000000000000", "limit": "0", "triggerLower": "0", "triggerUpper": "0", "recipient": "0x0000000000000000000000000000000000000000" }
    }
  },
  "partner": "external",
  "primaryType": "RePermitWitnessTransferFrom",
  "types": { /* RePermitWitnessTransferFrom, TokenPermissions, Order, Exchange, Input, Output */ }
}
```
{% endcode %}

Pass `domain`, `types` and `primaryType` to the wallet unchanged and keep `order.spender`, `witness.reactor`, `executor`, `exchange` and `exclusivity` as returned. Zeros are fields for your order values; `partner` is the resolved partner name.

## POST /orders/new

Creates an order from the exact EIP-712 `message` the wallet signed. New orders always enter as `"pending"`.

| Field | Required | Meaning |
| --- | --- | --- |
| `signature` | Yes | Complete 65 byte EIP-712 hex signature (not separate v, r, s). |
| `order` | Yes | The exact object used as `message` in `signTypedData`. Never rebuild or change it after signing. |
| `status` | Yes | Always `"pending"`. |

{% code title="create-order-flow.ts (excerpt)" %}
```ts
const body: SignedOrder = { signature, order, status: "pending" };
const response = await fetch("https://order-sink-v2.orbs.network/orders/new", {
  method: "POST",
  headers: {
    Accept: "application/json",
    "Content-Type": "application/json",
  },
  body: JSON.stringify(body),
});
const result = (await response.json().catch(() => ({}))) as CreateOrderResponse;
```
{% endcode %}

{% code title="order-types.ts (response type)" %}
```ts
export type CreateOrderResponse =
  | {
      success: true;
      signedOrder: OrderResponse;
    }
  | {
      success: false;
      message?: string;
      code?: string | number;
    };
```
{% endcode %}

Require HTTP success and `success: true`. Store `signedOrder.hash` (tracking) and `signedOrder.metadata.repermitDigest` (cancel). Acceptance means submitted, not filled; if the response is lost, check history before retrying.

## GET /orders

Returns all matching orders for one owner, chain and partner in a single request. Do not send `partner`, `page` or `limit`.

| Parameter | In | Required | Meaning |
| --- | --- | --- | --- |
| `swapper` | query | Yes | Order owner, equal to `order.witness.swapper`. |
| `chainId` | query | Yes | Chain the orders execute on. |
| `exchange` | query | Yes | Partner ID used at submission, such as `ginco` or `external`. Not an adapter address. |

{% code title="orders-request.sh" %}
```bash
curl --get 'https://order-sink-v2.orbs.network/orders' \
  --data-urlencode 'swapper=0x5555555555555555555555555555555555555555' \
  --data-urlencode 'chainId=137' \
  --data-urlencode 'exchange=external'
```
{% endcode %}

{% code title="orders-response.json (excerpt)" %}
```json
{
  "orders": [
    {
      "hash": "0xaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "metadata": {
        "chunks": [],
        "expectedChunks": 10,
        "lastPriceCheck": "2026-08-23T09:00:00.000Z",
        "nextEligibleTime": "2026-08-23T10:00:00.000Z",
        "status": "pending",
        "description": "TWAP market order",
        "displayOnlyInputTokenPriceUSD": "2500000000000000000000",
        "repermitDigest": "0xcccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"
      },
      "order": { /* the signed RePermit order, unchanged */ },
      "signature": "0xbbbb...cccc1b",
      "timestamp": "2026-08-23T09:00:00.000Z"
    }
  ],
  "page": 1,
  "limit": 50,
  "total": 1,
  "totalPages": 1
}
```
{% endcode %}

`metadata.status` values: `"pending"` and `"eligible"` are open, `"completed"` is filled. A cancelled order may show `metadata.description` `"cancelled by contract"` once the onchain cancel is indexed. `displayOnlyInputTokenPriceUSD` is an 18 decimal fixed point integer for display only, never for execution math.

## Cancel an order (onchain)

Cancel is not an Order Sink request: the owner (`order.witness.swapper`) sends `cancel(bytes32[] digests)` to RePermit at `domain.verifyingContract` with `metadata.repermitDigest` (not the Order Sink `hash`). It needs gas.

{% code title="cancel-order.ts (excerpt)" %}
```ts
const cancelAbi = parseAbi(["function cancel(bytes32[] digests)"]);

const hash = await walletClient.writeContract({
  address: permitDataResponse.domain.verifyingContract,
  abi: cancelAbi,
  functionName: "cancel",
  args: [[order.metadata.repermitDigest]],
  account,
  chain: walletClient.chain,
});
const receipt = await publicClient.waitForTransactionReceipt({ hash });
```
{% endcode %}

After the receipt, refetch `GET /orders` until it shows cancelled. Past fills are not reversed. Rate limits are not published (ask the Orbs team through [Get help](../help.md)); recovery steps are on [Errors and recovery](../errors.md).
