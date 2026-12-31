---
description: Reference for the Stablecoin contract, which issues cUSD.
---

# cUSD contract

**In code:** cUSD = `Stablecoin`

`Stablecoin` issues cUSD, holds the USDC reserve, and tracks loan-backed supply and bad debt. It is an ERC-20 with permit. Deposits follow ERC-4626 and withdrawals follow ERC-7540. For opting in, claiming and redeeming, see [Shared functions](shared-functions.md).

## Write functions

| Function | Caller | Effect |
| --- | --- | --- |
| `deposit(uint256 assets, address receiver)` | Anyone | Takes USDC, mints cUSD at par and returns the cUSD minted |
| `mint(uint256 shares, address receiver)` | Anyone | Mints an exact cUSD amount and returns the USDC taken |
| `fund(uint256 premium)` | Anyone | Donates USDC as premium for opted-in cUSD holders |
| `coverBadDebt(uint256 _amount)` | Anyone | Burns the caller's cUSD to reduce bad debt. Returns the amount covered |
| `invest(uint256 amount)` | Keeper | Moves USDC from the reserve to the reserve vault |
| `recall(uint256 amount)` | Keeper | Moves USDC back from the reserve vault |
| `setReserveVault(address newReserveVault)` | Governor | Changes the reserve vault. Does not move funds |
| `setVestingPeriod(uint256 period)` | Governor | Changes how fast premium vests |
| `pause()`, `unpause()` | Guardian | Stops or resumes minting and burning |
| `recognizeBadDebtInReserve(uint256 _amount)` | Guardian | Records a loss on the reserve |

Facilities call these four for loan accounting. No other address can.

| Function | Effect |
| --- | --- |
| `mintCreditBacked(address _to, uint256 _amount)` | Mints cUSD for a loan, tranche premium or protocol fee |
| `burnCreditBacked(address _from, uint256 _amount)` | Burns cUSD on repayment |
| `fundCreditBacked(uint256 premium)` | Mints liquidity premium and starts vesting it |
| `recognizeBadDebtInCredit(uint256 _amount)` | Moves unrecoverable debt to bad debt |

## View functions

| Function | Returns |
| --- | --- |
| `creditBackedSupply()` | cUSD minted by loans |
| `badDebt()` | Recorded shortfall |
| `backing()` | Total supply less bad debt |
| `utilizationRate()` | (Credit-backed supply + bad debt) ÷ total supply |
| `supplies()` | The two values behind `utilizationRate()` |
| `unlockedSupply()` | cUSD the reserve can redeem now, before the queue is counted |
| `instantUnlockedSupply()` | The same, after the queue is counted |
| `convertToAssets(uint256 shares)` | USDC paid for an amount of cUSD |
| `reserveVault()` | Current reserve vault |
| `paused()` | Whether minting and burning are stopped |

## Notes

- `totalAssets()` returns `backing()` in USDC units. It includes loans, so it is not the USDC on hand.
- While bad debt is above zero, exits are priced on a curve. Larger amounts get a higher average price. Quote the exact amount with `convertToAssets`. See [Bad debt](../../concepts/liquidation-and-losses.md#bad-debt).
- `previewRedeem` and `previewWithdraw` revert with `PreviewNotSupported`.

## Example

Read utilization, where `1e27` is 100%.

```bash
cast call $CUSD "utilizationRate()(uint256)" --rpc-url $RPC
```

## See also

- [How to deposit USDC for cUSD](../guides/deposit-usdc.md)
- [cUSD events](../../reference/events.md#cusd)
