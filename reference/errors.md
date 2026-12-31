---
description: Error names, selectors and causes.
---

# Errors

When a call fails, match its error name or 4-byte selector here. If your tool shows only raw data, the selector is the first 10 characters, including `0x`.

## Access

| Error | Selector | Cause |
| --- | --- | --- |
| `AccessManagedUnauthorized(address)` | `0x068ca9d8` | The caller does not hold the required role |
| `AccessManagerUnauthorizedAccount(address,uint64)` | `0xf07e038f` | The caller does not administer the role it tried to change |
| `OperatorNotAssigned()` | `0x4940887c` | The role ID was not created by the `Registry` |
| `NotOperatorRole()` | `0x090afb71` | The role is a protocol role, and an operator role is needed |
| `PublicRole()` | `0xd5830dfa` | The public role cannot be used here |
| `UnknownInstance()` | `0x40787918` | Only a facility, tranche or vault can make this call |
| `UnknownMarket()` | `0xd8ac9325` | The address is not a Cap facility |

## Borrowing and repaying

| Error | Selector | Cause |
| --- | --- | --- |
| `InsufficientLiquidity()` | `0xbb55fd27` | The draw or extension, with its premium, exceeds available credit |
| `PremiumExceedsLimit(uint256,uint256)` | `0xe8cb9051` | The premium is above `maxPremium` |
| `InvalidPrincipal()` | `0xdfee2c0b` | The principal is 0 |
| `InvalidAmount()` | `0x2c5211c6` | The amount is 0, or there is nothing left to repay or write off |
| `InvalidScaledAmount()` | `0x19606728` | The amount is too small to change the debt |
| `InvalidTerm()` | `0x559bd019` | The term is outside the facility's limits |
| `LoanNotFound(uint256)` | `0x806b2c5e` | No loan has this ID |
| `LoanClosed(uint256)` | `0x50d3f9b8` | The loan is already repaid |
| `LoanExpired()` | `0x5dc919ca` | `borrowMore` was called on an expired loan |
| `StillInGracePeriod()` | `0x7f8de3c1` | `extendAdmin` was called before the grace period ended |
| `Defaulted()` | `0x46b9cd48` | The facility has debt marked as defaulted |
| `InvalidPrice()` | `0x00bfc921` | No valid collateral price is available |

## Liquidation and losses

| Error | Selector | Cause |
| --- | --- | --- |
| `Healthy()` | `0xda1dae0c` | Health is at least 1 and no debt is marked as defaulted |
| `Unhealthy()` | `0x7db7a074` | Health is below 1, or would be after this change |
| `InvalidLoanIds()` | `0x3ed42db4` | Loan IDs are not in ascending order, or repeat |
| `ExceedsUnrecoverableDebt()` | `0x0fc96fb8` | The write-off is larger than the debt that collateral cannot repay |
| `NoBadDebt()` | `0x38b13f8d` | There is no bad debt to cover |
| `BadDebtExceedsSupply()` | `0x820fc5b4` | The loss is larger than the supply that can bear it |

## Deposits and withdrawals

| Error | Selector | Cause |
| --- | --- | --- |
| `ERC4626ExceededMaxDeposit(address,uint256,uint256)` | `0x79012fb2` | Deposits are closed or paused |
| `ERC4626ExceededMaxMint(address,uint256,uint256)` | `0x284ff667` | The same, for `mint` |
| `ERC4626ExceededMaxRedeem(address,uint256,uint256)` | `0xb94abeec` | The amount is above what is available or claimable now, or the request ID is not yours |
| `ERC4626ExceededMaxWithdraw(address,uint256,uint256)` | `0xfe9cceec` | The same, for an asset amount |
| `PreviewNotSupported()` | `0x8d1da422` | `previewRedeem` or `previewWithdraw` was called on cUSD, a tranche or a vault |
| `NotAuthorized(address)` | `0x4a0bfec1` | The caller is not the request's controller or operator |
| `RedeemRequestNotFound(uint256,address)` | `0x07142676` | The request to transfer is closed or does not exist. Claims on such a request usually fail with `ERC4626ExceededMaxRedeem` |
| `InexactPayout(uint256,uint256)` | `0x312484d0` | The exact asset amount cannot be paid. Use `redeem` with shares |
| `IncompleteClaim(uint256,uint256)` | `0x48b53416` | The claim could not use every share it needed |
| `ZeroShares()` | `0x9811e0c7` | The amount is too small, or is 0 |
| `ZeroAddress()` | `0xd92e233d` | An address argument is the zero address |
| `DepositBelowSeed(uint256,uint256)` | `0x1c6c41d9` | The first deposit into stcUSD is too small |
| `FirstDepositTooSmall(uint256,uint256)` | `0x97744197` | The first deposit into a vault is too small |
| `UnderwriterKilled()` | `0x1f36a626` | The vault is retired or below its retirement threshold |
| `EnforcedPause()` | `0xd93c0665` | cUSD is paused, so a loan cannot be drawn or repaid. Deposits fail with `ERC4626ExceededMaxDeposit` instead |

