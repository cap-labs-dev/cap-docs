---
description: The USDC that backs cUSD and pays redemptions.
---

# Reserve

The reserve is the USDC deposited for cUSD. It pays redemptions.

## The problem it solves

Loans tie up backing for weeks or months, but holders want to redeem at any time. The reserve is the part of the backing that can be paid out. How much of it is on hand decides who can leave now and who has to queue.

## How it works

Two things back cUSD: USDC in the reserve and the debt borrowers owe. **Utilization** is the share backed by debt. It also counts recorded bad debt.

Cap can move idle USDC into a reserve vault to earn yield, and recall it when needed. Invested USDC cannot be redeemed until Cap recalls it. Redemptions do not trigger a recall.

[PLACEHOLDER: reserve vault address, strategies and liquidity target]

**Example.** 100M cUSD is in circulation. Loans minted 70M and deposits minted 30M.

| Measure | Amount |
| --- | --- |
| Utilization | 70% |
| Redeemable if nothing is invested | 30M cUSD |
| Redeemable if 10M USDC is invested | 20M cUSD |

## What it is not

The reserve is not collateral for loans. That sits in [tranches](tranches.md). A loss on invested USDC therefore has no collateral in front of it and falls directly on cUSD and stcUSD holders.

## Next step

[Withdrawals](withdrawals.md) explains what happens when the reserve is short.
