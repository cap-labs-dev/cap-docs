---
description: Reference for InterestRateModel, which sets rates and collateral risk.
---

# Interest rate model contract

**In code:** Underwriting rate = `underwriterRate` · Facility multiplier = `marketMultiplier`

`InterestRateModel` calculates the liquidity rate, stores each facility's underwriting rate, and holds the risk settings for each collateral asset.

## Write functions

| Function | Caller | Effect |
| --- | --- | --- |
| `setLiquiditySlopes((uint256 base, uint256 slope0, uint256 slope1, uint256 kink) _slopes)` | Governor | Sets the rate curve |
| `setTermMultiplierSlope(uint256 _slope)` | Governor | Sets how much more short terms pay |
| `setAssetRisk(address asset, uint256 _liquidationThreshold, uint256 _liquidationBonus)` | Governor | Applies at once to every facility using the asset |
| `setBuffer(uint256 _buffer)`, `setTargetHealth(uint256 _targetHealth)` | Governor | Defaults for new facilities |
| `setAveragingPeriod(uint256 _averagingPeriod)` | Governor | Window used for fixed-term pricing |
| `updateLiquidityRate()` | Anyone | Refreshes the current rate |
| `updateUnderwriterIndex(address market)` | Anyone | Refreshes a facility's underwriting index |

Facilities call `updateUnderwriterRate(uint256 rate)` when their owner changes the underwriting rate.

## View functions

| Function | Returns |
| --- | --- |
| `liquidityRate()` | Current liquidity rate per year |
| `liquiditySlopes()` | Base, first slope, second slope and kink |
| `averageUtilization()` | Smoothed utilization |
| `underwriterRate(address market)` | A facility's underwriting rate per year |
| `maximumUnderwriterRate()` | The highest underwriting rate an owner can set |
| `minimumMarketMultiplier()`, `maximumMarketMultiplier()` | Range for a facility multiplier |
| `termMultiplier(uint256 termUtilization)` | Multiplier for a term, given as a share of the maximum term |
| `assetRisk(address asset)` | Liquidation threshold and bonus |

## Formulas

`U` is utilization.

| Value | Formula |
| --- | --- |
| Liquidity rate, up to the kink | `base + slope0 × U ÷ kink` |
| Liquidity rate, above the kink | `base + slope0 + slope1 × (U − kink) ÷ (1 − kink)` |
| Term multiplier | `1 + termMultiplierSlope × (1 − term ÷ maximum term)` |
| Fixed-term annual rate | `liquidity rate × term multiplier × facility multiplier + underwriting rate` |

**Example.** With a term multiplier slope of 0.1, a loan at half the maximum term has a multiplier of 1.05. A 10% liquidity rate becomes 10.5%.

## Notes

- Fixed-term quotes use smoothed utilization, raised to count the new loan and any credit not yet in the average.
- On a new deployment, average utilization starts from zero supply. The first fixed-term quotes can therefore price at full utilization.

## Example

```bash
cast call $IRM "liquidityRate()(uint256)" --rpc-url $RPC
```

## See also

- [Rates and premiums](../../concepts/rates-and-premiums.md)
- [Parameters and limits](../../reference/parameters.md)
