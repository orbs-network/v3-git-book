---
description: "Integrate Orbs dSPOT orders over plain HTTP with no Orbs package: fetch the partner config from Order Sink, build and sign the EIP-712 order, post it, then read history and cancel onchain."
---

# API only

Your app builds the order, asks the wallet for a signature, submits it to **Order Sink** (the HTTP service that accepts and tracks dSPOT orders) and sends cancel transactions onchain. The examples use TypeScript and Viem, but the HTTP contracts work from any stack.

Choose this path when an Orbs package cannot run in your environment, or you want to own HTTP and EIP-712 construction yourself. Otherwise the [TypeScript SDK](typescript-sdk.md) or [React SDK](react-sdk.md) does the strategy math and validation for you. Endpoint details are also in the [Order Sink API reference](../../api/order-sink.md).

## Endpoints

| Operation | Contract |
| --- | --- |
| Fetch config | `GET https://order-sink-v2.orbs.network/config?partner={partner}&chain={chainId}` with `Accept: application/json`. |
| Create order | `POST https://order-sink-v2.orbs.network/orders/new` with JSON `{ signature, order, status: "pending" }`. `order` must be the exact EIP-712 message that produced `signature`. |
| Fetch history | `GET https://order-sink-v2.orbs.network/orders?swapper={account}&chainId={chainId}&exchange={partner}`. Returns all matching v2 orders in one request. |
| Cancel | Onchain transaction `cancel([metadata.repermitDigest])` to `domain.verifyingContract`. Not an Order Sink request. |

Use your DEX partner ID, or `"external"` if you do not have one, for config and history alike. Never hardcode the RePermit, reactor, executor, exchange adapter or fee reference addresses: they come from the config response. See [Partner config and fees](partner-config.md).

## Fetch the config

Every create attempt starts with a fresh config for the partner and the user's selected chain (`137` below is only an example).

{% code title="config-request" %}
```bash
curl "https://order-sink-v2.orbs.network/config?partner=external&chain=137" \
  -H "Accept: application/json"
```
{% endcode %}

The response holds `domain` (`name` `"RePermit"`, `version`, `chainId`, `verifyingContract`), `types`, `primaryType` (`"RePermitWitnessTransferFrom"`), `partner` and a base `order` template. Keep it as `permitData` and reuse it for approval, building and signing.

- Pass `domain`, `types` and `primaryType` to the wallet unchanged.
- Preserve `order.spender`, `order.witness.reactor`, `executor`, `exchange` (`adapter`, `ref`, `share`, `data`) and `exclusivity`.
- Fill `order.permitted`, the nonces, timing, `input` and `output` with the user's values. Zero values in the template are unfilled fields.
- Reject the config if an address is missing, malformed or zero, if `spender` differs from `reactor`, or if the domain or witness chain ID differs from the connected chain. Zero is allowed for the optional referral address `ref`.

## Strategy recipes

All amounts are integer strings in token base units. Single fill strategies use `totalTrades = 1`, `witness.epoch = 0` and `witness.input.amount = witness.input.maxAmount = permitted.amount`.

| Strategy | Required field rules |
| --- | --- |
| TWAP | `totalTrades > 1`; `permitted.amount = srcAmountPerFill × totalTrades`, `input.amount = srcAmountPerFill`, `input.maxAmount = permitted.amount`, `epoch = fillDelaySeconds`. Require `0 < freshness < epoch` and `deadline >= start + epoch × (totalTrades - 1)`. Both triggers `"0"`; `output.limit` is the minimum per fill, or `"0"` for market. |
| Limit | One fill, `epoch = 0`. `output.limit` is the required minimum output; both triggers `"0"`. Eligible until `witness.deadline`. |
| Stop loss | One fill, `epoch = 0`. `triggerLower` is the lower trigger amount per fill, `triggerUpper = "0"`. `output.limit` is the post trigger minimum, or `"0"` for market. |
| Take profit | One fill, `epoch = 0`. `triggerUpper` is the upper trigger amount per fill, `triggerLower = "0"`. `output.limit` is the post trigger minimum, or `"0"` for market. |

For TWAP, compute `srcAmountPerFill = totalInputAmount / totalTrades` with integer division and sign `srcAmountPerFill × totalTrades`. Show the adjusted total before signing; the remainder stays in the wallet. Example: 1,000 USDC (6 decimals) over 3 fills is 333.333333 USDC per fill, 999.999999 USDC in total, and 0.000001 USDC left over.

Build the order close to signing time. The reference builder uses the current Unix time in milliseconds as one nonce for both `order.nonce` and `order.witness.nonce`.

### Build the form input

`OrderInput` is what your form calculates before calling `submitOrdersSinkOrder`. Source amounts use the input token's decimals; output limits and triggers use the destination token's decimals and describe **one fill**.

{% code title="order-types.ts" %}
```typescript
export type OrderInput = {
  inputToken: { address: Address };
  dstToken: Address;
  sourceIsNative: boolean;        // wrap first when true
  totalInputAmount: string;       // = srcAmountPerFill * totalTrades
  srcAmountPerFill: string;
  dstMinAmountPerFill: string;    // "0" for market execution
  deadlineMillis: number;         // absolute, e.g. Date.now() + 3600000
  fillDelayMillis: number;        // 0 for a single trade; whole seconds for TWAP
  totalTrades: number;            // 1 for a single order, >1 for TWAP
  slippageBps: number;            // 0 to 5000; 100 = 1%
  freshnessSeconds?: number;      // defaults to 60; < fill interval for TWAP
  triggerLower: string;           // stop loss output amount per fill, "0" when unused
  triggerUpper: string;           // take profit output amount per fill, "0" when unused
};
```
{% endcode %}

