---
description: Create a facility, set its terms, and admit borrowers and depositors.
---

# How to open a facility

**In code:** Facility = market · Facility owner = `marketOwnerRole` · Premium split = `weights` · Capital cap = `maxCapital`

Create a facility and get it ready to lend. A new facility cannot lend until every step here is done and collateral has been deposited.

## Before you begin

- Hold the `WHITELISTED` role. Cap grants it. [PLACEHOLDER: how to request approval]
- Choose collateral that Cap has priced and set risk limits for. cUSD cannot be collateral.
- Decide the tranche order. It cannot be changed later.
- Decide the type. A facility cannot switch between floating and fixed-term.
- Finish the setup in [Conventions](../conventions.md). Permissions are numbered roles in the `AccessManager`, at `$AM`.

## Steps

1. Create the owner role with `createChildRoles`. The parent role can add and remove owners later. Parent `0` leaves that to Cap's `ADMIN`. To manage owners yourself, create an administrator role first and use its ID as the parent.
2. Create the facility. Order assets from senior to junior. Weights set the premium split and must total `1e27`.
3. Set the loan-to-value and underwriting rate as the owner.
4. Admit the borrower. Read the role that controls `borrow`, then grant it.
5. Admit depositors to each tranche. Grant the role that controls `deposit`, or open deposits to everyone.
6. Wait for Cap to set each tranche's capital cap with `setMaxCapital`.

This example creates a floating facility with a senior and a junior tranche. Premium is split 60% and 40%.

{% tabs %}
{% tab title="cast" %}
```bash
# 1. Owner role. The dry run returns the ID that the transaction will assign
OWNER_ROLE=$(cast call $REGISTRY "createChildRoles(uint64,address[][])(uint64[])" 0 "[[$ME]]" --from $ME --rpc-url $RPC | tr -d '[]' | cut -d' ' -f1)
cast send $REGISTRY "createChildRoles(uint64,address[][])" 0 "[[$ME]]" --rpc-url $RPC --account $ACCOUNT

# 2. Facility. The newest facility is last in the list
cast send $REGISTRY "createFloatingMarket(address[],uint256[],string,uint64)" "[$ASSET,$ASSET]" "[600000000000000000000000000,400000000000000000000000000]" "Example" $OWNER_ROLE --rpc-url $RPC --account $ACCOUNT
COUNT=$(cast call $REGISTRY "marketsLength()(uint256)" --rpc-url $RPC)
MARKET=$(cast call $REGISTRY "markets(uint256,uint256)(address[])" $((COUNT - 1)) $COUNT --rpc-url $RPC | tr -d '[]')

# 3. Terms: 60% loan-to-value, 2% underwriting rate
cast send $MARKET "setLoanToValue(uint256)" 600000000000000000000000000 --rpc-url $RPC --account $ACCOUNT
cast send $MARKET "setUnderwriterRate(uint256)" 20000000000000000000000000 --rpc-url $RPC --account $ACCOUNT

# 4. Borrower. On a fixed-term facility, use "borrow(address,uint256,uint256,uint256)"
BORROWER_ROLE=$(cast call $AM "getTargetFunctionRole(address,bytes4)(uint64)" $MARKET $(cast sig "borrow(address,uint256)") --rpc-url $RPC)
cast send $AM "grantRole(uint64,address,uint32)" $BORROWER_ROLE $ME 0 --rpc-url $RPC --account $ACCOUNT

# 5. Depositors. Opens the senior tranche to everyone and admits one address to the junior
COUNT=$(cast call $REGISTRY "tranchesLength()(uint256)" --rpc-url $RPC)
SENIOR=$(cast call $REGISTRY "tranches(uint256,uint256)(address[])" $((COUNT - 2)) $((COUNT - 1)) --rpc-url $RPC | tr -d '[]')
JUNIOR=$(cast call $REGISTRY "tranches(uint256,uint256)(address[])" $((COUNT - 1)) $COUNT --rpc-url $RPC | tr -d '[]')
cast send $SENIOR "setDepositorRole(uint64)" 18446744073709551615 --rpc-url $RPC --account $ACCOUNT
DEPOSITOR_ROLE=$(cast call $AM "getTargetFunctionRole(address,bytes4)(uint64)" $JUNIOR $(cast sig "deposit(uint256,address)") --rpc-url $RPC)
cast send $AM "grantRole(uint64,address,uint32)" $DEPOSITOR_ROLE $ME 0 --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { maxUint64, parseAbi, parseEventLogs, parseUnits, toFunctionSelector } from 'viem'
import { account, address, confirm, publicClient, walletClient } from './client'

const registryAbi = parseAbi([
  'function createChildRoles(uint64 parentRoleId, address[][] members) returns (uint64[])',
  'function createFloatingMarket(address[] assets, uint256[] weights, string name, uint64 marketOwnerRole) returns (address, address[])',
  'event CreateChildRoles(uint64 indexed parentRoleId, address[][] members, uint64[] roleIds)',
  'event CreateMarket(address market, address[] assets, string name, uint64 marketOwnerRole, address[] tranches)',
])
const marketAbi = parseAbi(['function setLoanToValue(uint256)', 'function setUnderwriterRate(uint256)'])
const managerAbi = parseAbi([
  'function getTargetFunctionRole(address target, bytes4 selector) view returns (uint64)',
  'function grantRole(uint64 roleId, address account, uint32 executionDelay)',
])
const registry = { address: address('REGISTRY'), abi: registryAbi } as const
const manager = { address: address('AM'), abi: managerAbi } as const
const asset = address('ASSET')

// 1. Owner role
const roles = await confirm(await walletClient.writeContract({
  ...registry, functionName: 'createChildRoles', args: [0n, [[account.address]]],
}))
const ownerRole = parseEventLogs({ abi: registryAbi, eventName: 'CreateChildRoles', logs: roles.logs })[0].args.roleIds[0]

// 2. Facility with a senior and a junior tranche
const created = await confirm(await walletClient.writeContract({
  ...registry, functionName: 'createFloatingMarket',
  args: [[asset, asset], [parseUnits('0.6', 27), parseUnits('0.4', 27)], 'Example', ownerRole],
}))
const { market, tranches } = parseEventLogs({ abi: registryAbi, eventName: 'CreateMarket', logs: created.logs })[0].args

// 3. Terms: 60% loan-to-value, 2% underwriting rate
await confirm(await walletClient.writeContract({
  address: market, abi: marketAbi, functionName: 'setLoanToValue', args: [parseUnits('0.6', 27)],
}))
await confirm(await walletClient.writeContract({
  address: market, abi: marketAbi, functionName: 'setUnderwriterRate', args: [parseUnits('0.02', 27)],
}))

// 4. Borrower. On a fixed-term facility, use 'borrow(address,uint256,uint256,uint256)'
const borrowerRole = await publicClient.readContract({
  ...manager, functionName: 'getTargetFunctionRole', args: [market, toFunctionSelector('borrow(address,uint256)')],
})
await confirm(await walletClient.writeContract({
  ...manager, functionName: 'grantRole', args: [borrowerRole, account.address, 0],
}))

// 5. Depositors. Opens every tranche to everyone
for (const tranche of tranches) {
  await confirm(await walletClient.writeContract({
    address: tranche, abi: parseAbi(['function setDepositorRole(uint64)']),
    functionName: 'setDepositorRole', args: [maxUint64],
  }))
}
console.log({ market, tranches })
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IRegistry {
    function createChildRoles(uint64 parentRoleId, address[][] calldata members)
        external
        returns (uint64[] memory roleIds);
    function createFloatingMarket(
        address[] calldata assets,
        uint256[] calldata weights,
        string calldata name,
        uint64 marketOwnerRole
    ) external returns (address market, address[] memory tranches);
}

interface IAccessManager {
    function getTargetFunctionRole(address target, bytes4 selector) external view returns (uint64);
    function grantRole(uint64 roleId, address account, uint32 executionDelay) external;
}

interface IFacility {
    function setLoanToValue(uint256 loanToValue) external;
    function setUnderwriterRate(uint256 rate) external;
    function borrow(address recipient, uint256 principal) external returns (uint256);
}

interface ITranche {
    function setDepositorRole(uint64 roleId) external;
}

contract FacilityOpener {
    IRegistry public immutable registry;
    IAccessManager public immutable manager;

    constructor(IRegistry registry_, IAccessManager manager_) {
        registry = registry_;
        manager = manager_;
    }

    /// Opens a floating facility with public deposits. This contract must hold WHITELISTED
    /// and becomes a facility owner together with `owner`
    function open(
        address[] calldata assets,
        uint256[] calldata weights,
        string calldata name,
        address owner,
        address borrower
    ) external returns (address market, address[] memory tranches) {
        address[][] memory members = new address[][](1);
        members[0] = new address[](2);
        members[0][0] = owner;
        members[0][1] = address(this);
        uint64 ownerRole = registry.createChildRoles(0, members)[0];

        (market, tranches) = registry.createFloatingMarket(assets, weights, name, ownerRole);
        IFacility(market).setLoanToValue(0.6e27);
        IFacility(market).setUnderwriterRate(0.02e27);

        uint64 borrowerRole = manager.getTargetFunctionRole(market, IFacility.borrow.selector);
        manager.grantRole(borrowerRole, borrower, 0);
        for (uint256 i; i < tranches.length; ++i) {
            ITranche(tranches[i]).setDepositorRole(type(uint64).max);
        }
    }
}
```
{% endtab %}
{% endtabs %}

