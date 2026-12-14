---
description: "@orbs-network/spot-ui is the framework neutral TypeScript SDK for Orbs dSPOT orders. It calculates the order form, prepares the EIP-712 payload, submits the signed order, and fetches and cancels orders, while your app keeps its own UI and wallet."
---

# TypeScript SDK

Despite its name, `@orbs-network/spot-ui` renders no UI and needs no React. It works with Vue, Angular, Svelte, vanilla TypeScript and server side TypeScript. The SDK prepares and submits protocol data; your app owns the form, current market data, wallet transactions and polling.

The goal of this page: create one order, find it in history, track its fills and cancel it while it is open. An accepted order may execute later, so creation is not a fill. For a React app, the [React SDK](react-sdk.md) wraps this SDK in a provider and hooks.

## Before you start

- **Wallet and chain:** a connected account, wallet provider and RPC client on the same chain.
- **Tokens:** input and output addresses and decimals, plus the chain's wrapped native token.
- **Market data:** the raw input token balance, gas balance, a current quote for the full input amount, and token USD prices.
- **Partner:** your existing DEX partner enum, or `Partners.External` (`"external"`). See [Partner config and fees](partner-config.md).

Pass a finite **positive** `minTradeSizeUsd` to `calculateOrder()`, set by your app's minimum trade policy (for example `10`, `25` or `50`); there is no SDK default. It is the minimum USD amount per individual trade; for TWAP it applies to each smaller trade, not the total.

