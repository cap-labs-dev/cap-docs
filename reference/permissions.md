---
description: Every role, and the functions it can call.
---

# Permissions

Permissions are numbered roles in one OpenZeppelin `AccessManager`. A call from an address without the role reverts with `AccessManagedUnauthorized`.

## Roles

| ID | Role | Scope |
| --- | --- | --- |
| 0 | `ADMIN` | Upgrades and role administration |
| 1 | `GUARDIAN` | Pause, buffers, defaults, write-offs, reserve losses |
| 2 | `GOVERNOR` | Rates, collateral risk, capital caps, term limits, prices, protocol fee, reserve vault |
| 3 | `KEEPER` | Reserve movements, vault reports, overdue loans |
| 4 | `MARKET` | Held by facilities |
| 5 | `REGISTRY` | Held by the `Registry` |
| 6 | `LIQUIDATOR` | Liquidations |
| 7 | `WHITELISTED` | Creating roles, facilities and vaults |
| 100 and up | Operator roles | Facility owners, borrowers, depositors, curators, allocators |

[PLACEHOLDER: holder and delay for each Cap role]

`type(uint64).max` is the public role. Depositor roles can be set to it. Borrower, facility owner and allocator roles cannot.

## Functions by role

| Role | Contract | Functions |
| --- | --- | --- |
| `ADMIN` | Shared contracts | `upgradeToAndCall` |
| `GUARDIAN` | `Stablecoin` | `pause`, `unpause`, `recognizeBadDebtInReserve` |
| `GUARDIAN` | Facilities | `setBuffer`, `increaseDefaultedDebt`, `decreaseDefaultedDebt`, `writeOff` |
| `GOVERNOR` | `Stablecoin` | `setReserveVault`, `setVestingPeriod` |
| `GOVERNOR` | `InterestRateModel` | `setLiquiditySlopes`, `setTermMultiplierSlope`, `setAssetRisk`, `setAveragingPeriod`, `setBuffer`, `setTargetHealth` |
| `GOVERNOR` | `Oracle` | `setSource` |
| `GOVERNOR` | `Registry` | `setProtocolFee` |
| `GOVERNOR` | Facilities | `setTargetHealth`, `setMarketMultiplier`, `setTermLimits` |
| `GOVERNOR` | `Tranche` | `setMaxCapital`, `setVestingPeriod`, `recoverRemainder` |
| `GOVERNOR` | `Underwriter` | `recoverRemainder` |
| `KEEPER` | `Stablecoin` | `invest`, `recall` |
| `KEEPER` | `FixedMarket` | `extendAdmin` |
| `KEEPER` | `Underwriter` | `report` |
| `LIQUIDATOR` | Facilities | `liquidate` |
| `WHITELISTED` | `Registry` | `createChildRoles`, `createFloatingMarket`, `createFixedMarket`, `createUnderwriter` |
| Facility owner | Facilities | `setLoanToValue`, `setUnderwriterRate`, `setTrancheWeights`, `createTranche`, `removeTranche`, `setBorrowerRole`, `setOwnerRole` |
| Facility owner | `Tranche` | `setDepositorRole` |
| Borrower | Facilities | `borrow`, `borrowMore`, `extend` |
| Depositor | `Tranche`, `Underwriter` | `deposit`, `mint` |
| Curator | `Underwriter` | `addTranche`, `removeTranche`, `setDepositorRole`, `setAllocatorRole`, `setVestingPeriod`, `setCuratorFee` |
| Allocator | `Underwriter` | `allocate`, `deallocate`, `deallocateAsync`, `finalizeDeallocateAsync`, `setDefaultTranche` |

`ADMIN` also owns the beacons, so it can upgrade every facility, tranche and vault.

## Who administers a role

The administrator of a role can add and remove its members.

| Role | Administered by |
| --- | --- |
| Borrower and tranche depositor | The facility owner role |
| Allocator and vault depositor | The curator role |
| Facility owner and curator | The parent role passed to `createChildRoles` |
| Protocol roles | `ADMIN`, unless it assigns another role |

These are the defaults for roles the `Registry` creates with a facility or vault. If the owner points a function at another role, that role keeps its own administrator.

## Check who can call a function

1. Read the role that controls the function.
2. Check whether the address holds it. The second result is the delay in seconds before a scheduled call can run.

```bash
ROLE=$(cast call $AM "getTargetFunctionRole(address,bytes4)(uint64)" $MARKET $(cast sig "borrow(address,uint256)") --rpc-url $RPC)
cast call $AM "hasRole(uint64,address)(bool,uint32)" $ROLE $ME --rpc-url $RPC
```

## See also

- [Roles and access](../concepts/roles-and-access.md), for the reasons behind this split
- [How to open a facility](../developers/guides/open-facility.md), for granting roles
