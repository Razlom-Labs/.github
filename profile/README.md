![RAZLOM — Break it before the market does. Financial regression tests for Robinhood Chain.](https://raw.githubusercontent.com/Razlom-Labs/.github/main/profile/assets/impact.png)

**Razlom Labs builds open-source regression tests for financial applications on Robinhood Chain.** We turn market events into small, repeatable checks for wallet balances, lending decisions and automated orders.

**[RAZLOM on npm](https://www.npmjs.com/package/razlom)** · [Source](https://github.com/Razlom-Labs/razlom) · [Website](https://razlomlabs.com/) · [Write an adapter](https://github.com/Razlom-Labs/razlom#application-and-sdk) · [Propose a scenario](https://github.com/Razlom-Labs/razlom/issues/new?template=scenario.yml) · [CI results](https://github.com/Razlom-Labs/razlom/actions)

Official `$RZLM` contract on Robinhood Chain: [`0xBE69f2A82081E74cBE4B5a983a7C31871De75098`](https://robinhoodchain.blockscout.com/token/0xBE69f2A82081E74cBE4B5a983a7C31871De75098) · [razlomlabs.com/token](https://razlomlabs.com/token)

### Where did the extra $3,000 come from?

Ten tokens trade at $100 each. After a 4:1 stock split, each token represents four shares. The feed still quotes $100 **per token**. What should the wallet show?

```diff
  Before the split     10 tokens × $100        = $1,000
+ Reference wallet     10 tokens × $100        = $1,000
- Faulty control       10 tokens × $100 × 4    = $4,000
```

The control deliberately counts the split twice. Both wallets saw the same inputs on local Anvil fixtures. The difference is a display error, not a trading gain.

Reproduce it in an empty folder with Node 24 and npm on Windows or Linux x64:

```sh
npx --yes --ignore-scripts --include=optional razlom@0.1.0 demo
```

Open `artifacts/demo/report.html` or [replay the result offline](https://github.com/Razlom-Labs/razlom#try-from-npm).

### Two more boundaries worth testing

- **[A dividend with a late quote](https://github.com/Razlom-Labs/.github#a-dividend-with-a-late-quote)** — The feed is back online. Its last price still belongs to the old multiplier. Should the balance reappear?
- **[A loan exactly at its limit](https://github.com/Razlom-Labs/.github#a-loan-exactly-at-its-limit)** — Two collateral values both round to $500. Only one makes the loan eligible for liquidation.

[Inspect the recorded test outputs](https://github.com/Razlom-Labs/.github/blob/main/profile/observations.json) · [View the VRT transaction on Blockscout](https://robinhoodchain.blockscout.com/tx/0xcd4a80900f7bcbd373a3022d2b6d75196333c64dd96c2b029986318175de8180)
