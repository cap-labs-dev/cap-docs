---
description: How the two loan types charge interest, and what happens when a term ends.
---

# Floating and fixed-term loans

A floating loan is one running balance whose interest compounds over time. A fixed-term loan has a set amount, term and rate, with all its interest charged at the start. Each [facility](facilities.md) offers one type.

## The problem it solves

Some borrowers want to borrow and repay at will. Others need to know the full cost before they start. The two types trade flexibility for certainty.

## How they compare

|  | Floating | Fixed-term |
| --- | --- | --- |
| Structure | One running balance | Separate loans, each with an amount, term and rate |
| Interest | Compounds over time | Charged upfront for the full term and added to the debt |
| Rate | Moves with utilization | Locked when the loan is drawn |
| Early repayment | Any time | Any time, with no premium refund |
| Due date | None | Set by the term, up to 730 days |

Both types are paid out and repaid in cUSD.

## Fixed-term pricing

Premium is `principal × annual rate × term ÷ 365 days`.

**Example.** A borrower draws 1,000,000 cUSD for 90 days at a combined rate of 12%. The premium is 29,589 cUSD, so the loan opens with 1,029,589 cUSD of debt.

The borrower sets a maximum premium with each draw. The transaction fails if the price is higher. The quote includes the effect of the draw itself, so a larger loan can carry a higher rate.

## When a fixed-term loan expires

The borrower can repay or extend. An extension charges premium on the full outstanding debt for the added time. The new total must fit the credit limit.

An expired loan does not add interest by itself. Once the grace period ends, Cap can roll the loan into a new term and charge for the overdue time. The grace period is set when the facility opens and is at most 7 days.

## What it is not

The grace period does not protect against liquidation. It only delays when Cap can roll an overdue loan. A facility can be liquidated as soon as its health falls below 1, whether or not its loans have expired.

## Next step

[How to check health before borrowing](../developers/guides/check-health.md)
