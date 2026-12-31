---
description: Repay an unhealthy facility's debt and take collateral with a bonus.
---

# How to liquidate a facility

**In code:** Facility = `FloatingMarket` or `FixedMarket`

Repay a facility's debt with cUSD and receive collateral worth that amount plus a bonus. You can do this when health is below 1, or when Cap has marked debt as defaulted.

## Before you begin

- Hold the `LIQUIDATOR` role. Cap grants it. [PLACEHOLDER: how to apply]
- Hold enough cUSD to repay. No approval is needed, because the facility burns it from the caller.
- Be ready to receive several collateral tokens. Each tranche can hold a different one.
- Finish the setup in [Conventions](../conventions.md).

## Steps

1. Read `maxLiquidatable`. Above zero means you can act.
2. Call `liquidate` with the recipient and the amount to repay. A fixed-term facility also needs loan IDs, in ascending order.
3. Check what you received. The call has no minimum output.

{% tabs %}
{% tab title="cast" %}
```bash
AMOUNT=$(cast call $MARKET "maxLiquidatable()(uint256)" --rpc-url $RPC | cut -d' ' -f1)

# Floating
cast send $MARKET "liquidate(address,uint256)" $ME $AMOUNT --rpc-url $RPC --account $ACCOUNT
```

On a fixed-term facility, pass the loans you want to repay:

```bash
cast send $MARKET "liquidate(uint256[],address,uint256)" "[0]" $ME $AMOUNT --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { formatUnits, parseAbi, parseEventLogs } from 'viem'
import { account, address, confirm, publicClient, walletClient } from './client'

const abi = parseAbi([
  'function maxLiquidatable() view returns (uint256)',
  'function liquidate(address recipient, uint256 amount) returns (uint256 repaid, uint256 valueSlashed)',
  'event Liquidate(address caller, address recipient, uint256 repaid, uint256 valueSlashed)',
])
const market = { address: address('MARKET'), abi } as const

const amount = await publicClient.readContract({ ...market, functionName: 'maxLiquidatable' })
if (amount === 0n) throw new Error('Nothing to liquidate')

// Floating facility. A fixed-term facility takes (uint256[] ids, address recipient, uint256 amount)
const receipt = await confirm(await walletClient.writeContract({
  ...market, functionName: 'liquidate', args: [account.address, amount],
}))
const { repaid, valueSlashed } = parseEventLogs({ abi, eventName: 'Liquidate', logs: receipt.logs })[0].args
console.log(`Repaid ${formatUnits(repaid, 18)} cUSD for $${formatUnits(valueSlashed, 18)} of collateral`)
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IFacility {
    function maxLiquidatable() external view returns (uint256);
    function liquidate(address recipient, uint256 amount) external returns (uint256 repaid, uint256 valueSlashed);
}

contract Liquidator {
    /// Repays with cUSD this contract holds. This contract must hold LIQUIDATOR
    /// `minBonus` has 27 decimals. 0.04e27 asks for at least 4%
    function liquidate(IFacility market, address recipient, uint256 maxRepay, uint256 minBonus) external {
        uint256 amount = market.maxLiquidatable();
        if (amount > maxRepay) amount = maxRepay;
        (uint256 repaid, uint256 value) = market.liquidate(recipient, amount);
        require(value >= repaid + repaid * minBonus / 1e27, "bonus too low");
    }
}
```
{% endtab %}
{% endtabs %}

`valueSlashed` is priced by Cap's `Oracle`, which can lag the market. If you sell the collateral in the same transaction, check what the sale returned as well.

## Verify

A full liquidation brings health back to the target, which is at least 1.25, unless collateral runs out first.

```bash
cast call $MARKET "healthiness()(uint256)" --rpc-url $RPC
```

## Troubleshooting

| Error | Fix |
| --- | --- |
| `Healthy` | Health is at least 1 and no debt is marked as defaulted |
| `AccessManagedUnauthorized` | Your address does not hold `LIQUIDATOR` |
| `InvalidLoanIds` | List loan IDs in ascending order, with no repeats |
| `InvalidPrice` | No valid collateral price is available |
| `ERC20InsufficientBalance` | You hold less cUSD than the amount repaid |

If you ask for more than `maxLiquidatable`, the facility repays only what is allowed.

## Related

- [Liquidation and losses](../../concepts/liquidation-and-losses.md)
- [Permissions](../../reference/permissions.md)
