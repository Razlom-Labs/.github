# Razlom Labs · Test notes

These notes accompany the [organization profile](https://github.com/Razlom-Labs). Each example includes a rule you can check in your own application. The [observations](profile/observations.json) are selected fields from local test runs, not live market data.

## A dividend with a late quote

The VRT stock token on Robinhood Chain scheduled a change in shares per token at block `121846485`. It took effect 573 seconds later at block `121852097`, on November 24, 2026 at 01:15:50 UTC.

[Transaction and event log](https://robinhoodchain.blockscout.com/tx/0xcd4a80900f7bcbd373a3022d2b6d75196333c64dd96c2b029986318175de8180) · Chain `4663` · Log index `4`

The recorded schedule and multipliers set the clock. For the `04-vrt-gap` test we added a **synthetic** pause and a delayed price update in a local Anvil fixture. This is not a report of an outage.

- **−1s:** Pause the price feed. The wallet withholds the valuation.
- **0s:** The multiplier changes from `1.000162788892052072` to `1.000526714022785164` shares per token.
- **+1s:** Resume the feed without publishing a new quote. The last quote is 573 seconds old. It passes the wallet's 600-second age check, but it predates the dividend.
- **+2s:** Publish a fresh quote. The reference wallet displays `$100.05267140` for one token.

The regression to catch is at **+1s**. A check on age alone would let a price from the previous multiplier through. The reference wallet also requires a quote published at or after activation. It returns `null` while waiting; a zero balance would mean something different.

## A loan exactly at its limit

In `07-drawdown`, the local adapter uses Morpho Blue SDK arithmetic with a synthetic 80% liquidation threshold and $400 of debt. No deployed lending market is involved.

At `$500.00000000` of collateral, the loan is exactly at the limit. At `$499.99999990`, the collateral is just below it. A UI can print `$500.00` for both. A liquidation decision cannot use that rounded number.

Compare the debt and collateral in the same fixed-point units. The strict inequality for this fixture is `debt × 100 > collateral × 80`. At equality the position is not eligible for liquidation. The next checkpoint crosses the boundary, and the final checkpoint returns to safety.

## Reading the observations

`usd8` values are integer strings in units of 10⁻⁸ USD. `step` is a time offset in seconds from activation. `01-split` compares a reference wallet with an intentionally faulty control. `04-vrt-gap` reports the reference wallet. `07-drawdown` reports the SDK adapter's decision, not an executed liquidation.

The files under [profile](profile/) supply the public GitHub overview. This repository contains the profile and test excerpts only.