TWAP example: to spend 30 USDC in three trades of 10 USDC, pass `totalInputAmount: "30000000"`, `srcAmountPerFill: "10000000"`, `totalTrades: 3`, `fillDelayMillis: 60000` and `freshnessSeconds: 30`. Each trade must meet the $10 minimum. For a single limit, stop loss or take profit order, use `totalTrades: 1`, `fillDelayMillis: 0` and the same amount for `totalInputAmount` and `srcAmountPerFill`.

## Create the order

1. Fetch and validate the config. Validate token addresses, positive integer amounts, the exact total, schedule, freshness, slippage and triggers before any wallet action.
2. If the user picked the native coin, wrap it and use the wrapped ERC-20 address. Then approve `domain.verifyingContract` (RePermit, not `order.spender`) for `order.permitted.amount` when allowance is short. The reference uses an exact allowance.
3. Build the order from the template, sign it with `signTypedData` and keep the exact signed object.
4. `POST /orders/new` with `{ signature, order, status: "pending" }` and require both HTTP success and `success: true` in the body.

{% code title="create-order-flow.ts" %}
```typescript
async function submitOrder(order: PermitOrder, signature: Signature): Promise<OrderResponse> {
  const body: SignedOrder = { signature, order, status: "pending" };
  const response = await fetch("https://order-sink-v2.orbs.network/orders/new", {
    method: "POST",
    headers: { Accept: "application/json", "Content-Type": "application/json" },
    body: JSON.stringify(body),
  });
  const result = (await response.json().catch(() => ({}))) as CreateOrderResponse;

  if (!response.ok || !result.success) {
    const message = "message" in result ? result.message : undefined;
    throw new Error(message ?? response.statusText ?? "Order creation failed");
  }

  return result.signedOrder;
}
```
{% endcode %}

The signer must equal `order.witness.swapper`, and the active chain must match both the domain and witness chain IDs. Never recreate the domain, types, protocol contracts or exchange fields locally, and never change the order after signing.

### signTypedDataArgs fields

- `account`: the connected wallet that owns the order; must equal `message.witness.swapper`.
- `domain`: the server controlled EIP-712 domain from the config. Its `verifyingContract` is also the ERC-20 allowance spender.
- `types` and `primaryType`: from the config, passed to the wallet unchanged.
- `message`: the fully populated RePermit order. Sign it and submit the same object as `order`.

To check a payload, paste `domain`, `types`, `primaryType` and `message` as JSON into the [EIP-712 Order Preview](https://playground.orbs.network/developers/eip712) and select **Preview order**. It does not sign or submit.

### Created order fields

The response `signedOrder` contains `hash` (the Order Sink ID for tracking), `order`, `signature`, `timestamp`, `metadata.status` (initially `"pending"`) and `metadata.repermitDigest`. Store the digest: cancel needs it.

## Fetch and cancel orders

Send `swapper` (the order owner, `order.witness.swapper`), `chainId` and `exchange` (your partner ID, such as `ginco` or `external`, not an adapter address). Do not send `partner`, `page` or `limit`.

{% code title="history-request" %}
```bash
curl --get 'https://order-sink-v2.orbs.network/orders' \
  --header 'Accept: application/json' \
  --data-urlencode 'swapper=0x5555555555555555555555555555555555555555' \
  --data-urlencode 'chainId=137' \
  --data-urlencode 'exchange=external'
```
{% endcode %}

Each order carries `hash`, `order`, `signature`, `timestamp` and `metadata` with `status` (`"pending"` and `"eligible"` are open, `"completed"` is filled), `description`, `expectedChunks`, `chunks`, `lastPriceCheck`, `nextEligibleTime`, `repermitDigest` and `displayOnlyInputTokenPriceUSD` (an 18 decimal fixed point display value, never for execution math).

To cancel, the wallet that signed the order sends `cancel(bytes32[] digests)` to the RePermit contract from the config (`domain.verifyingContract`), with `[order.metadata.repermitDigest]`. Use the digest, not the Order Sink `hash`. Wait for the receipt, then refetch history until it reflects the cancel (the description may read `"cancelled by contract"`). The full flow is on [Order history and cancel](order-history.md).

## Acceptance run

1. Resolve the partner and chain config and validate amounts, schedule, limits and triggers with real token metadata.
2. Call `submitOrdersSinkOrder({ orderInput, wTokenAddress })` from one guarded confirm handler. With low allowance, approval must confirm before the signing prompt; with native input, wrapping comes first.
3. Require HTTP and API success, keep `signedOrder`, show "Order submitted", then match its `hash` in history. Acceptance is not a fill.
4. Cancel an open order with `metadata.repermitDigest`, confirm the receipt and refresh until history updates.
5. Reject signing and simulate a lost create response: the first never submits, the second checks history before another attempt.
6. Test a wrong chain or zero address config, a mismatched chunk total and freshness equal to or above the TWAP epoch. All must fail before any wallet transaction or signature.

{% hint style="warning" %}
Run live tests with a funded development wallet and a strategy you understand: execution can spend funds before you cancel, and a successful cancel does not reverse earlier fills.
{% endhint %}
