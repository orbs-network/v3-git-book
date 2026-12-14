---
description: "On Orbs dPERPS, collateral enters the trading account through an onchain deposit contract call and leaves through a withdrawal request signed by the account wallet."
---

# Deposits and withdrawals

Deposits are onchain transactions, not REST calls: the funding wallet approves the collateral token and calls the assigned deposit contract. Withdrawals are signed REST requests that pay out to the account wallet after a cooldown.

{% hint style="warning" %}
With funded credentials, the deposit example sends real USDC on Arbitrum One. Use only the assigned chain, contract and an approved test amount, and confirm funding instructions with the Orbs team first through [Get help](../../help.md).
{% endhint %}

<figure><img src="../../.gitbook/assets/perps-deposits-withdrawals.svg" alt="Deposits approve the collateral token and call depositForAccount onchain, then poll until credited, while withdrawals are signed by the account wallet, posted to /api/v1/withdraw and paid to the account wallet after a cooldown."><figcaption><p>Deposits are onchain transactions; withdrawals are signed REST requests.</p></figcaption></figure>

## Two separate units

REST account amounts use six decimals on every chain; token transactions use the token's native decimals. Full scale table: [Connection](connection.md#numerical-encoding).

| Operation for 50 units | Six decimal collateral | Eighteen decimal collateral |
|---|---|---|
| ERC-20 approval or deposit transaction | `50000000` | `50000000000000000000` |
| Credited REST account amount | `"50000000"` | `"50000000"` |
| REST withdrawal request for a 50 unit payout | `"50000000"` | `"50000000"` |

Read `decimals()` on the configured token and compare it to onboarding values; never infer the scale from the chain name or `usdcAddress`.

## Deposit collateral

The funding wallet (which can differ from the account wallet) needs the collateral token and native gas on the assigned chain. Collateral is credited to `accountId`: the 20 byte account wallet address left padded to 32 bytes, not a hash and not the session key address.

{% code title="account-id.js" %}
```javascript
import { padHex } from 'viem';
const accountId = padHex(ACCOUNT_ADDRESS, { size: 32 });
```
{% endcode %}

