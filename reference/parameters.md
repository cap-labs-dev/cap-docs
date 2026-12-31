---
description: Limits fixed in the code, deployment defaults, and collateral settings.
---

# Parameters and limits

This page lists the limits built into the contracts and the values set at deployment. To read a live value, call the function shown.

## Limits fixed in code

| Limit | Value |
| --- | --- |
| Tranches per facility | 10 |
| Loan term | Up to 730 days |
| Grace period | Up to 7 days, and no longer than the minimum term |
| Buffer | At least 10%, and below the liquidation threshold |
| Liquidation threshold | Above 10%, up to 100%. Threshold × (1 + bonus) must be below 100% |
| Liquidation bonus | Up to 10% |
| Target health | 1.25 to 2 |
| Total borrow rate | Up to 1,000% per year |
| Curator fee | Up to 50% |
| Protocol fee | Up to 50% of each premium |
| Averaging period | 5 minutes to 1 day |
| First vault deposit | At least 100,000 of the token's smallest units |

## Deployment defaults

These come from the deployment script. [PLACEHOLDER: confirm launch values]

| Setting | Default | Read with |
| --- | --- | --- |
| Liquidity rate curve | Base 5%, `slope0` 5%, `slope1` 10%, kink 80% | `InterestRateModel.liquiditySlopes()` |
| Facility multiplier range | 1 to 2 | `minimumMarketMultiplier()`, `maximumMarketMultiplier()` |
| Maximum underwriting rate | 100% per year | `InterestRateModel.maximumUnderwriterRate()` |
| Averaging period | 1 hour | `InterestRateModel.averagingPeriod()` |
| Buffer | 10% | `buffer()` on the facility |
| Target health | 1.25 | `targetHealth()` on the facility |
| Term multiplier slope | 0, so term pricing is off | `InterestRateModel.termMultiplierSlope()` |

## Vesting defaults

| Contract | Default | Read with |
| --- | --- | --- |
| cUSD | 7 days | `vestingPeriod()` |
| Tranche in a floating facility | 12 hours | `vestingPeriod()` |
| Tranche in a fixed-term facility | Half the maximum loan term | `vestingPeriod()` |
| Vault | 12 hours | `vestingPeriod()` |

These apply to tranches created together with their facility. For a tranche added later, the facility owner chooses the period.

## Collateral

| Asset | Liquidation threshold | Liquidation bonus | Price source |
| --- | --- | --- | --- |
| [PLACEHOLDER: launch assets] |  |  |  |

Tokens that charge transfer fees, rebase or use transfer hooks are not supported.

## See also

- [Interest rate model contract](../developers/contracts/interest-rate-model.md)
- [Permissions](permissions.md), for who can change each value
