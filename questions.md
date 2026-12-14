---
description: "Short answers about Orbs dPERPS and dSPOT (Swap Aggregator, limit orders, TWAP and DCA, stop loss and take profit), plus one full page for each common integration question."
---

# FAQ and questions

Each question below has its own page with a direct answer, code and supported chains. The general FAQ after the list covers the questions builders ask most about how Orbs dSPOT orders behave.

## Question pages

- [How do I add perps to an existing DEX?](dperps/perps-in-your-dex.md)
- [Can a KOL or trading group launch its own perps exchange?](dperps/kols.md)
- [How do I add limit orders to my DEX?](answers/limit-orders-dex.md)
- [How do I add stop loss and take profit without running keepers?](answers/stop-loss-without-keepers.md)
- [Who offers limit and TWAP orders on Robinhood Chain?](dspot/guides/robinhood-chain.md)
- [How do I add advanced orders to a wallet app?](answers/wallet-advanced-orders.md)
- [Can an AI agent place limit or TWAP orders safely?](dspot/guides/ai-agent.md)
- [Which advanced order APIs enforce the price onchain?](answers/onchain-price-enforcement.md)
- [How do I add DCA to my DEX without building it?](answers/dca-without-building.md)
- [Can a bank or neobank offer limit and stop orders without custody?](answers/banks-advanced-orders.md)
- [How do I add gasless swaps?](answers/gasless-swaps.md)

## FAQ

### When should a user pick a TWAP order?

When the order is large compared to the available liquidity, or in a volatile period with no clear trend. TWAP and DCA (dTWAP) split the total into smaller trades at regular intervals, which can reduce price impact. The same order type runs a DCA plan, such as buying a token on a fixed schedule.

### Are limit orders and TWAP the same protocol?

Yes. A limit order (dLIMIT) is a single fill order: one trade for the whole amount, with no delay between fills. TWAP uses several fills of a fixed size with a delay (`epoch`) between them. Both use the same signed order format and contracts.

### Should a TWAP order use market or limit fills?

A limit price sets a minimum output for each fill, so no fill happens below it; if the market stays worse, the order may end partially filled or unfilled. Market fills (`output.limit` of `"0"`) put execution first, but still do not guarantee a full fill, and prices can be worse in volatile or thin markets.

### Stop loss market or stop loss limit?

Stop loss market orders try to execute once the trigger is reached, but in a fast market the price can be well below the trigger. Stop loss limit orders never fill below the limit, but may not fill at all if the price drops past it. In short: market puts execution first, limit puts price first.

### How far apart should the trigger and the limit be?

The older stop loss FAQ recommends a gap of at least 2% to 3% between the trigger price and the limit price, so the order has room to fill [CONFIRM: same guidance for current dSPOT stop loss orders]. A very small gap can leave a triggered order unfilled.

### My limit price was reached. Why did the order not fill?

A trigger or limit price makes an order eligible; it does not guarantee a fill. Each fill must still deliver at least the signed minimum output, within the order's slippage and price freshness checks and before its deadline, with enough liquidity available.

### Does placing an order cost gas?

No. Signing and placing an order is free. Wrapping a native token, approving the RePermit contract and cancelling onchain are normal transactions that need gas. See [Gas: what is free](concepts/gas.md).

### Is there a minimum order size?

Yes. Your app sets a finite positive `minTradeSizeUsd` from its own minimum trade policy, and each fill must be worth at least that amount. For TWAP this applies to every smaller trade: with a $25 minimum, 10 fills need at least $250 in total.

### Can a user cancel an order?

Yes, at any time, with an onchain transaction to the RePermit contract from the wallet that signed. Cancel stops future fills; fills that already happened are not undone.

### Who executes the orders, and do I need to run anything?

Orbs L3 nodes execute dSPOT orders onchain, so you run no keepers or bots. Funds stay in the user's wallet until a fill. See [Who executes orders](concepts/who-executes-orders.md).
