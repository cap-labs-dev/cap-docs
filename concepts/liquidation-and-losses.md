---
description: When collateral is sold, who pays, and what happens if it is not enough.
---

# Liquidation and losses

A liquidation repays part of a facility's debt and takes collateral in return. It can happen as soon as the facility's health falls below 1.

## The problem it solves

If collateral falls in value and nobody acts, the debt can end up larger than what backs it. Liquidation acts while there is still enough collateral to repay lenders.

## How it works

`health = sum of (collateral value × liquidation threshold) ÷ debt`

There is no waiting period. Only liquidators approved by Cap can act.

The liquidator repays cUSD debt and receives collateral worth the amount repaid plus a bonus. The bonus is set per asset and cannot exceed 10%. Collateral comes from the most junior tranche first. The amount is limited to what brings the facility back to its target health, which is at least 1.25.

**Example.** The liquidation threshold is 80%, the bonus 5% and the target health 1.25.

|  | Before | Change | After |
| --- | --- | --- | --- |
| Collateral | $6M | −$3.71M | $2.29M |
| Debt | $5M | −$3.54M | $1.46M |
| Health | 0.96 |  | 1.25 |

## Declared defaults

Cap can mark part of a facility's debt as defaulted while the facility is still healthy. A borrower might say it cannot pay, for example. New borrowing, loan extensions and tranche withdrawals then stop. The borrower can repay only the rest of the debt. The defaulted amount can be liquidated at any health level.

## Who absorbs a loss

Losses on loans are absorbed in this order:

1. The most junior tranche
2. Each more senior tranche in turn
3. cUSD and stcUSD holders

A loss on the USDC reserve is separate. It has no collateral in front of it and falls directly on cUSD and stcUSD holders.

## Bad debt

Bad debt is a shortfall that Cap has recorded because collateral or the reserve cannot cover it. While it is above zero, cUSD redeems below par. Anyone can reduce it by burning cUSD.

The price depends on `backing ratio`: the cUSD backed by the reserve less bad debt, divided by the cUSD backed by the reserve. The next cUSD redeemed pays that ratio squared. Each redemption leaves some of its value behind, so the price rises as people redeem.

**Example.** The reserve backs 30M cUSD and bad debt is 3M, so the ratio is 90%.

| Amount redeemed | Average paid per cUSD |
| --- | --- |
| 1 cUSD | $0.81 |
| 10M cUSD | $0.838 |
| 20M cUSD | $0.868 |
| All 30M cUSD | $0.90 |

After the 10M redemption, the next cUSD pays about $0.867.

## What it is not

A liquidation is not a full closure. It repays enough debt to restore health and leaves the rest of the facility running, unless collateral runs out first. Marking a default is also not a write-off: the debt stays until it is liquidated or recorded as bad debt.

## Next step

[Risks](../overview/risks.md) covers what this means for each role. Approved liquidators can follow [How to liquidate a facility](../developers/guides/liquidate.md).
