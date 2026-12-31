---
description: Work out a facility's health after a draw, before you send it.
---

# How to check health before borrowing

**In code:** Facility = `FloatingMarket` or `FixedMarket` · Health = `healthiness()`

Check what a draw does to a facility's health before you send the transaction. Health below 1 means the facility can be liquidated.

## Before you begin

- Know the facility address and the amount you want to draw.
- Finish the setup in [Conventions](../conventions.md). No role is needed, because every call here is a read.

## Steps

1. Read the collateral value weighted by liquidation threshold, with `debtLiquidationThreshold`.
2. Read the current debt, with `totalDebt`.
3. On a fixed-term facility, read the premium with `premiumForBorrow`. A floating facility charges nothing upfront, so use 0.
4. Divide the first number by the new debt.

`projected health = debtLiquidationThreshold ÷ (totalDebt + principal + premium)`

{% tabs %}
{% tab title="cast" %}
```bash
PRINCIPAL=100000000000000000000000 # 100,000 cUSD
TERM=7776000 # 90 days

BACKING=$(cast call $MARKET "debtLiquidationThreshold()(uint256)" --rpc-url $RPC | cut -d' ' -f1)
DEBT=$(cast call $MARKET "totalDebt()(uint256)" --rpc-url $RPC | cut -d' ' -f1)
# Fixed-term only. Adds the liquidity and underwriting premium. On a floating facility, set PREMIUM=0
PREMIUM=$(cast call $MARKET "premiumForBorrow(uint256,uint256)(uint256,uint256)" $PRINCIPAL $TERM --rpc-url $RPC | cut -d' ' -f1 | paste -sd+ - | bc)

echo "scale=4; $BACKING / ($DEBT + $PRINCIPAL + $PREMIUM)" | bc
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { formatUnits, parseAbi, parseUnits } from 'viem'
import { address, publicClient } from './client'

const market = {
  address: address('MARKET'),
  abi: parseAbi([
    'function debtLiquidationThreshold() view returns (uint256)',
    'function totalDebt() view returns (uint256)',
    'function creditLimit() view returns (uint256)',
    'function premiumForBorrow(uint256 principal, uint256 term) view returns (uint256, uint256)',
  ]),
} as const

const principal = parseUnits('100000', 18)
const term = 90n * 24n * 60n * 60n

const [backing, debt, limit] = await Promise.all([
  publicClient.readContract({ ...market, functionName: 'debtLiquidationThreshold' }),
  publicClient.readContract({ ...market, functionName: 'totalDebt' }),
  publicClient.readContract({ ...market, functionName: 'creditLimit' }),
])
// Fixed-term only. On a floating facility, use [0n, 0n]
const [liquidity, underwriting] = await publicClient.readContract({
  ...market, functionName: 'premiumForBorrow', args: [principal, term],
})

const newDebt = debt + principal + liquidity + underwriting
console.log('Projected health', formatUnits((backing * 10n ** 27n) / newDebt, 27))
console.log('Fits the credit limit', newDebt <= limit)
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IFacility {
    function debtLiquidationThreshold() external view returns (uint256);
    function totalDebt() external view returns (uint256);
}

interface IFixedFacility is IFacility {
    function premiumForBorrow(uint256 principal, uint256 term) external view returns (uint256, uint256);
}

contract HealthCheck {
    /// Health after a draw on a floating facility. 1e27 is 1
    function afterFloatingDraw(IFacility market, uint256 principal) public view returns (uint256) {
        return _health(market, principal);
    }

    /// Health after a draw on a fixed-term facility. 1e27 is 1
    function afterFixedDraw(IFixedFacility market, uint256 principal, uint256 term) public view returns (uint256) {
        (uint256 liquidity, uint256 underwriting) = market.premiumForBorrow(principal, term);
        return _health(market, principal + liquidity + underwriting);
    }

    function _health(IFacility market, uint256 added) private view returns (uint256) {
        return market.debtLiquidationThreshold() * 1e27 / (market.totalDebt() + added);
    }
}
```
{% endtab %}
{% endtabs %}

## Read the result

Health also tells you how far collateral can fall. If every collateral asset falls by the same share, liquidation starts after a drop of `1 − 1 ÷ health`.

**Example.** A facility holds $10M of WETH with an 80% liquidation threshold and owes $4M. You plan to draw $1M more.

| Measure | Now | After the draw |
| --- | --- | --- |
| Debt | $4M | $5M |
| Health | 2.0 | 1.6 |
| Price drop before liquidation | 50% | 37.5% |

The credit limit usually stops a draw before health does, because the limit keeps at least 10 percentage points below the liquidation threshold. A draw also has to fit `availableCredit()`.

## Verify

After you borrow, compare your result with the facility's own value.

```bash
cast call $MARKET "healthiness()(uint256)" --rpc-url $RPC
```

It returns `1e27` when the facility has no debt.

## Troubleshooting

| Error | Cause |
| --- | --- |
| `InvalidPrice` | No valid collateral price is available. Borrowing is blocked too |
| `premiumForBorrow` reverts with no reason | The facility is floating. Use 0 for the premium |

## Related

- [How to borrow](borrow.md)
- [Liquidation and losses](../../concepts/liquidation-and-losses.md)
