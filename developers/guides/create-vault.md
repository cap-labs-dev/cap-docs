---
description: Create a vault, set its fee, and appoint an allocator.
---

# How to create a vault

**In code:** Vault = `Underwriter` · Curator = `curatorRole`

Create a vault that pools one collateral asset. This page gets it to the point where people can deposit and an allocator can act.

## Before you begin

- Hold the `WHITELISTED` role. Cap grants it. [PLACEHOLDER: how to request approval]
- Choose the collateral asset, name and symbol. None can be changed later. cUSD cannot be the asset.
- Finish the setup in [Conventions](../conventions.md).

## Steps

1. Create the curator role with `createChildRoles`. The parent role decides who can change curators later. Parent `0` leaves that to Cap's `ADMIN`.
2. Create the vault with `createUnderwriter`.
3. Appoint the allocator. Read the role that controls `allocate`, then grant it.
4. Open deposits to everyone, or grant the role that controls `deposit` to chosen addresses.
5. Set your fee, if you charge one. It can be up to 50% of the premium the vault collects.

{% tabs %}
{% tab title="cast" %}
```bash
# 1. Curator role. The dry run returns the ID that the transaction will assign
CURATOR_ROLE=$(cast call $REGISTRY "createChildRoles(uint64,address[][])(uint64[])" 0 "[[$ME]]" --from $ME --rpc-url $RPC | tr -d '[]' | cut -d' ' -f1)
cast send $REGISTRY "createChildRoles(uint64,address[][])" 0 "[[$ME]]" --rpc-url $RPC --account $ACCOUNT

# 2. Vault. The newest vault is last in the list
cast send $REGISTRY "createUnderwriter(address,string,string,uint64)" $ASSET "Example Vault" "exWETH" $CURATOR_ROLE --rpc-url $RPC --account $ACCOUNT
COUNT=$(cast call $REGISTRY "underwritersLength()(uint256)" --rpc-url $RPC)
VAULT=$(cast call $REGISTRY "underwriters(uint256,uint256)(address[])" $((COUNT - 1)) $COUNT --rpc-url $RPC | tr -d '[]')

# 3. Allocator
ALLOCATOR_ROLE=$(cast call $AM "getTargetFunctionRole(address,bytes4)(uint64)" $VAULT $(cast sig "allocate(address,uint256)") --rpc-url $RPC)
cast send $AM "grantRole(uint64,address,uint32)" $ALLOCATOR_ROLE $ME 0 --rpc-url $RPC --account $ACCOUNT

# 4. Public deposits
cast send $VAULT "setDepositorRole(uint64)" 18446744073709551615 --rpc-url $RPC --account $ACCOUNT

# 5. A 10% curator fee
cast send $VAULT "setCuratorFee(address,uint256)" $ME 100000000000000000000000000 --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { maxUint64, parseAbi, parseEventLogs, parseUnits, toFunctionSelector } from 'viem'
import { account, address, confirm, publicClient, walletClient } from './client'

const registryAbi = parseAbi([
  'function createChildRoles(uint64 parentRoleId, address[][] members) returns (uint64[])',
  'function createUnderwriter(address asset, string name, string symbol, uint64 curatorRole) returns (address)',
  'event CreateChildRoles(uint64 indexed parentRoleId, address[][] members, uint64[] roleIds)',
  'event CreateUnderwriter(address underwriter, address asset, string name, string symbol, uint64 curatorRole)',
])
const vaultAbi = parseAbi(['function setDepositorRole(uint64)', 'function setCuratorFee(address recipient, uint256 rate)'])
const managerAbi = parseAbi([
  'function getTargetFunctionRole(address target, bytes4 selector) view returns (uint64)',
  'function grantRole(uint64 roleId, address account, uint32 executionDelay)',
])
const registry = { address: address('REGISTRY'), abi: registryAbi } as const
const manager = { address: address('AM'), abi: managerAbi } as const

// 1. Curator role
const roles = await confirm(await walletClient.writeContract({
  ...registry, functionName: 'createChildRoles', args: [0n, [[account.address]]],
}))
const curatorRole = parseEventLogs({ abi: registryAbi, eventName: 'CreateChildRoles', logs: roles.logs })[0].args.roleIds[0]

// 2. Vault
const created = await confirm(await walletClient.writeContract({
  ...registry, functionName: 'createUnderwriter', args: [address('ASSET'), 'Example Vault', 'exWETH', curatorRole],
}))
const vault = parseEventLogs({ abi: registryAbi, eventName: 'CreateUnderwriter', logs: created.logs })[0].args.underwriter

// 3. Allocator
const allocatorRole = await publicClient.readContract({
  ...manager, functionName: 'getTargetFunctionRole', args: [vault, toFunctionSelector('allocate(address,uint256)')],
})
await confirm(await walletClient.writeContract({
  ...manager, functionName: 'grantRole', args: [allocatorRole, account.address, 0],
}))

// 4. Public deposits
await confirm(await walletClient.writeContract({
  address: vault, abi: vaultAbi, functionName: 'setDepositorRole', args: [maxUint64],
}))

// 5. A 10% curator fee
await confirm(await walletClient.writeContract({
  address: vault, abi: vaultAbi, functionName: 'setCuratorFee', args: [account.address, parseUnits('0.1', 27)],
}))
console.log({ vault })
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IRegistry {
    function createChildRoles(uint64 parentRoleId, address[][] calldata members)
        external
        returns (uint64[] memory roleIds);
    function createUnderwriter(address asset, string calldata name, string calldata symbol, uint64 curatorRole)
        external
        returns (address vault);
}

interface IAccessManager {
    function getTargetFunctionRole(address target, bytes4 selector) external view returns (uint64);
    function grantRole(uint64 roleId, address account, uint32 executionDelay) external;
}

interface IVault {
    function setDepositorRole(uint64 roleId) external;
    function setCuratorFee(address recipient, uint256 rate) external;
    function allocate(address tranche, uint256 assets) external;
}

contract VaultCreator {
    IRegistry public immutable registry;
    IAccessManager public immutable manager;

    constructor(IRegistry registry_, IAccessManager manager_) {
        registry = registry_;
        manager = manager_;
    }

    /// Creates a vault with public deposits and a 10% fee. This contract must hold WHITELISTED
    /// and becomes a curator together with `curator`
    function create(address asset, string calldata name, string calldata symbol, address curator, address allocator)
        external
        returns (address vault)
    {
        address[][] memory members = new address[][](1);
        members[0] = new address[](2);
        members[0][0] = curator;
        members[0][1] = address(this);
        uint64 curatorRole = registry.createChildRoles(0, members)[0];

        vault = registry.createUnderwriter(asset, name, symbol, curatorRole);
        manager.grantRole(manager.getTargetFunctionRole(vault, IVault.allocate.selector), allocator, 0);
        IVault(vault).setDepositorRole(type(uint64).max);
        IVault(vault).setCuratorFee(curator, 0.1e27);
    }
}
```
{% endtab %}
{% endtabs %}

## Verify

```bash
cast call $REGISTRY "isUnderwriter(address)(bool)" $VAULT --rpc-url $RPC
cast call $VAULT "maxDeposit(address)(uint256)" $ME --rpc-url $RPC
```

The first call returns `true`. The second returns a number above zero when deposits are open.

## Troubleshooting

| Error | Fix |
| --- | --- |
| `AccessManagedUnauthorized` on the `Registry` | Your address does not hold `WHITELISTED` |
| `OperatorNotAssigned` | The curator role was not created by the `Registry` |
| `StablecoinCollateral` | cUSD cannot be a vault's asset |
| `InvalidCuratorFee` | The rate is above `500000000000000000000000000`, which is 50% |
| `CuratorFeeRecipientRequired` | A fee above zero needs a recipient |

## Related

- [How to allocate capital](allocate-capital.md)
- [Vaults](../../concepts/vaults.md)
