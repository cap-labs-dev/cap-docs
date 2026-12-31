---
description: Move a vault's collateral into and out of tranches.
---

# How to allocate capital

**In code:** Vault = `Underwriter` · Recorded value = `debt(address tranche)`

Move a vault's collateral into a tranche, or bring it back. The curator lists the tranche, the facility owner admits the vault, and the allocator moves the collateral.

## Before you begin

- [Create a vault](create-vault.md) and have collateral in it.
- Hold the curator role to list a tranche, and the allocator role to move collateral.
- Ask the facility owner to admit the vault. They grant the tranche's depositor role to the vault's address, as in step 5 of [How to open a facility](open-facility.md).
- Finish the setup in [Conventions](../conventions.md).

## Allocate to a tranche

1. As the curator, list the tranche with `addTranche`. The vault opts in to its premium.
2. As the allocator, call `allocate` with an amount of idle collateral.
3. Optional: call `setDefaultTranche`, so new deposits go there automatically.

{% tabs %}
{% tab title="cast" %}
```bash
ASSETS=100000000000000000000 # 100 WETH

cast send $VAULT "addTranche(address)" $TRANCHE --rpc-url $RPC --account $ACCOUNT
cast send $VAULT "allocate(address,uint256)" $TRANCHE $ASSETS --rpc-url $RPC --account $ACCOUNT
cast send $VAULT "setDefaultTranche(address)" $TRANCHE --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { parseAbi, parseUnits } from 'viem'
import { address, confirm, walletClient } from './client'

const vault = {
  address: address('VAULT'),
  abi: parseAbi([
    'function addTranche(address tranche)',
    'function allocate(address tranche, uint256 assets)',
    'function setDefaultTranche(address tranche)',
  ]),
} as const
const tranche = address('TRANCHE')

await confirm(await walletClient.writeContract({ ...vault, functionName: 'addTranche', args: [tranche] }))
await confirm(await walletClient.writeContract({
  ...vault, functionName: 'allocate', args: [tranche, parseUnits('100', 18)],
}))
await confirm(await walletClient.writeContract({ ...vault, functionName: 'setDefaultTranche', args: [tranche] }))
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IVault {
    function addTranche(address tranche) external;
    function allocate(address tranche, uint256 assets) external;
}

contract Allocator {
    /// Lists a tranche and funds it. This contract must hold the curator and allocator roles
    function listAndAllocate(IVault vault, address tranche, uint256 assets) external {
        vault.addTranche(tranche);
        vault.allocate(tranche, assets);
    }
}
```
{% endtab %}
{% endtabs %}

New deposits stay idle if there is no default tranche. Vault depositors can withdraw instantly only from idle collateral, so keep some idle if you expect withdrawals.

## Bring collateral back

1. Call `deallocate` with tranche shares. It fills up to the instant limit and returns the shares it filled.
2. Queue the rest with `deallocateAsync`, which returns a request ID.
3. When the request is claimable, call `finalizeDeallocateAsync`.

{% tabs %}
{% tab title="cast" %}
```bash
SHARES=40000000000000000000 # 40 tranche shares, taken back now
QUEUED=10000000000000000000 # 10 tranche shares, queued

cast send $VAULT "deallocate(address,uint256)" $TRANCHE $SHARES --rpc-url $RPC --account $ACCOUNT

# The dry run returns the request ID that the transaction will assign
ID=$(cast call $VAULT "deallocateAsync(address,uint256)(uint256)" $TRANCHE $QUEUED --from $ME --rpc-url $RPC)
cast send $VAULT "deallocateAsync(address,uint256)" $TRANCHE $QUEUED --rpc-url $RPC --account $ACCOUNT
cast call $TRANCHE "claimableRedeemRequest(uint256,address)(uint256)" $ID $VAULT --rpc-url $RPC
cast send $VAULT "finalizeDeallocateAsync(address,uint256,uint256)" $TRANCHE $ID $QUEUED --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { parseAbi, parseEventLogs, parseUnits } from 'viem'
import { address, confirm, publicClient, walletClient } from './client'

const vaultAbi = parseAbi([
  'function deallocate(address tranche, uint256 shares) returns (uint256)',
  'function deallocateAsync(address tranche, uint256 shares) returns (uint256)',
  'function finalizeDeallocateAsync(address tranche, uint256 requestId, uint256 shares)',
  'event RequestedRedeem(address indexed tranche, uint256 shares, uint256 requestId)',
])
const vault = { address: address('VAULT'), abi: vaultAbi } as const
const tranche = address('TRANCHE')
const queued = parseUnits('10', 18)

await confirm(await walletClient.writeContract({
  ...vault, functionName: 'deallocate', args: [tranche, parseUnits('40', 18)],
}))
const receipt = await confirm(await walletClient.writeContract({
  ...vault, functionName: 'deallocateAsync', args: [tranche, queued],
}))
const { requestId } = parseEventLogs({ abi: vaultAbi, eventName: 'RequestedRedeem', logs: receipt.logs })[0].args

const claimable = await publicClient.readContract({
  address: tranche, abi: parseAbi(['function claimableRedeemRequest(uint256, address) view returns (uint256)']),
  functionName: 'claimableRedeemRequest', args: [requestId, vault.address],
})
if (claimable >= queued) {
  await confirm(await walletClient.writeContract({
    ...vault, functionName: 'finalizeDeallocateAsync', args: [tranche, requestId, queued],
  }))
}
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IVault {
    function deallocate(address tranche, uint256 shares) external returns (uint256 deallocated);
    function deallocateAsync(address tranche, uint256 shares) external returns (uint256 requestId);
}

contract Deallocator {
    /// Takes back what it can now and queues the rest. This contract must hold the allocator role
    function withdraw(IVault vault, address tranche, uint256 shares) external returns (uint256 requestId) {
        uint256 filled = vault.deallocate(tranche, shares);
        if (filled < shares) requestId = vault.deallocateAsync(tranche, shares - filled);
    }
}
```
{% endtab %}
{% endtabs %}

## Verify

Read the vault's recorded value for the position.

```bash
cast call $VAULT "debt(address)(uint256)" $TRANCHE --rpc-url $RPC
```

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `NotRegisteredTranche` | The curator has not listed the tranche |
| `InvalidTranche` | The address is not a Cap tranche, or holds a different asset |
| `AccessManagedUnauthorized` | Either you lack the vault role, or the facility owner has not admitted the vault to the tranche |
| `deallocate` returns 0 | Debt locks the collateral. Queue it instead |
| `UnknownQueuedRequest` | You asked to finalize more shares than the request holds |
| You want no default tranche | `setDefaultTranche` cannot clear it. Remove the tranche with `removeTranche`, then add it again |

## Related

- [Vault contract](../contracts/vault.md)
- [Withdrawals](../../concepts/withdrawals.md)
