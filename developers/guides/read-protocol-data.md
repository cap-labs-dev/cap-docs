---
description: List facilities, tranches and vaults, and read their state.
---

# How to read protocol data

**In code:** Facility = market · Vault = `Underwriter`

Read Cap's state from the contracts for a dashboard, a risk monitor or an indexer. Every call here is free and needs no role.

## Before you begin

- Set `$RPC` and the contract addresses from [Conventions](../conventions.md).

## List facilities, tranches and vaults

The `Registry` holds every address it has created. Each list takes a start and an end index. The end is exclusive and can be larger than the list.

{% tabs %}
{% tab title="cast" %}
```bash
cast call $REGISTRY "markets(uint256,uint256)(address[])" 0 $(cast max-uint) --rpc-url $RPC
cast call $REGISTRY "tranches(uint256,uint256)(address[])" 0 $(cast max-uint) --rpc-url $RPC
cast call $REGISTRY "underwriters(uint256,uint256)(address[])" 0 $(cast max-uint) --rpc-url $RPC
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { formatUnits, maxUint256, parseAbi } from 'viem'
import { address, publicClient } from './client'

const markets = await publicClient.readContract({
  address: address('REGISTRY'), abi: parseAbi(['function markets(uint256 start, uint256 end) view returns (address[])']),
  functionName: 'markets', args: [0n, maxUint256],
})

const abi = parseAbi([
  'function name() view returns (string)',
  'function totalDebt() view returns (uint256)',
  'function creditLimit() view returns (uint256)',
  'function healthiness() view returns (uint256)',
])
for (const market of markets) {
  const [name, debt, limit, health] = await Promise.all([
    publicClient.readContract({ address: market, abi, functionName: 'name' }),
    publicClient.readContract({ address: market, abi, functionName: 'totalDebt' }),
    publicClient.readContract({ address: market, abi, functionName: 'creditLimit' }),
    publicClient.readContract({ address: market, abi, functionName: 'healthiness' }),
  ])
  console.log(name, { debt: formatUnits(debt, 18), limit: formatUnits(limit, 18), health: formatUnits(health, 27) })
}
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IRegistry {
    function markets(uint256 start, uint256 end) external view returns (address[] memory);
}

interface IFacility {
    function totalDebt() external view returns (uint256);
}

contract ProtocolReader {
    /// Adds up the debt of facilities in a range. Use ranges so the call fits the gas limit
    function totalDebt(IRegistry registry, uint256 start, uint256 end) external view returns (uint256 sum) {
        address[] memory markets = registry.markets(start, end);
        for (uint256 i; i < markets.length; ++i) {
            sum += IFacility(markets[i]).totalDebt();
        }
    }
}
```
{% endtab %}
{% endtabs %}

## Read cUSD and rates

| To show | Read |
| --- | --- |
| cUSD backed by loans | `Stablecoin.creditBackedSupply()` |
| Utilization | `Stablecoin.utilizationRate()` |
| Bad debt | `Stablecoin.badDebt()` |
| USDC available to redeem | `Stablecoin.instantUnlockedSupply()` |
| cUSD in the withdrawal queue | `Stablecoin.redemptionQueue()` |
| Liquidity rate | `InterestRateModel.liquidityRate()` |

```bash
cast call $CUSD "utilizationRate()(uint256)" --rpc-url $RPC
cast call $IRM "liquidityRate()(uint256)" --rpc-url $RPC
```

`instantUnlockedSupply` is in cUSD, with 18 decimals.

## Read a facility

| To show | Read on the facility |
| --- | --- |
| Debt | `totalDebt()` |
| Credit limit, and what is left | `creditLimit()`, `availableCredit()` |
| Health | `healthiness()` |
| Tranches, senior first, with their premium split | `tranches()` |
| Collateral value | `totalCapital()`, or `totalCapital()` on one tranche |

```bash
cast call $MARKET "healthiness()(uint256)" --rpc-url $RPC
cast call $MARKET "tranches()((address,uint256)[])" --rpc-url $RPC
```

Health reads as `1e27` when a facility has no debt. If a collateral price is missing, the calls that need it revert with `InvalidPrice`.

## List fixed-term loans

Loan IDs run from 0 to `loanCount() - 1`. A debt of 0 means the loan is closed.

```bash
cast call $MARKET "loanCount()(uint256)" --rpc-url $RPC
cast call $MARKET "debt(uint256)(uint256)" 0 --rpc-url $RPC
cast call $MARKET "expiry(uint256)(uint256)" 0 --rpc-url $RPC
```

## Read a vault

Call `registeredTranches()` for the tranches it can fund, then `debt(tranche)` for each. These are recorded values, so they can lag. `lastReported()` gives the time of the last report. If the curator removed a tranche while the vault still held a position, find it in past `AddTranche` and `RemoveTranche` events.

```bash
cast call $VAULT "registeredTranches()(address[])" --rpc-url $RPC
cast call $VAULT "totalAssets()(uint256)" --rpc-url $RPC
```

## Show yield

Use net premium for yield. Quotes such as `premiumForBorrow` are what the borrower pays, before any protocol fee. The `ChargeLiquidityPremium` and `ChargeUnderwriterPremium` events report the amounts after that fee.

## Related

- [Events](../../reference/events.md)
- [Contract reference](../contracts/README.md)
