---
description: Reference for Tranche, which holds collateral for one facility.
---

# Tranche contract

**In code:** Capital cap = `maxCapital` · Retired = `killed`

`Tranche` holds one collateral asset for one facility. Deposits follow ERC-4626 and withdrawals follow ERC-7540. For opting in, claiming and redeeming, see [Shared functions](shared-functions.md).

## Write functions

| Function | Caller | Effect |
| --- | --- | --- |
| `deposit(uint256 _assets, address _receiver)` | Admitted depositors, or anyone if public | Adds collateral and returns the shares minted |
| `mint(uint256 _shares, address _receiver)` | Admitted depositors, or anyone if public | Mints an exact share amount and returns the collateral taken |
| `setDepositorRole(uint64 roleId)` | Facility owner | `type(uint64).max` opens deposits to everyone |
| `setMaxCapital(uint256 _maxCapital)` | Governor | Caps the USD value that counts toward credit |
| `setVestingPeriod(uint256 period)` | Governor | Changes how fast premium vests |
| `recoverRemainder(address recipient)` | Governor | Recovers unclaimable premium from a retired tranche |

The facility calls `slash(uint256 value, address recipient)` in a liquidation, `retire()` when the tranche is removed, and `fund(uint256 premium)` to pay premium.

## View functions

| Function | Returns |
| --- | --- |
| `market()` | The facility it belongs to |
| `asset()` | The collateral token |
| `totalCapital()` | USD value of all collateral |
| `activeCapital()` | USD value without queued shares |
| `maxCapital()` | The capital cap in USD, with 18 decimals |
| `capitalLimit()` | The lower of `activeCapital()` and `maxCapital()` |
| `unlockedSupply()` | Shares not locked by debt, before the queue is counted |
| `convertToAssets(uint256 shares)` | Collateral behind an amount of shares |
| `killed()` | Whether it is retired |

## Notes

- Premium is paid separately in cUSD, so `convertToAssets` leaves it out.
- `maxDeposit` shows whether deposits are open. It does not check the depositor list.
- If the collateral has no valid price and the facility has debt that locks the tranche, `unlockedSupply()` returns 0.

## Example

Read how much of a tranche's collateral counts toward credit.

```bash
cast call $TRANCHE "capitalLimit()(uint256)" --rpc-url $RPC
```

## See also

- [How to provide collateral](../guides/provide-collateral.md)
- [Tranches](../../concepts/tranches.md)
- [Tranche events](../../reference/events.md#tranches)
