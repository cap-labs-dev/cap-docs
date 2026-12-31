---
description: A credit line with its own collateral, borrowers and terms.
---

# Facilities

A facility is a credit line with its own collateral, borrower list and terms. Losses in one facility do not touch the collateral of another.

## The problem it solves

Borrowers differ in risk. Pooling them together would charge the safest for the mistakes of the rest. A facility lets one owner set terms for one group of borrowers, and lets collateral providers choose whom they back.

## How it works

Collateral providers deposit into the facility's [tranches](tranches.md). That collateral sets the credit limit, which is the most the facility can owe. Each tranche adds:

`eligible collateral × min(loan-to-value, liquidation threshold − buffer)`

| Input | Meaning | Set by |
| --- | --- | --- |
| Eligible collateral | Tranche value up to its capital cap, leaving out shares queued for withdrawal | Depositors and Cap |
| Loan-to-value | The owner's borrowing limit. Starts at 0% | Facility owner |
| Liquidation threshold | The debt level at which that asset becomes liquidatable | Cap, per asset |
| Buffer | The gap kept below the liquidation threshold. At least 10 percentage points | Cap |

**Example.** A tranche holds $10M of WETH and its capital cap is $10M. The liquidation threshold is 80%, the buffer 10% and the loan-to-value 60%. The tranche adds $6M of credit, because 60% is lower than 70%. With a capital cap of $8M it adds $4.8M.

The capital cap does not limit deposits. Collateral above the cap adds no credit and can still be liquidated.

## Before a facility can lend

A new facility starts closed. All of these must be true before anyone can borrow:

- The owner has set a loan-to-value.
- The owner has admitted a borrower.
- Collateral has been deposited.
- Cap has set a capital cap on at least one funded tranche.

## Shared credit

Every address on the borrower list shares one credit limit. On a fixed-term facility, any of them can extend or add to any loan. Admit only addresses that trust each other.

## What it is not

A facility is not a pool that anyone can borrow from. Borrowing can never be opened to the public. A facility also cannot switch between floating and fixed-term after it is created.

## Next step

[Floating and fixed-term loans](loans.md) compares the two types. To create one, see [How to open a facility](../developers/guides/open-facility.md).
