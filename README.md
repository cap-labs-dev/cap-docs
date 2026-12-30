---
description: A credit protocol for dollars
---

# Introduction

Cap is a credit protocol for dollars. Lenders supply USDC. Borrowers draw loans against collateral that other parties post on their behalf, and the premium they pay is shared between lenders and collateral providers.

## Find your role

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Lender</strong></td><td>Deposit USDC, hold cUSD or stcUSD, and earn from the premium borrowers pay.</td><td><a href="overview/lending-on-cap.md">lending-on-cap.md</a></td></tr><tr><td><strong>Collateral provider</strong></td><td>Back loans with assets such as WETH. You earn premium and take losses first.</td><td><a href="overview/lending-on-cap.md#ways-to-provide-collateral">lending-on-cap.md</a></td></tr><tr><td><strong>Borrower</strong></td><td>Draw cUSD from a facility and redeem it for USDC.</td><td></td></tr><tr><td><strong>Facility owner</strong></td><td>Open a facility, set its terms, and choose who can borrow and who can provide collateral.</td><td></td></tr><tr><td><strong>Curator</strong></td><td>Run a vault that spreads collateral across facilities, with an optional fee.</td><td></td></tr><tr><td><strong>Developer</strong></td><td>Integrate cUSD, stcUSD, facilities and vaults.</td><td></td></tr></tbody></table>

## How a loan works

1. A facility owner opens a facility and admits a borrower. A facility is a credit line with its own collateral and terms.
2. Collateral providers fund the facility's tranches, either directly or through a vault.
3. The borrower draws cUSD against that collateral. It can redeem the cUSD for USDC.
4. The borrower is charged premium in cUSD. One part goes to lenders and the other to collateral providers.
5. If the facility's health falls below 1, an approved liquidator can repay debt and take collateral. The most junior tranche pays first.

## Who does what

| Role | What they do | What they get |
| --- | --- | --- |
| Lender | Holds cUSD or stcUSD | The liquidity premium |
| Collateral provider | Deposits into a tranche or vault and takes losses first | The underwriting premium |
| Borrower | Draws cUSD from a facility | Credit without having to post its own collateral |
| Facility owner | Opens a facility and sets its terms | Control over who borrows and who provides collateral |
| Curator | Chooses which tranches a vault can use | An optional fee, up to 50% of the premium the vault collects |
| Allocator | Moves a vault's collateral between those tranches | No fee in the contracts |

Cap approves the addresses that can create facilities and vaults, and the liquidators. It also sets the liquidity rate, collateral risk limits and price sources.

## Before you start

Read [Risks](overview/risks.md) before depositing. If you used Cap before v2, [What's new in v2](overview/whats-new-in-v2.md) explains what changed and who needs to act.
