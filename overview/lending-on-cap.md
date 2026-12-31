---
description: The two ways to earn on Cap, and what each one risks.
---

# Lending on Cap

You can earn on Cap as a lender or as a collateral provider. Borrowers pay both. The two roles differ in who loses money first when a loan goes bad.

|  | Lender | Collateral provider |
| --- | --- | --- |
| Deposits | USDC | The collateral asset of a tranche or vault |
| Holds | cUSD or stcUSD | Tranche shares or vault shares |
| Earns | Liquidity premium | Underwriting premium, paid in cUSD |
| Takes losses | After the facility's collateral is used up | First, starting with the most junior tranche |
| Who can join | Anyone | Anyone the facility owner or curator admits |
| Getting out | Redeem cUSD for available USDC and queue the rest | Withdraw unlocked collateral and queue the rest |

## Lending dollars

Deposit USDC and you receive the same amount of cUSD, with no fee. Stake the cUSD for stcUSD to earn. There is nothing to claim, because the value of stcUSD in cUSD rises as premium vests.

You can also earn on cUSD directly. Call `optIn()` once, then claim premium when you want it. cUSD that has not opted in earns nothing.

Unstaking stcUSD returns cUSD immediately. Turning cUSD into USDC depends on how much USDC the reserve holds. If the reserve is short, you join a queue that pays the oldest requests first.

## Ways to provide collateral

A [tranche](../concepts/tranches.md) backs one facility that you choose. No curator fee applies. The tranche's position in the loss order decides when it pays.

A [vault](../concepts/vaults.md) spreads your deposit across tranches that a curator picks. You share the gains and losses of every tranche the vault funds. The curator can take up to 50% of the premium the vault collects.

In both cases, call `optIn()` after depositing. Without it you carry the risk and earn no premium. Collateral behind a facility with no debt earns nothing new.

## Who loses first

**Example.** A facility has $8M in its senior tranche and $2M in its junior tranche. A liquidation takes $3M of collateral. The junior tranche loses its full $2M and the senior tranche loses $1M. Lenders lose nothing, because the liquidator repaid the matching debt.

Lenders lose money when collateral runs out before the debt is repaid. Cap can record that shortfall as bad debt, and cUSD then redeems below par until it is covered. A loss on USDC that Cap has invested from the reserve reaches lenders directly, with no collateral in front of it.

## What it is not

cUSD and stcUSD are not bank deposits. No party guarantees that you can redeem at par or at a given time. [Risks](risks.md) lists what can go wrong.

## Next step

To see what sets your earnings, read [Rates and premiums](../concepts/rates-and-premiums.md). To deposit from code, start with [How to deposit USDC for cUSD](../developers/guides/deposit-usdc.md).
