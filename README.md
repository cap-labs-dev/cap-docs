---
description: Cap is a credit protocol for dollars.
---

# What is Cap?

Cap is a credit protocol for dollars. Lenders supply USDC. Borrowers draw loans against collateral that other people post for them. The premium borrowers pay goes to both groups.

## Find your role

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Lender</strong></td><td>Hold cUSD or stcUSD and earn from the premium borrowers pay.</td><td><a href="overview/lending-on-cap.md">lending-on-cap.md</a></td></tr><tr><td><strong>Collateral provider</strong></td><td>Back loans with assets such as WETH. You earn premium and take losses first.</td><td><a href="concepts/tranches.md">tranches.md</a></td></tr><tr><td><strong>Borrower</strong></td><td>Draw cUSD from a facility and redeem it for USDC.</td><td><a href="concepts/loans.md">loans.md</a></td></tr><tr><td><strong>Facility owner</strong></td><td>Open a credit line, set its terms, and choose who can use it.</td><td><a href="concepts/facilities.md">facilities.md</a></td></tr><tr><td><strong>Curator</strong></td><td>Run a vault that spreads collateral across facilities.</td><td><a href="concepts/vaults.md">vaults.md</a></td></tr><tr><td><strong>Developer</strong></td><td>Call the contracts with cast, TypeScript or Solidity.</td><td><a href="developers/guides/README.md">README.md</a></td></tr></tbody></table>

## The problem Cap solves

Most onchain loans require the borrower to lock up more than they borrow. On Cap, a borrower can draw dollars without posting its own collateral. Collateral providers post it instead. They judge the borrower, earn a premium for the risk, and lose first if the loan fails.

That separates two jobs. Lenders supply dollars without assessing each borrower. Collateral providers assess borrowers without supplying dollars.

## How it works

```mermaid
flowchart LR
    L[Lender] -->|USDC| C[cUSD]
    P[Collateral provider] -->|WETH| T[Tranche]
    T -->|backs| F[Facility]
    F -->|cUSD loan| B[Borrower]
    B -->|premium| F
    F -->|liquidity premium| L
    F -->|underwriting premium| P
```

A facility owner opens a facility and admits a borrower. Collateral providers fund its tranches, and the borrower draws cUSD against that collateral. The borrower can redeem the cUSD for USDC.

If the facility's health falls below 1, an approved liquidator can repay debt and take collateral. The most junior tranche pays first.

## Key terms

| Term | Meaning |
| --- | --- |
| [cUSD](concepts/cusd.md) | Cap's dollar token. 1 USDC mints 1 cUSD |
| [stcUSD](concepts/stcusd.md) | Staked cUSD. Its value in cUSD rises as premium vests |
| [Facility](concepts/facilities.md) | A credit line with its own collateral, borrowers and terms |
| [Tranche](concepts/tranches.md) | One layer of a facility's collateral. Junior layers lose first |
| [Vault](concepts/vaults.md) | A pool of collateral that a curator spreads across tranches |
| [Premium](concepts/rates-and-premiums.md) | What borrowers pay, in cUSD |

## Next step

To earn on Cap, read [Lending on Cap](overview/lending-on-cap.md). Read [Risks](overview/risks.md) before you deposit. If you used Cap before v2, see [What's new in v2](overview/whats-new-in-v2.md).
