---
description: Short answers for lenders, collateral providers and borrowers.
---

# FAQ

## Lenders

### What is the difference between cUSD and stcUSD?

cUSD is the dollar token. stcUSD is staked cUSD, and its value in cUSD rises as premium vests. Most lenders hold stcUSD because it earns without any further steps.

### Does cUSD earn by itself?

No. A cUSD holder must call `optIn()` and then claim premium separately.

### Can I always turn cUSD into USDC?

You can redeem up to the USDC available in the reserve, after the queue's share is set aside. The rest goes into the queue. Redemption is at par unless Cap has recorded bad debt. It stops completely while cUSD is paused.

**Example.** The reserve holds 50,000 USDC and the queue is owed 44,000. If you hold 10,000 cUSD, you can redeem 6,000 now and queue 4,000.

### How long does the queue take?

There is no fixed time. It moves when USDC reaches the reserve, either from new deposits or because Cap recalls USDC it had invested. Requests are paid oldest first.

### Can I cancel a queued request?

No. You can transfer it to another address.

### Is there a queue for stcUSD?

No. Unstaking returns cUSD in the same transaction. The queue is on cUSD.

### Are there fees to mint or redeem?

No. One USDC mints one cUSD, and one cUSD redeems for one USDC when there is no bad debt. You pay gas.

### I held cUSD or stcUSD before v2. What do I do?

Nothing. Both tokens keep their addresses and balances.

## Collateral providers

### Can I lose my deposit?

Yes, all of it. Your collateral is what repays lenders if a borrower does not.

### Why am I not earning premium?

Check two things. You must have called [`optIn()`](../developers/guides/opt-in.md) on the tranche or vault, and the facility must have debt. Vault depositors also wait longer, because premium vests once in the tranche and again in the vault.

### Should I choose a tranche or a vault?

A tranche backs one facility that you pick, with no curator fee. A vault spreads your collateral across tranches picked by a curator, who can take a fee. See [Ways to provide collateral](lending-on-cap.md#ways-to-provide-collateral).

### When can I withdraw?

From a tranche, you can withdraw collateral that is [not locked by debt](../concepts/withdrawals.md#locked-collateral). From a vault, only its idle collateral is available instantly. In both cases, requests already in the queue come first. Anything else is queued, and queued shares can still take losses.

### Which assets are accepted?

Cap approves each asset by setting its price source and risk limits. cUSD cannot be used as collateral. Tokens that rebase, charge transfer fees or use transfer hooks are not supported. [PLACEHOLDER: collateral assets at launch]

## Borrowers

### How do I get a loan?

A facility owner opens a facility and admits your address. It also needs deposited collateral and a capital cap from Cap before you can draw. [PLACEHOLDER: how a new borrower applies]

### What do I receive, and what do I repay?

Both are cUSD. Redeem it for USDC after borrowing, and mint cUSD with USDC before repaying. `repay` burns cUSD from the caller and needs no token approval. See [How to repay a loan](../developers/guides/repay.md).

### Can I repay early?

Yes, at any time. A fixed-term loan does not refund premium for the unused days.

### What happens if a fixed-term loan runs past its due date?

You can still repay or extend it. No interest is added automatically. Once the grace period ends, Cap can roll the loan into a new term and charge for the overdue time. The grace period is set when the facility opens and is at most 7 days.

### Who are the borrowers?

Each facility owner decides which addresses can borrow, and borrowing can never be open to the public. [PLACEHOLDER: whether v2 borrowers are regulated institutions with legal agreements, as the v1 docs stated]

## Protocol

### Who can liquidate?

Only liquidators approved by Cap. They can act as soon as a facility's health falls below 1. If Cap has marked part of the debt as defaulted, that part can be liquidated at any health level.

### Does a problem in one facility affect the others?

Its losses do not touch collateral in other facilities. If that collateral is not enough, the remaining loss reaches all cUSD and stcUSD holders. A vault that funds several facilities also passes each one's losses to its depositors.

### Does Cap still use Symbiotic or EigenLayer?

No. v2 collateral is held in Cap's own contracts. See [What's new in v2](whats-new-in-v2.md).

### Has Cap been audited?

Published reports are on the [Audits](../resources/audits.md) page. To report a bug, see [Security](../resources/security.md).
