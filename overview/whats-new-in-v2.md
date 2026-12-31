---
description: What changed from v1, and who needs to act.
---

# What's new in v2

Cap v2 holds collateral in its own contracts, adds fixed-term loans, and pays borrowers in cUSD. cUSD and stcUSD keep their addresses and balances.

## Do I need to do anything?

| If you | Then |
| --- | --- |
| Hold cUSD or stcUSD | No action needed |
| Borrow on v1 | Repay your v1 loan. New loans come from a v2 facility |
| Provide collateral on v1 | Withdraw it from Symbiotic or EigenLayer. To keep earning, deposit into a v2 tranche or vault |
| Integrate cUSD | Update your code. The reserve, mint and redeem functions have changed. See the [changelog](../resources/changelog.md) |

The upgrade cannot run while any v1 loan is open. Symbiotic withdrawals take 8 to 14 days, so start early.

[PLACEHOLDER: launch date, and links to the migration guides for borrowers and collateral providers]

## What changed

|  | v1 | v2 |
| --- | --- | --- |
| Collateral held in | Symbiotic and EigenLayer | Cap's own contracts |
| Collateral withdrawal | 8 to 14 days on Symbiotic | Instant if free to leave, otherwise queued |
| Loan types | Floating | Floating and fixed-term |
| Borrowers receive | Reserve assets | cUSD, redeemable for USDC |
| Reserve assets | Supports several; USDC is the only one listed as of December 30, 2026 | USDC only |
| Minting cUSD | At the oracle price, with fees that vary by asset mix | 1 USDC for 1 cUSD, no fee |
| Paying lenders | Fee auction | cUSD premium, vested to holders who opted in |
| Loss order | No tranches | Up to 10 tranches per facility, junior first |
| Pooled collateral | Symbiotic vaults that each back one borrower | Vaults that spread collateral across facilities |
| Liquidation | Open to anyone, by auction, usually after a 12-hour grace period | Approved liquidators only, with no grace period |
| Redeeming when USDC is short | Transaction fails | Redeem what is available and queue the rest |

## New terms

Some v1 words are gone or mean something else. This table gives the closest v2 term.

| v1 term | v2 term |
| --- | --- |
| Underwriter, delegator | Collateral provider |
| Delegation | A deposit into a tranche or vault |
| Hurdle rate | Liquidity rate |
| Vault (the contract that held the reserve) | cUSD contract. In v2, a vault pools collateral |

In the v2 contracts, `Underwriter` is the name of the vault contract. It does not refer to a person or a role. The [technical glossary](../developers/glossary.md) maps every product name to its contract name.

## Next step

Borrowers can read [Facilities](../concepts/facilities.md). Collateral providers can read [Tranches](../concepts/tranches.md) and [Vaults](../concepts/vaults.md).
