---
description: Every event the Cap contracts emit, with indexed fields.
---

# Events

This page lists the events that Cap's contracts emit, grouped by contract. Amounts use the units on the [Conventions](../developers/conventions.md) page.

Facilities, tranches and vaults are created over time, so start an indexer from the `Registry` events and add each new address.

## Registry

| Event | Emitted when |
| --- | --- |
| `CreateMarket(address market, address[] assets, string name, uint64 marketOwnerRole, address[] tranches)` | A facility is created |
| `CreateTranche(address indexed market, address tranche, address asset, uint64 marketOwnerRole, uint64 depositorRole)` | A tranche is created, with its facility or later |
| `CreateUnderwriter(address underwriter, address asset, string name, string symbol, uint64 curatorRole)` | A vault is created |
| `CreateChildRoles(uint64 indexed parentRoleId, address[][] members, uint64[] roleIds)` | Operator roles are created |
| `SetBorrowerRole(address indexed market, uint64 indexed roleId)` | A facility points borrowing at a role |
| `SetMarketOwnerRole(address indexed market, uint64 indexed oldRoleId, uint64 indexed roleId)` | A facility gets a new owner role |
| `SetDepositorRole(address indexed target, uint64 indexed roleId)` | A tranche or vault points deposits at a role |
| `SetAllocatorRole(address indexed underwriter, uint64 indexed roleId)` | A vault points allocation at a role |
| `SetProtocolFee(address indexed receiver, uint256 liquidityFeeRate, uint256 underwriterFeeRate)` | The protocol fee changes |

## Facilities

Both facility types emit these.

| Event | Emitted when |
| --- | --- |
| `Borrow(address recipient, uint256 principal)` | cUSD is drawn |
| `Repay(address caller, uint256 amount)` | Debt is repaid. `caller` is the payer |
| `Liquidate(address caller, address recipient, uint256 repaid, uint256 valueSlashed)` | Debt is repaid in a liquidation. `valueSlashed` is the USD value of collateral taken |
| `WriteOff(address indexed caller, uint256 amount, uint256 remainingDebt)` | Unrecoverable debt moves to bad debt |
| `ChargeLiquidityPremium(uint256 premium)` | cUSD holders are paid. One charge can emit this twice, if tranches could not earn their share |
| `ChargeUnderwriterPremium(address indexed recipient, uint256 premium)` | A tranche is paid. `recipient` is the tranche |
| `ChargeProtocolFee(address indexed receiver, uint256 liquidityFee, uint256 underwriterFee)` | The protocol fee is taken from a charge |
| `IncreaseDefaulted(uint256 amount)` | Debt is marked as defaulted |
| `ReduceDefaulted(uint256 amount)` | Defaulted debt is unmarked or repaid |
| `SetTranche(address indexed tranche, uint256 weight, uint256 index)` | A tranche or its weight changes. `index` 0 is the senior tranche |
| `RemoveTranche(address indexed tranche)` | A tranche is removed |
| `SetLoanToValue(uint256 loanToValue)` | Loan-to-value changes |
| `SetUnderwriterRate(uint256 rate)` | The underwriting rate changes |
| `SetMarketMultiplier(uint256 multiplier)` | The facility multiplier changes |
| `SetBuffer(uint256 buffer)` | The buffer changes |
| `SetTargetHealth(uint256 targetHealth)` | Target health changes |

Premium events report net amounts, after the protocol fee. Add `ChargeProtocolFee` to get what the borrower paid.

### Floating facilities only

| Event | Emitted when |
| --- | --- |
| `PremiumIndexUpdated(uint256 liquidityIndex, uint256 underwriterIndex)` | Accrued premium is charged |

### Fixed-term facilities only

These carry the loan ID.

| Event | Emitted when |
| --- | --- |
| `BorrowFixed(uint256 indexed id, address indexed recipient, uint256 term, uint256 principal, uint256 premium)` | A loan opens |
| `BorrowMoreFixed(uint256 indexed id, address indexed recipient, uint256 term, uint256 principal, uint256 premium)` | An open loan is increased. `term` is the time remaining |
| `ExtendFixed(uint256 indexed id, uint256 extension, uint256 premium)` | A loan is extended |
| `RepayFixed(uint256 indexed id, uint256 repaid)` | A loan is repaid in part or in full |
| `LiquidateFixed(uint256 indexed id, address indexed sender, address indexed recipient, uint256 amount, uint256 valueSlashed)` | A loan is repaid in a liquidation. Emitted once per loan |
| `WriteOffFixed(uint256 indexed id, uint256 amount, uint256 remainingDebt)` | A loan is written off |
| `SetTermLimits(uint256 maximumTermLimit, uint256 minimumTermLimit)` | Term limits change |

A fixed-term facility emits the shared event and the loan event for the same action. For example, one draw emits `Borrow` and `BorrowFixed`. Count one of them, or your totals will double.

## cUSD

