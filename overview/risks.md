---
description: What can go wrong for lenders, collateral providers and borrowers.
---

# Risks

You can lose money on Cap. This page lists the main ways, grouped by role. The last section applies to everyone.

[PLACEHOLDER: legal review of this page]

## Risks for lenders

### Credit loss

Collateral can fall in value faster than it can be liquidated. If it no longer covers a facility's debt, Cap can record the shortfall as bad debt. cUSD then redeems below par. stcUSD holds cUSD, so it carries the same loss.

The discount is steeper than the shortfall itself. If bad debt is 10% of the cUSD backed by the reserve, a small redemption pays about $0.81 per cUSD. [Liquidation and losses](../concepts/liquidation-and-losses.md#bad-debt) explains the pricing.

### Waiting for USDC

Redemptions are paid from USDC in the reserve. When loans back most of the cUSD supply, or Cap has invested part of the reserve, you may have to queue. There is no maximum wait. A queued request cannot be cancelled, stops earning, and can still lose value before you claim it.

### Reserve loss

Cap can invest idle USDC in an external vault. That vault or its strategies can lose money. No collateral sits in front of this loss, so it falls directly on cUSD and stcUSD holders.

### USDC

cUSD mints one for one with USDC even if USDC trades below a dollar. USDC can also be frozen by its issuer.

### Timing

A loss may be visible before Cap records it. Holders who redeem in that window are paid at par and leave more of the loss to everyone else.

### Other chains

cUSD and stcUSD held outside Ethereum also depend on the bridge that moved them there.

## Risks for collateral providers

### First loss

You can lose your whole deposit. Junior tranches lose theirs before senior tranches are touched.

### Lockup

Collateral that backs debt cannot leave until enough debt is repaid or other collateral replaces it. New borrowing can lock junior collateral again, even when its withdrawal is already queued and was claimable a moment earlier.

### Collateral above the capital cap

The capital cap limits how much credit a tranche supports. It does not limit deposits. Collateral above the cap adds no credit and can still be liquidated.

### Out-of-date vault values

A vault's recorded value can be out of date after a loss. Whoever withdraws first may leave at the older, higher value.

### Shared vault losses

A vault depositor is exposed to every tranche the curator and allocator choose.

## Risks for borrowers

### Premium paid upfront

A fixed-term loan is charged for its full term when it opens. Repaying early does not return any of it.

### Changing rates

On a floating facility, the liquidity rate moves with utilization. The facility owner can also change the underwriting rate, and the new rate applies to existing debt.

### Shared authority

All borrowing addresses on a facility share one credit limit. On a fixed-term facility, any of them can extend or add to any loan.

### Liquidation without notice

A facility can be liquidated as soon as its health falls below 1. There is no grace period.

## Risks for everyone

### Wrong or missing prices

A wrong price can trigger wrongful liquidations or allow too much borrowing. If no valid price is available, borrowing, liquidation and some withdrawals stop.

### People acting on time

Liquidators and Cap's operators have to act promptly. The contracts do not guarantee a response time.

### Pausing

Cap can pause cUSD in an emergency. Minting, redeeming, borrowing, repaying and liquidating all stop. Transfers continue, and so does interest on floating loans. The pause has no automatic end.

### Privileged roles and upgrades

Cap's roles set rates, risk limits and price sources, and its admin role can upgrade the contracts. [PLACEHOLDER: which multisig or timelock holds each role, and the delay on changes]

### Smart contracts

Bugs can cause losses. Audits reduce that risk and cannot remove it. Published reports are on the [Audits](../resources/audits.md) page. [PLACEHOLDER: links to the v2 audit reports]
