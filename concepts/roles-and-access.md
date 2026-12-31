---
description: Who can do what on Cap, and who decides.
---

# Roles and access

A role is a permission that lets an address take certain actions. Lending needs no role. Other actions depend on lists kept by the party in charge.

## The problem it solves

Cap's participants carry each other's risk. Collateral providers need to know who can borrow, and facility owners need to know who can deposit. Access lists give each decision to the party that carries it.

## How it works

| Role | What it does | What it gets |
| --- | --- | --- |
| Lender | Holds cUSD or stcUSD | The liquidity premium, on stcUSD or opted-in cUSD |
| Collateral provider | Deposits into a tranche or vault and takes losses first | The underwriting premium |
| Borrower | Draws cUSD from a facility | Credit without posting its own collateral |
| Facility owner | Opens a facility and sets its terms | Control over borrowers and depositors |
| Curator | Chooses which tranches a vault can use | An optional fee, up to 50% of the vault's premium |
| Allocator | Moves a vault's collateral between tranches | No fee in the contracts |

## Who controls access

| Action | Decided by |
| --- | --- |
| Create facilities and vaults | Cap |
| Borrow from a facility | Facility owner. Can never be public |
| Deposit into a tranche | Facility owner. Can be public |
| Deposit into a vault | Curator. Can be public |
| Move a vault's collateral | Curator, who appoints the allocator. Can never be public |
| Liquidate | Cap |

Removing an address stops new activity. It does not affect a position already held, which can still be withdrawn. Deposit lists check who makes the deposit. Shares can then be transferred to anyone.

## What each party can change

| Setting | Set by |
| --- | --- |
| Loan-to-value, underwriting rate, premium split, tranches | Facility owner |
| Fixed-term limits | Facility creator at the start, Cap afterwards |
| Grace period | Facility creator. Permanent |
| Vault tranches, fee and vesting period | Curator |
| Liquidity rate, liquidation threshold and bonus, buffer, target health, capital caps, price sources | Cap |

Cap also runs daily operations: collecting vault premium, rolling overdue loans, moving reserves and pausing cUSD. Cap's admin role can upgrade the contracts.

[PLACEHOLDER: which multisig or timelock holds each Cap role, and any delay on changes]

## What it is not

A deposit list is not a holder list. It controls who can add collateral, and cannot stop shares from moving to an address that was never admitted.

## Next step

[Permissions](../reference/permissions.md) lists the role behind every contract function.
