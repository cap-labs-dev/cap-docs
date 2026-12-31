---
description: Reference for Underwriter, the contract behind each v2 vault.
---

# Vault contract

**In code:** Vault = `Underwriter` · Curator = `curatorRole`

{% hint style="info" %}
In v1, "Vault" was the contract that held the cUSD reserve. For that, see the [cUSD contract](cusd.md).
{% endhint %}

`Underwriter` pools one collateral asset and allocates it to tranches. Deposits follow ERC-4626 and withdrawals follow ERC-7540. For opting in, claiming and redeeming, see [Shared functions](shared-functions.md).

## Write functions

| Function | Caller | Effect |
| --- | --- | --- |
| `deposit(uint256 _assets, address _receiver)` | Admitted depositors, or anyone if public | Adds collateral, and allocates it to the default tranche if one is set |
| `mint(uint256 _shares, address _receiver)` | Admitted depositors, or anyone if public | The same, for an exact share amount |
| `addTranche(address _tranche)` | Curator | Lists a tranche the vault can fund, and opts in to its premium |
| `removeTranche(address _tranche)` | Curator | Takes a tranche off the list. Existing positions stay |
| `setCuratorFee(address _recipient, uint256 _rate)` | Curator | Sets the fee, up to `0.5e27` |
| `setVestingPeriod(uint256 period)` | Curator | Changes how fast collected premium vests |
| `setDepositorRole(uint64 roleId)` | Curator | `type(uint64).max` opens deposits to everyone |
| `setAllocatorRole(uint64 roleId)` | Curator | Points allocation at a different role |
| `allocate(address tranche, uint256 assets)` | Allocator | Deposits idle collateral into a tranche |
| `deallocate(address tranche, uint256 shares)` | Allocator | Withdraws up to the instant limit and returns the shares filled |
| `deallocateAsync(address tranche, uint256 shares)` | Allocator | Queues a withdrawal and returns its request ID |
| `finalizeDeallocateAsync(address tranche, uint256 requestId, uint256 shares)` | Allocator | Completes a queued withdrawal |
| `setDefaultTranche(address tranche)` | Allocator | Sends new deposits to a listed tranche |
| `report(address _tranche)` | Keeper | Revalues a position and collects its premium |
| `recoverRemainder(address recipient)` | Governor | Recovers unclaimable premium from a retired vault |

## View functions

| Function | Returns |
| --- | --- |
| `totalAssets()` | Idle collateral plus the recorded value of positions |
| `debt(address tranche)`, `totalDebt()` | Recorded value of one position, or all of them |
| `registeredTranches()` | Tranches the vault can fund |
| `defaultTranche()` | Where new deposits go. The zero address means they stay idle |
| `queuedShares(address tranche)` | Tranche shares waiting to be withdrawn |
| `lastReported()` | When a position was last reported |
| `curatorFeeRate()`, `curatorFeeRecipient()` | Current fee settings |
| `killed()` | Whether the vault is retired |

## Notes

- `debt` here is an asset of the vault: the recorded value of what it has placed in a tranche. It is not money the vault owes.
- `addTranche` accepts only tranches that the `Registry` created and that hold the vault's asset. The facility owner must also admit the vault.
- The first deposit must be at least 100,000 of the token's smallest units, which is 0.001 WBTC.
- `maxDeposit` returns 0 in two cases. The vault is retired or worth less than its retirement threshold, or its default tranche is retired or no longer admits the vault.
- `setDefaultTranche` cannot clear the default. Remove the tranche and add it again.
- Use `previewDeposit` for deposit quotes. It values the default tranche live, while `convertToShares` uses the recorded value.

## Example

Read the recorded value of a position.

```bash
cast call $VAULT "debt(address)(uint256)" $TRANCHE --rpc-url $RPC
```

## See also

- [How to create a vault](../guides/create-vault.md) and [How to allocate capital](../guides/allocate-capital.md)
- [Vaults](../../concepts/vaults.md)
- [Vault events](../../reference/events.md#vaults)