| Event | Emitted when |
| --- | --- |
| `MintCreditBacked(address indexed to, uint256 amount)` | cUSD is minted for a loan, tranche premium or protocol fee |
| `BurnCreditBacked(address indexed from, uint256 amount)` | cUSD is burned by a repayment or liquidation |
| `Invested(address indexed reserveVault, uint256 assets)` | USDC moves to the reserve vault |
| `Recalled(address indexed reserveVault, uint256 assets)` | USDC returns from the reserve vault |
| `SetReserveVault(address indexed previousVault, address indexed newVault)` | The reserve vault changes |
| `BadDebtRecognizedInReserve(uint256 amount)` | A reserve loss is recorded |
| `BadDebtRecognizedInCredit(address indexed market, uint256 amount)` | A facility writes off debt |
| `BadDebtReduced(address indexed owner, uint256 amount)` | A redemption below par absorbs bad debt |
| `BadDebtCovered(address indexed payer, uint256 amount)` | Someone burns cUSD to cover bad debt |

cUSD also emits `Paused(address account)` and `Unpaused(address account)`.

## Tranches

| Event | Emitted when |
| --- | --- |
| `Slashed(address indexed recipient, uint256 assets, uint256 value)` | A liquidation takes collateral. `assets` is in the collateral token and `value` in USD |
| `SetMaxCapital(uint256 maxCapital)` | The capital cap changes |
| `Killed()` | The tranche is retired |

## Vaults

| Event | Emitted when |
| --- | --- |
| `AddTranche(address indexed tranche)` | A tranche is listed |
| `RemoveTranche(address indexed tranche)` | A tranche is taken off the list |
| `SetDefaultTranche(address tranche)` | The default tranche changes. The zero address means none |
| `Allocated(address indexed tranche, uint256 assets)` | Collateral moves into a tranche |
| `Deallocated(address indexed tranche, uint256 assets)` | Collateral returns from a tranche |
| `RequestedRedeem(address indexed tranche, uint256 shares, uint256 requestId)` | A withdrawal from a tranche is queued |
| `Reported(address indexed tranche, uint256 reward, uint256 gain, uint256 loss)` | A position is reported. `reward` is the premium collected |
| `Gain(address indexed tranche, uint256 amount)` | A position is revalued upwards |
| `Loss(address indexed tranche, uint256 amount)` | A position is revalued downwards |
| `ChargeCuratorFee(address indexed tranche, address indexed recipient, uint256 fee)` | The curator fee is taken from collected premium |
| `SetCuratorFee(address indexed recipient, uint256 rate)` | The curator fee changes |

Vaults also emit `Killed()` when they retire.

## Premium and withdrawals

cUSD, tranches and vaults emit these.

| Event | Emitted when |
| --- | --- |
| `Fund(address indexed source, uint256 amount)` | Premium is added and starts to vest |
| `PremiumAccrued(uint256 perShare, uint256 remainder, uint256 staked)` | Vested premium is shared among earning shares |
| `Claimed(address indexed user, address indexed recipient, uint256 amount)` | A holder claims premium |
| `OptIn(address indexed account)` | A holder starts earning |
| `OptOut(address indexed account)` | A holder stops earning |
| `SetVestingPeriod(uint256 period)` | The vesting period changes |
| `RecoverRemainder(address indexed recipient, uint256 amount)` | Unclaimable premium is recovered |
| `RedeemRequest(address indexed controller, address indexed owner, uint256 indexed requestId, address sender, uint256 shares)` | Shares are queued |
| `RedeemRequestConsumed(uint256 indexed requestId, address indexed controller, uint256 shares, uint256 remainingShares)` | A request is claimed in part or in full |
| `TransferRequest(address indexed from, address indexed to, uint256 indexed requestId)` | A request moves to another controller |
| `OperatorSet(address indexed controller, address indexed operator, bool approved)` | A controller approves or removes an operator |

They also emit the standard ERC-4626 `Deposit` and `Withdraw` events and the ERC-20 `Transfer` and `Approval` events.

## Rates and prices

| Event | Emitted when |
| --- | --- |
| `LiquidityRateUpdated(uint256 ratePerYear, uint256 index)` | The liquidity rate is refreshed |
| `UnderwriterIndexUpdated(address indexed market, uint256 index)` | A facility's underwriting index is refreshed |
| `UpdateUnderwriterRate(address indexed market, uint256 rate)` | A facility's underwriting rate changes |
| `SetLiquiditySlopes((uint256,uint256,uint256,uint256) slopes)` | The rate curve changes |
| `SetTermMultiplierSlope(uint256 slope)` | Term pricing changes |
| `SetAssetRisk(address indexed asset, uint256 liquidationThreshold, uint256 liquidationBonus)` | An asset's liquidation threshold or bonus changes |
| `SetAveragingPeriod(uint256 averagingPeriod)` | The averaging period changes |

`InterestRateModel` also emits `SetBuffer` and `SetTargetHealth` when the defaults for new facilities change.

`Oracle` emits one event of its own:

| Event | Emitted when |
| --- | --- |
| `SetSource(address indexed asset, ((address,bytes,uint256),(address,bytes,uint256))[] sources)` | An asset's price sources change |

## See also

- [How to read protocol data](../developers/guides/read-protocol-data.md)
- [Contract reference](../developers/contracts/README.md)