1. Fetch and verify `/api/v1/config`.
2. Read ERC-20 `decimals()`, `balanceOf(fundingWallet)` and `allowance(fundingWallet, depositContract)`.
3. Convert the amount into token native units.
4. If allowance is too low, `approve(depositContract, amount)` and wait for a successful receipt (follow the token's rules for replacing a nonzero allowance).
5. Call `depositForAccount(accountId, amount)`, wait for a successful receipt and keep the hash.
6. Poll account and transaction history until the deposit is credited.

{% code title="Contract interfaces" %}
```solidity
// Collateral token
function decimals() external view returns (uint8);
function balanceOf(address owner) external view returns (uint256);
function allowance(address owner, address spender) external view returns (uint256);
function approve(address spender, uint256 amount) external returns (bool);

// Assigned deposit contract
function depositForAccount(bytes32 accountId, uint256 amount) external;
event PendingDeposit(bytes32 accountId, uint256 depositCounter, uint256 amount);
```
{% endcode %}

`PendingDeposit.amount` is in token native units. The event and receipt acknowledge the transaction; account credit is a separate step.

### Node deposit example

Uses `viem`, the environment values from [Connection](connection.md#global-deployment-on-arbitrum-one), plus `FUNDING_PRIVATE_KEY` and `ACCOUNT_ADDRESS`.

{% code title="deposit.js (checks)" %}
```javascript
import {
  createPublicClient, createWalletClient, http,
  parseAbi, parseUnits, padHex,
} from 'viem';
import { privateKeyToAccount } from 'viem/accounts';

const payer = privateKeyToAccount(process.env.FUNDING_PRIVATE_KEY);
const rpc = createPublicClient({ transport: http(process.env.RPC_URL) });
const wallet = createWalletClient({ account: payer, transport: http(process.env.RPC_URL) });
const token = process.env.COLLATERAL_TOKEN;
const contract = process.env.DEPOSIT_CONTRACT;
const accountId = padHex(process.env.ACCOUNT_ADDRESS, { size: 32 });
const tokenAbi = parseAbi([
  'function decimals() view returns (uint8)',
  'function balanceOf(address) view returns (uint256)',
  'function allowance(address,address) view returns (uint256)',
  'function approve(address,uint256) returns (bool)',
]);
const depositAbi = parseAbi([
  'function depositForAccount(bytes32 accountId,uint256 amount)',
]);

if (await rpc.getChainId() !== Number(process.env.CHAIN_ID)) {
  throw new Error('RPC chain does not match the assigned chain');
}
```
{% endcode %}

{% code title="deposit.js (approve and deposit)" %}
```javascript
const decimals = await rpc.readContract({ address: token, abi: tokenAbi, functionName: 'decimals' });
if (decimals !== Number(process.env.COLLATERAL_DECIMALS)) {
  throw new Error('Collateral decimals differ from onboarding values');
}
const amount = parseUnits('50', decimals);
const balance = await rpc.readContract({
  address: token, abi: tokenAbi, functionName: 'balanceOf', args: [payer.address],
});
if (balance < amount) throw new Error('Insufficient collateral token balance');
const allowance = await rpc.readContract({
  address: token, abi: tokenAbi, functionName: 'allowance', args: [payer.address, contract],
});
if (allowance < amount) {
  const hash = await wallet.writeContract({
    chain: null, address: token, abi: tokenAbi,
    functionName: 'approve', args: [contract, amount],
  });
  const receipt = await rpc.waitForTransactionReceipt({ hash });
  if (receipt.status !== 'success') throw new Error('Approval reverted');
}
const hash = await wallet.writeContract({
  chain: null, address: contract, abi: depositAbi,
  functionName: 'depositForAccount', args: [accountId, amount],
});
// Persist hash before waiting; a timeout must not cause a second deposit.
const receipt = await rpc.waitForTransactionReceipt({ hash });
if (receipt.status !== 'success') throw new Error('Deposit reverted');
// Next: observe account credit through REST, not just the transaction receipt.
```
{% endcode %}

## Confirm account credit

Read both endpoints:

{% code title="Reads" %}
```text
GET /api/v1/user/{address}
GET /api/v1/user/{address}/transactions?limit=20&offset=0
```
{% endcode %}

A credited deposit appears as a `DEPOSIT` transaction and in account balances; check `availableBalance` before trading. A balance change alone cannot identify a deposit, since trades, fees and funding move balances too. Keep the receipt, compare account and history, and run the first funding test on its own.

If a deposit times out, inspect the same hash before sending anything else. No credit right after mining is not a failure.

## Request a withdrawal

A withdrawal is a signed REST request paid to the account wallet itself: no arbitrary recipient field and no partner release call.

1. Read the account's current `availableBalance`.
2. Pick a payout amount and allow for the fee.
3. Sign the `Withdrawal` type with the account wallet, with `recipient = user`.
4. Submit `POST /api/v1/withdraw`.
5. Save the request ID and the returned withdrawal ID.
6. Poll the account's `pendingWithdrawals` and the transaction's `withdrawal` lifecycle.
7. After release confirmation, verify the token transfer to the account wallet.

Submit one withdrawal at a time per account and reconcile it before the next. A fresh timestamp changes the signed intent.

**Current payout rules** (six decimal units, this API version; confirm terms during onboarding): minimum payout 2 units (`2000000`), maximum per request 10,000 units (`10000000000`), fee 1 unit (`1000000`) on top of a positive payout, so a 10 unit payout (`amount="10000000"`) debits 11 units. Withdrawal fees are separate from trading fee tiers. For historical accounting use the recorded `amount` and `fee`, not these values.

| Field | Type | Meaning |
|---|---|---|
| `requestId` | string | Your unique request correlation ID |
| `user` | address string | Account wallet |
| `amount` | integer string | Requested payout at `1e6`, excluding fee |
| `isMax` | boolean | Explicit maximum withdrawal intent; include it in the signature |
| `timestamp` | number | Fresh Unix milliseconds |
| `signature` | hex string | Account wallet signature over `Withdrawal` |

Using the `sign` helper from [Signing](signing.md#server-side-signing-example):

{% code title="withdraw.js" %}
```javascript
const timestamp = Date.now();
const amount = 10_000_000n;
const isMax = false;
const signature = await sign(accountWallet, 'Withdrawal', {
  user, recipient: user, amount, isMax, timestamp: BigInt(timestamp),
});
const body = {
  requestId: randomUUID(), user, amount: amount.toString(),
  isMax, timestamp, signature,
};
// Persist body, then submit with api('/api/v1/withdraw', 'POST', body).
```
{% endcode %}

A typical success is HTTP `201`:

{% code title="Response" %}
```json
{
  "withdrawalId": "EXAMPLE_WITHDRAWAL_ID",
  "user": "0x1111111111111111111111111111111111111111",
  "amount": "10000000",
  "timestamp": 1800000000000,
  "status": "PENDING"
}
```
{% endcode %}

`PENDING` means accepted, not transferred.

## Maximum withdrawals and small balances

`isMax=true` does not compute an amount for you. Compute the explicit payout from the latest available balance, sign it and send it:

{% code title="max-withdrawal.js" %}
```javascript
const available = BigInt(account.availableBalance);
if (available <= 0n) throw new Error('No available balance');
const fee = 1_000_000n;
const perRequestCap = 10_000_000_000n;
const feeAwarePayout = available > fee ? available - fee : 0n;
const payout = feeAwarePayout > perRequestCap ? perRequestCap : feeAwarePayout;
// Sign Withdrawal with amount: payout, isMax: true.
```
{% endcode %}

- A payout below the 2 unit minimum is allowed when it is the exact fee aware maximum: 2 available units give a 1 unit payout plus 1 unit fee with `isMax=true`.
- With a positive balance of at most 1 unit, `amount="0"` and `isMax=true` drain it as a fee only request, sending no tokens. Success can return `status="EXECUTED"` with an empty withdrawal ID; history reports `FEE_ONLY` with the actual fee.
- The balance can change before signing, so a stale calculation may be rejected. Refresh and resolve the original outcome before a new intent.

## Track cooldown and final payout

`GET /api/v1/user/{address}` lists pending entries such as:

{% code title="pendingWithdrawals entry" %}
```json
{
  "withdrawalId": "EXAMPLE_WITHDRAWAL_ID",
  "recipient": "0x1111111111111111111111111111111111111111",
  "amount": "10000000",
  "requestedAt": 1800000000000,
  "availableAt": 1800043200000
}
```
{% endcode %}

`availableAt` (milliseconds) is when the request becomes eligible for release, not a promised payout time; do not hardcode the interval.

In transaction history the `WITHDRAWAL` stays one row with top level `SUCCESS`, while nested `withdrawal.status` advances `REQUEST_ACCEPTED`, `RELEASE_ACCEPTED`, `ROLLUP_CONFIRMED` (also `RELEASE_FAILED`, `FEE_ONLY`, and `LINK_UNAVAILABLE`, which is not a confirmation). Full status and field reference: [Account and history](account.md#withdrawal-lifecycle).

- Count `amount + fee` once; a release has no second debit.
- With `accountingStatus="UNAVAILABLE"`, never treat a missing amount or fee as zero or substitute the current fee.
- Leaving `pendingWithdrawals` does not prove receipt: use the release confirmation and verify the token transfer. There is no fixed completion time.
