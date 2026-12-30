---
description: Two ways to earn on Cap, and what each one risks
---

# Lending on Cap

You can earn on Cap as a lender or as a collateral provider. Borrowers pay for both. The difference is who loses money first when a loan goes bad.

|  | Lender | Collateral provider |
| --- | --- | --- |
| Deposits | USDC | The collateral asset of a tranche or vault |
| Holds | cUSD or stcUSD | Tranche shares or vault shares |
| Earns | Liquidity premium | Underwriting premium, paid in cUSD |
| Takes losses | After the facility's collateral is used up | First, starting with the most junior tranche |
| Who can join | Anyone | Anyone the facility owner or curator admits |
| Getting out | Redeem cUSD for available USDC, queue the rest | Withdraw collateral that is free to leave, queue the rest |

## Lending

Deposit USDC and you receive the same amount of cUSD, with no fee. To earn, stake the cUSD for stcUSD. Its value in cUSD rises as premium vests, so there is nothing to claim. USDC to stcUSD takes two transactions, plus token approvals.

You can also earn on cUSD directly. Call `optIn()` once, then claim premium when you want it. cUSD that has not opted in earns nothing.

Unstaking stcUSD returns cUSD immediately. Turning that cUSD into USDC depends on how much USDC the reserve holds. If it is short, you join a queue that pays the oldest requests first.

## Ways to provide collateral

**Through a tranche.** You back one facility that you choose. No curator fee applies. The tranche's seniority decides when it takes losses: junior tranches pay before senior ones.

**Through a vault.** A curator picks the tranches and an allocator moves the collateral between them. You share the gains and losses of every tranche the vault funds. The curator can take up to 50% of the premium the vault collects.

Either way, call `optIn()` on the tranche or vault after depositing. Without it you carry the risk and earn no premium.

A facility has to owe money before it generates premium. Collateral behind an unused facility earns nothing new.

## Where the money comes from

A borrower pays two rates. The liquidity rate goes to lenders and the underwriting rate goes to collateral providers.

**Example.** A borrower takes a fixed-term loan of 1,000,000 cUSD for 73 days, one fifth of a year. The liquidity rate is 10% and the underwriting rate is 2%.

| Part | Calculation | Amount |
| --- | --- | --- |
| Liquidity premium | 1,000,000 × 10% × 73 ÷ 365 | 20,000 cUSD |
| Underwriting premium | 1,000,000 × 2% × 73 ÷ 365 | 4,000 cUSD |
| Debt when the loan opens | 1,000,000 + 20,000 + 4,000 | 1,024,000 cUSD |

These amounts are before any protocol or curator fee. The rates are for illustration.

Premium is released gradually to current holders who have opted in. By default, about 63% of a payment to cUSD holders vests in the first 7 days and 86% within 14.

## Who loses first

**Example.** A facility has $8M in its senior tranche and $2M in its junior tranche. A liquidation takes $3M of collateral. The junior tranche loses its full $2M and the senior tranche loses $1M. Lenders lose nothing, because the liquidator repaid the matching debt.

Lenders are exposed when collateral runs out before the debt is repaid. Cap can then record the shortfall as bad debt, and cUSD redeems below par until it is covered. A loss on USDC that Cap has invested from the reserve has no collateral in front of it at all.

[Risks](risks.md) covers these cases in full.
