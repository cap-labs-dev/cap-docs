---
description: Reference for the functions that floating and fixed-term facilities share.
---

# Facilities contract

**In code:** Facility = `FloatingMarket` or `FixedMarket` · Facility owner = `marketOwnerRole` · Premium split = `weights`

Both facility types inherit these functions from `BaseMarket`. Borrowing, repaying and liquidating differ by type, so they are on the [floating](floating-market.md) and [fixed-term](fixed-market.md) pages.

## Write functions

| Function | Caller | Effect |
| --- | --- | --- |
| `setLoanToValue(uint256 _loanToValue)` | Facility owner | Loan-to-value plus buffer cannot exceed `liquidationThreshold()` |
| `setUnderwriterRate(uint256 rate)` | Facility owner | Sets the underwriting rate, up to `maximumUnderwriterRate()` on the [interest rate model](interest-rate-model.md) |
| `setTrancheWeights(uint256[] _weights)` | Facility owner | Changes the premium split. Must total `1e27` |
| `createTranche(address asset, uint256[] weights, uint256 vestingPeriod)` | Facility owner | Adds the most junior tranche and returns its address |
| `removeTranche(address tranche, uint256[] weights)` | Facility owner | Retires a tranche if the rest can back the debt |
| `setBorrowerRole(uint64 roleId)` | Facility owner | Points borrowing at a different role |
| `setOwnerRole(uint64 roleId)` | Facility owner | Hands the facility to a different owner role |
| `setTargetHealth(uint256 _targetHealth)` | Governor | From `1.25e27` to `2e27` |
| `setMarketMultiplier(uint256 multiplier)` | Governor | Scales the liquidity rate for this facility |
| `setBuffer(uint256 _buffer)` | Guardian | At least `0.1e27` |
| `increaseDefaultedDebt(uint256 amount)` | Guardian | Marks debt as defaulted |
| `decreaseDefaultedDebt(uint256 amount)` | Guardian | Unmarks defaulted debt |

`weights` always lists every tranche the facility will have after the call, from senior to junior. Tranche changes revert if they would leave health below 1.

## View functions

| Function | Returns |
| --- | --- |
| `totalDebt()` | Outstanding debt, including premium |
| `creditLimit()`, `availableCredit()` | The most the facility can owe, and what remains |
| `utilization()` | Debt ÷ credit limit |
| `healthiness()` | Health. Below `1e27` is liquidatable. Returns `1e27` with no debt |
| `debtLiquidationThreshold()` | Sum of collateral value × liquidation threshold, in USD |
| `maxLiquidatable()` | Debt that can be liquidated now |
| `liquidationThreshold()` | Average threshold across tranches, weighted by collateral value |
| `loanToValue()`, `buffer()`, `targetHealth()`, `marketMultiplier()` | Current settings |
| `lockedValue(address tranche)` | USD value a tranche must keep |
| `totalCapital()` | USD value of all collateral |
| `recoverableDebt()`, `unrecoverableDebt()` | Debt the collateral can and cannot repay |
| `defaultedDebt()` | Debt marked as defaulted |
| `tranches()` | Tranche addresses and weights, senior first |
| `name()` | Facility name |

## How premium is split

Each junior tranche receives its weight of the underwriting premium, and the senior tranche receives the rest. A tranche is skipped if it is retired, empty, or nobody in it has opted in. Its share then goes to the senior tranche. If the senior tranche is skipped too, that share goes to cUSD holders.

## Example

Read a facility's health.

```bash
cast call $MARKET "healthiness()(uint256)" --rpc-url $RPC
```

## See also

- [How to open a facility](../guides/open-facility.md)
- [How to check health before borrowing](../guides/check-health.md)
- [Facility events](../../reference/events.md#facilities)