For a fixed-term facility, call `createFixedMarket(address[] assets, uint256[] weights, string name, uint64 marketOwnerRole, uint256 maximumTermLimit, uint256 minimumTermLimit, uint256 grace)`. All three times are in seconds. The grace period cannot be longer than the minimum term.

## Verify

Check that the facility exists and that you own it.

```bash
cast call $REGISTRY "isMarket(address)(bool)" $MARKET --rpc-url $RPC
cast call $REGISTRY "marketOwnerRole(address)(uint64)" $MARKET --rpc-url $RPC
cast call $AM "hasRole(uint64,address)(bool,uint32)" $OWNER_ROLE $ME --rpc-url $RPC
```

Once Cap has set a capital cap and collateral has arrived, `creditLimit()` is above zero.

## Troubleshooting

| Error | Fix |
| --- | --- |
| `AccessManagedUnauthorized` on the `Registry` | Your address does not hold `WHITELISTED` |
| `AccessManagerUnauthorizedAccount` | Your address does not administer the role you tried to grant |
| `OperatorNotAssigned` | The owner role was not created by the `Registry`. Use the ID from `createChildRoles` |
| `PriceError` or `UnconfiguredAsset` | Cap has not set a price source or risk limits for the asset |
| `InvalidTrancheWeightsTotal` | Weights do not total `1e27` |
| `InvalidLoanToValue` | Loan-to-value plus the buffer is above the liquidation threshold |
| `InvalidTermLimits` or `InvalidGrace` | The maximum term is above 730 days, the grace period is above 7 days, or the minimum term is shorter than the grace period |

## Related

- [Facilities](../../concepts/facilities.md)
- [Registry contract](../contracts/registry.md) and [facilities contract](../contracts/facilities.md)
