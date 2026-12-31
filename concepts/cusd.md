---
description: Cap's dollar token, minted one for one with USDC.
---

# cUSD

cUSD is Cap's dollar token. One USDC mints one cUSD, and one cUSD redeems for one USDC unless Cap has recorded bad debt. Cap charges no mint or redemption fee.

## The problem it solves

Lenders and borrowers need the same unit of account. Because deposits and loans both use cUSD, a loan can be paid out, charged and repaid without moving USDC each time. USDC moves only when someone deposits or redeems.

## How it works

cUSD enters circulation in two ways.

- **Deposits.** Anyone deposits USDC and receives the same amount of cUSD.
- **Credit.** A facility mints cUSD when a borrower draws a loan or is charged premium. Repayment burns it.

Both kinds are the same token. A borrower can redeem borrowed cUSD against the same [reserve](reserve.md) as a depositor.

**Example.** Lenders deposit 100 USDC and receive 100 cUSD. A borrower then draws 40 cUSD. Supply is now 140 cUSD, backed by 100 USDC and 40 cUSD of debt that the borrower owes.

## Earning on cUSD

Holding cUSD does not earn by default. A holder calls `optIn()` once, then claims premium separately. Most lenders hold [stcUSD](stcusd.md), which handles both steps.

## When cUSD is paused

Cap can pause cUSD in an emergency. A pause stops minting and burning, which also stops borrowing, repayment, redemption and liquidation. Transfers continue, and so does interest on floating loans.

## What it is not

cUSD is not backed only by USDC in a wallet. Part of its backing is loans, so you may have to [queue](withdrawals.md) to redeem. It also does not track the price of USDC: minting stays one for one even if USDC trades below a dollar.

## Next step

[How to deposit USDC for cUSD](../developers/guides/deposit-usdc.md)