## Facility and vault settings

| Error | Selector | Cause |
| --- | --- | --- |
| `InvalidLoanToValue()` | `0x43e47d75` | Loan-to-value plus buffer exceeds the liquidation threshold |
| `InvalidTrancheWeightsTotal()` | `0x9a6972d8` | Weights do not total `1e27` |
| `InvalidTrancheCount()` | `0x6cab3e96` | The number of weights does not match the number of tranches |
| `TrancheAssetsMismatch()` | `0xcea8ff95` | Assets and weights have different lengths |
| `TooManyTranches()` | `0xe88e6652` | A facility can have 10 tranches |
| `TrancheNotSet()` | `0xc7896cf2` | The tranche does not belong to the facility |
| `TrancheAlreadySet()` | `0xe8ce7222` | The tranche is already on the facility |
| `Undercovered()` | `0x505a119f` | The remaining tranches cannot back the debt |
| `InvalidMarket()` | `0x9db8d5b1` | The tranche belongs to another facility, or the caller is not its facility |
| `InvalidTermLimits()` | `0x3024e33d` | The maximum term is above 730 days, or the minimum is above the maximum or below the grace period |
| `InvalidGrace()` | `0x795ee5af` | The grace period is above 7 days |
| `UnconfiguredAsset()` | `0x552a0531` | The asset has no risk settings |
| `StablecoinCollateral()` | `0x22e85d1b` | cUSD cannot be collateral |
| `NotRegisteredTranche()` | `0xff1fe655` | The vault has not listed the tranche |
| `InvalidTranche()` | `0xc8fea096` | The address is not a Cap tranche, or holds a different asset |
| `UnknownTranche()` | `0xdd0fb730` | The address is not a Cap tranche |
| `UnknownQueuedRequest()` | `0xfff34a75` | The vault has fewer shares queued under this request |
| `InvalidCuratorFee()` | `0xb4adb545` | The curator fee is above 50% |
| `CuratorFeeRecipientRequired()` | `0xf441c17e` | A curator fee needs a recipient |
| `InvalidVestingPeriod()` | `0xca6075df` | The vesting period is 0 or too long |
| `RemainderStillClaimable()` | `0x98700b80` | Holders can still earn this premium |

## Protocol settings

| Error | Selector | Cause |
| --- | --- | --- |
| `PriceError(address)` | `0x0e52a7d0` | The asset has no usable price |
| `InvalidRate()` | `0x6a43f8d1` | The rate is above the maximum |
| `InvalidMultiplier()` | `0x6f12f3dc` | The multiplier is out of range |
| `InvalidSlopes()` | `0x3bf150f9` | The rate curve is out of range |
| `InvalidAveragingPeriod()` | `0xd4ec9c47` | The averaging period is out of range |
| `InvalidLiquidationThreshold()` | `0x3e51d2c0` | The liquidation threshold is out of range |
| `InvalidLiquidationBonus()` | `0x54198c1c` | The liquidation bonus is out of range |
| `InvalidBuffer()` | `0x81e06a2b` | The buffer is below 10%, or not below the liquidation threshold |
| `InvalidTargetHealth()` | `0x9ca1aa95` | Target health is out of range |
| `InvalidFeeRate()` | `0x56d69198` | A protocol fee rate is above 50% |
| `FeeReceiverRequired()` | `0xa24d0e0c` | A protocol fee needs a receiver |
| `InvalidRange()` | `0x561ce9bb` | A list was read with its start after its end |
| `UnsupportedDecimals()` | `0xd4f1d302` | The asset has more than 18 decimals |

## Token errors

cUSD, stcUSD, tranche shares and vault shares use the standard OpenZeppelin ERC-20 errors. `ERC20InsufficientBalance` means the account holds too little, and `ERC20InsufficientAllowance` means an approval is missing. USDC and other collateral tokens use their own errors.

## Decode an error

`cast` looks up a selector in a public signature database. This example decodes `Healthy()`.

```bash
cast 4byte 0xda1dae0c
```

## See also

- [Permissions](permissions.md)
- [Integration guides](../developers/guides/README.md), each with a troubleshooting table
