---
description: "The Orbs Swap Aggregator gives your users best price swaps from many liquidity sources, while your own DEX route stays available as the fallback."
---

# Swap Aggregator

The Swap Aggregator (formerly Liquidity Hub) is the swap part of Orbs dSPOT. It lets a user exchange one token for another on the same chain from a current quote, sourced from onchain and offchain liquidity providers called solvers.

It is built to sit next to the router you already have. Your app asks for both quotes, picks the route with the higher protected minimum output, and keeps your own route whenever the Swap Aggregator has no usable quote or does not improve it. So it can only add better prices, never take a trade away.

## When to use it

- **You run a DEX** and want better prices on swaps without moving liquidity or replacing your router.
- **You build a wallet or app** and need swaps from a current quote, with your own interface and wallet flow.
- **The user wants to trade now.** For trades that wait for a price or run over time, use [limit orders](limit-orders.md), [TWAP and DCA](twap.md) or [stop loss and take profit](stop-loss-take-profit.md).

## Example user journey

A user wants to exchange 100 USDC for WETH. Your app requests a Swap Aggregator quote and, if you have one, your own DEX quote for the same inputs. It compares their protected minimum outputs, shows the selected route for review, and asks the user to authorize the swap. Success is shown only after the swap is confirmed onchain.

## How it works

1. **Quote.** Request a quote during your normal quote cycle, with the same pair, amount, account, chain and slippage as your own route. Compare the protected minimums in output token base units, never the formatted display amounts.
2. **Sign.** If the Swap Aggregator wins, wrap native input if needed, approve the input token, then have the user sign the quote's EIP-712 payload unchanged. The signature itself costs no gas.
3. **Fill.** Submit the signed swap once and track it until it settles onchain. Never start your DEX fallback while an accepted swap is still unresolved.

With the current TypeScript SDK, each swap is signed as one limit trade with a three minute lifetime. The quote's protected minimum becomes the signed `witness.output.limit` unchanged, and the reviewed slippage percentage becomes the signed `witness.slippage` in basis points (`0.5` percent becomes `50` bps, `2.345` percent rounds to `235`), so the contract will not settle below what the user reviewed. Sign the prepared payload unchanged and never apply slippage to the minimum again.

<figure><img src="../.gitbook/assets/swap-flow.svg" alt="Your app calls getQuote, compares it with its own route, wraps and approves if needed, calls prepareSwap, has the wallet sign the typed data, calls submitSwap and polls getOrder until the order is completed."><figcaption><p>Swap flow with the @orbs-network/spot-ui TypeScript SDK.</p></figcaption></figure>

## Integration options

- **TypeScript SDK:** `@orbs-network/spot-ui`, framework neutral, for any JavaScript or TypeScript app. React apps can import the same client from `@orbs-network/spot-react` with no provider. See [Swap Aggregator TypeScript SDK](swap-aggregator/typescript-sdk.md).
- **API only:** HTTP requests, signing and status polling owned by your app. See [Swap Aggregator API only](swap-aggregator/api.md).

The old `@orbs-network/liquidity-hub-sdk` package is deprecated and npm points to `@orbs-network/spot-ui`. A quote as a route candidate looks like this (adapted from the SDK's router example):

{% code title="spot-route.ts" %}
```ts
import { createClient, Partners } from "@orbs-network/spot-ui";

const client = await createClient(Partners.External, chainId);

const quote = await client.getQuote({
  inToken,                 // wrapped ERC-20 address for a native selection
  outToken,
  inAmount,                // integer base units
  user: account,
  slippage: 0.5,           // percent: 0.5 = 0.5%
  signal: quoteController.signal,
});

const spotWins = BigInt(quote.minimumAmountOut) > BigInt(dexMinimumOutputRaw);
```
{% endcode %}

## Supported chains

Swap Aggregator chain coverage is confirmed per partner during onboarding. The list published in September 2026 is out of date, so it is not repeated here. Before enabling a chain, provide its wrapped native token address and wallet and RPC support, and check that the client initializes for your partner on that chain. A supported chain does not guarantee a quote for every pair or amount.

## Fees

The Swap docs set no universal fee percentage: confirm the terms for your partner with Orbs before showing a fixed rate. Terms are set per partner during onboarding. Contact the Orbs team through [Get help](../help.md). Use the executable amounts in the quote as they are, and show wrapping and approval gas separately; see [Fees and rev share](../concepts/fees.md).

## Integrate

- [React SDK](integrate/react-sdk.md): `@orbs-network/spot-react` re-exports the same swap client; no provider needed for swaps.
- [TypeScript SDK](swap-aggregator/typescript-sdk.md): Quote, compare routes, prepare, sign and submit with `@orbs-network/spot-ui`.
- [API only](swap-aggregator/api.md): Own the HTTP quote, submission and status polling yourself.