The [Spot App](https://swap.orbs.network/dev?tab=twap) uses this SDK; its source is in [orbs-network/orbs-spot](https://github.com/orbs-network/orbs-spot).

## Install and create a client

{% tabs %}
{% tab title="npm" %}

```bash
npm install @orbs-network/spot-ui@2.2.6
```

{% endtab %}
{% tab title="pnpm" %}

```bash
pnpm add @orbs-network/spot-ui@2.2.6
```

{% endtab %}
{% tab title="yarn" %}

```bash
yarn add @orbs-network/spot-ui@2.2.6
```

{% endtab %}
{% endtabs %}

This page documents `@orbs-network/spot-ui` 2.2.6. Pin a concrete version rather than upgrading blindly, import only from the package root (never from `dist/*` or internal paths) and do not mix lockfiles.

`createClient(partner, chainId, options?)` loads and validates the order-sink `/config` response for that partner and chain, and returns a client bound to both. Each call returns a new client, while validated configuration and in flight requests are shared through a bounded 60 second cache, a failed initialization can be retried, and `options` accepts `apiUrl` and `disableAnalytics`. Cache clients in your data layer and create a new one when the wallet chain changes.

{% code title="client.ts" %}
```typescript
import { createClient, Partners } from "@orbs-network/spot-ui";

// Use Partners.External, or the partner provided by the Orbs team.
const client = await createClient(Partners.External, chain.id);
```
{% endcode %}

| Member | What it represents |
| --- | --- |
| `client.partner`, `client.chainId` | The partner and EVM chain this client is bound to. |
| `client.rePermitData` | The validated RePermit configuration: EIP-712 domain and types, base order and protocol addresses. Read only. |
| `client.spenderAddress` | The RePermit verifying contract. Use it for ERC-20 allowance and approval; it is also the v2 cancel contract. |
| `client.exchangeAddress` | The configured exchange adapter used for execution. Not a history query parameter. |
| `client.prepareOrder(params)` | Turns a submittable form into the exact protocol order, signing request, approval request and fresh timestamps. No wallet or network call. |
| `client.submitOrder(prepared.order, signature, options?)` | Submits the signed order once and resolves with the accepted `Order`. |
| `client.getOrder({ orderId, signal })` | Reads one v2 order once, for example to check fills. |
| `client.getOrders({ account, ...options })` | Loads normalized history for this partner and chain as `{ orders, legacyLoaded }`. Omit `account` for all wallets. Options: `signal`, `getv1orders` and `legacyOrders` (both default `true`); `page` and `limit` apply only to legacy TWAP history. |
| `client.getQuote(params)` | One Spot quote for exactly one raw `inAmount` or `outAmount`, for this client's partner and chain. |
| `client.prepareSwap({ quote, account, signal })` | Prepares a reviewed swap; see the [Swap Aggregator TypeScript SDK](../swap-aggregator/typescript-sdk.md). |
| `client.getCancelOrderRequest(order)` | Builds the v1 or v2 cancel contract address, ABI and arguments for your wallet to send. |

## Calculate the order form

`calculateOrder()` is the single public calculation entry point. It is synchronous and time independent: derive it from the current form and market inputs, and store only the editable inputs, never the result.

{% code title="calculate-order.ts" %}
```typescript
import { calculateOrder, type CalculateOrderFormParams, type CalculatedOrderForm } from "@orbs-network/spot-ui";

export function getCalculatedOrderForm(params: CalculateOrderFormParams): CalculatedOrderForm {
  return calculateOrder({
    orderType: params.orderType, // OrderType.TWAP, LIMIT, STOP_LOSS or TAKE_PROFIT
    inputTokenDecimals: params.inputTokenDecimals,
    outputTokenDecimals: params.outputTokenDecimals,
    quotedOutputAmountRaw: params.quotedOutputAmountRaw, // undefined while loading or stale
    inputAmountUsd: params.inputAmountUsd, // optional USD total from the quote
    inputTokenUsdPrice: params.inputTokenUsdPrice,
    outputTokenUsdPrice: params.outputTokenUsdPrice,
    minTradeSizeUsd: params.minTradeSizeUsd, // finite positive, set by your host policy
    priceProtectionPercent: params.priceProtectionPercent, // 3 means 3%
    displayFeePercent: params.displayFeePercent, // display only
    inputBalanceRaw: params.inputBalanceRaw,
    // inputAmountUi, isMarketOrder (ignored for LIMIT), tradeCount, tradeInterval,
    // orderDuration, limitPriceUi/Percent, triggerPriceUi/Percent, isPriceInverted
    userInput: params.userInput,
  });
}
```
{% endcode %}

What the inputs mean:

- `quotedOutputAmountRaw` is the current quote, in output token base units, for the complete `userInput.inputAmountUi`. As soon as the amount or pair changes, omit it until the new quote arrives.
- `orderType` takes the `OrderType` enum: `TWAP`, `LIMIT`, `STOP_LOSS` or `TAKE_PROFIT`. Swaps do not use the calculator.
- `inputAmountUsd` (the quote's USD total) or `inputTokenUsdPrice` must be positive for the form to become ready.
- `priceProtectionPercent` is in percent: `3` means 3% (300 basis points). It is separate from your swap slippage setting.
- `userInput.tradeInterval` and `userInput.orderDuration` are `{ value, unit: TimeUnit }`. `userInput.tradeCount` is the explicit number of TWAP fills.
- `limitPriceUi` and `triggerPriceUi` are prices in the current display direction; the matching `*Percent` fields apply when no explicit price was entered.

### Validate the form

Show `form.errors.primary` and the field errors, and enable confirmation only when `form.canSubmit` is true. `form.isReady` alone is not enough: it only means the required inputs exist. When it is false, `form.notReadyReason` names the missing input (`empty-input`, `awaiting-quote`, `missing-usd-value` or `missing-token-metadata`).

The result holds `orderType`, `inputAmount`, `outputAmount`, `marketPrice`, `trades`, `schedule`, `triggerPrice`, `limitPrice`, `minOutputAmountTotal`, `tradePrice`, `fees` (display only), `values` (raw execution values used by `prepareOrder()`) and `errors`. Amounts are `{ raw, ui, usd }` strings: use `.raw` for wallet and protocol calls, `.ui` for editable values. Use `invertPriceInput()` when the user flips the price direction.

## Prepare and submit an order

Treat one click as one immutable attempt. The SDK takes no wallet adapter: your app wraps native input, approves `client.spenderAddress` if needed and confirms each receipt, then prepares late so the signed start, deadline and nonce stay fresh.

{% code title="submit-advanced-order.ts" %}
```typescript
import { createClient, Partners, type CalculatedOrderForm, type Token } from "@orbs-network/spot-ui";

export async function submitAdvancedOrder({ account, form, inputToken, outputToken, wrappedNativeToken, inputIsNative }: SubmitAdvancedOrderParams) {
  const client = await createClient(Partners.External, chain.id);
  if (!form.canSubmit) throw new Error("Order form is not ready");

  const amount = form.inputAmount.raw;
  // Your app knows whether the selected input is native; orders use the wrapped ERC-20.
  const tokenAddress = (inputIsNative ? wrappedNativeToken : inputToken).address as Address;

  if (inputIsNative) await wrapNativeToken(account, tokenAddress, amount);
  await approveTokenIfNeeded(account, tokenAddress, client.spenderAddress, amount);

  // Prepare late so the signed start, deadline, and nonce remain fresh.
  const prepared = client.prepareOrder({
    form,
    account,
    inputTokenAddress: tokenAddress,
    outputTokenAddress: outputToken.address,
  });

  const { signerAddress, typedData } = prepared.signingRequest;
  const signature = await walletClient.signTypedData({ ...typedData, account: signerAddress });

  return client.submitOrder(prepared.order, signature);
}
```
{% endcode %}

- `wrapNativeToken` calls `deposit()` on the wrapped native token. `approveTokenIfNeeded` (below) sends `approve` only when allowance is short, waits for a successful receipt, then rereads allowance up to three times to cover RPC lag. `chain`, `publicClient` and `walletClient` are Viem clients created once at module scope from the wallet's active chain.

{% code title="submit-advanced-order.ts" %}
```typescript
async function approveTokenIfNeeded(account: Address, tokenAddress: Address, spenderAddress: Address, amount: string): Promise<void> {
  if (await hasAllowance(account, tokenAddress, spenderAddress, amount)) return;

  const hash = await walletClient.writeContract({
    address: tokenAddress,
    abi: erc20Abi,
    functionName: "approve",
    args: [spenderAddress, BigInt(amount)],
    account,
    chain: walletClient.chain,
  });
  await waitForSuccessfulReceipt(hash);

  for (let attempt = 0; attempt < 3; attempt += 1) {
    if (await hasAllowance(account, tokenAddress, spenderAddress, amount)) return;
    await new Promise((resolve) => setTimeout(resolve, 3_000));
  }
  throw new Error("Confirmed approval was not observed by the RPC");
}

async function waitForSuccessfulReceipt(hash: Hash): Promise<void> {
  const receipt = await publicClient.waitForTransactionReceipt({ hash });
  if (receipt.status !== "success") throw new Error("Wallet transaction reverted");
}
```
{% endcode %}

- `prepareOrder()` rejects a form with `canSubmit === false` and returns `order`, `signingRequest`, `approvalRequest`, `form` and `values`. It makes no wallet call: your wallet signs `signingRequest.typedData` with `signingRequest.signerAddress`.
- Submit `prepared.order` (a `RePermitOrder`), not the whole prepared wrapper. `submitOrder()` resolves when the service accepts the order, not when it fills: read `client.getOrder({ orderId: accepted.id })` to check fills.
- Return the wallet's original `0x` signature. Do not split it into `{ v, r, s }` or retry an ambiguous submission automatically: check recent history first.

Before signing, you can paste `prepared.signingRequest.typedData` into the [EIP-712 Order Preview](https://playground.orbs.network/developers/eip712) to check amounts and conditions. It does not sign or submit.

## Fetch and cancel orders

Use the same partner and chain for submission, history and cancellation. `client.getOrders({ account })` reads one wallet's history; omit `account` to read across wallets for the client's chain and partner. The client sends the chain and `exchange` (your partner ID) itself, and v2 history returns all orders in one request. `page` and `limit` apply only to legacy TWAP history; `legacyOrders` and `getv1orders` default to `true`. The result is `{ orders, legacyLoaded }`.

{% code title="orders.ts" %}
```typescript
import { createClient, Partners, type Order } from "@orbs-network/spot-ui";

export async function fetchOrders(account: Address, signal?: AbortSignal) {
  const client = await createClient(Partners.External, chain.id);
  const { orders } = await client.getOrders({ account, signal });
  return orders;
}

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

Use `historyKey` as the UI and cache key, because legacy numeric IDs can repeat across deployments; keep `order.id` for display and cancellation. History values are raw integer strings. The helpers `getOrderFillDelayMillis`, `getOrderExecutionRate`, `getOrderLimitPriceRate` and `getTriggerPriceRate` normalize display data. More on statuses and partial fills: [Order history and cancel](order-history.md).

## Upgrading from 2.1.x

The old docs site, which forwards here, and many partner apps still use the 2.1.x names. Rename them as follows; the flow itself (calculate, prepare, sign, submit) is unchanged.

| spot-ui 2.1.x | spot-ui 2.2.4 and later |
| --- | --- |
| `calculateOrderForm(params)` | `calculateOrder(params)` (old name kept as a deprecated alias) |
| `Module` enum, `module` field | `OrderType` enum, `orderType` field |
| `OrderType` (detailed history modes) | `OrderVariant`; forms expose `form.values.orderVariant` |
| `prepareOrder({ swapperAddress, ... })` | `prepareOrder({ account, ... })` |
| `client.getAccountOrders(params)` returning `Order[]` | `client.getOrders(params)` returning `{ orders, legacyLoaded }` |
| `ClientGetAccountOrdersParams` | `ClientGetOrdersParams` |
| `getPartnerChains(partner)` | Not exported; `createClient(partner, chainId)` validates the pair |
| `isNativeAddress(address)` | Not exported from the root; your app decides from its token metadata |
| `AllowanceRequest` | Moved to `@orbs-network/spot-react` (React wallet adapter only) |

## Coding agent skill

The package ships a version matched skill at `node_modules/@orbs-network/spot-ui/dist/integration-skills/spot-advanced-orders-integration/SKILL.md`. Check that its adjacent `manifest.json` `sdkVersion` matches the installed package. For an older release without the bundle, use the [repository skill](https://github.com/orbs-network/spot-ui/tree/master/skills/spot-advanced-orders-integration) from a matching release. Swaps use `spot-swap-integration` instead. See [Agent skill](../../ai/skill.md).

## Checklist

- Use the partner enum supplied by Orbs, otherwise `Partners.External`. Initialize with `createClient(partner, chainId)`; it validates the partner and chain configuration and rejects an unsupported pair.
- Derive one `CalculatedOrderForm` from current inputs; never mirror it into editable state.
- Supply a current raw quote for the complete input amount and omit stale data.
- Read allowance before any wrap prompt, wrap before approval for native input, approve `client.spenderAddress` with exact raw amounts, and confirm every wallet write.
- Prepare immediately before signing, then submit the same prepared order with the unchanged signature once.
- Key history by `order.historyKey`.

### Acceptance run

1. Initialize `createClient(partner, chainId)` with the real connected chain, not the example chain.
2. Feed real token metadata, prices, quote and account state, and wait for `form.canSubmit`.
3. Connect `submitAdvancedOrder()` to one guarded confirm handler. Check approval to `client.spenderAddress`, confirmed writes, late preparation, signing and submission.
4. Show "Order submitted" on acceptance, then fetch history and show fill progress separately.
5. Cancel through `getCancelOrderRequest(order)` and update the list from the refreshed result.
6. Test a stale quote, a rejected approval or signature, and a lost submission response: invalid forms never submit and an ambiguous submission triggers a history check, not a resubmit.

{% hint style="warning" %}
The live flow can execute trades and costs network fees. Run ERC-20, already approved and native input cases with a funded development wallet.
{% endhint %}
