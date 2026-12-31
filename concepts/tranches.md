---
description: Layers of collateral that decide who loses first.
---

# Tranches

A tranche holds one collateral asset for one [facility](facilities.md). A facility can have up to 10, ordered from senior to junior.

## The problem it solves

Collateral providers want different amounts of risk. Ordering collateral into layers lets one group lose first and be paid more, while another accepts less premium for more protection.

## How it works

Liquidations take collateral from the most junior tranche first. A senior tranche pays only when everything below it is gone.

**Example.** A facility has three tranches and a liquidation takes $5M of collateral.

| Tranche | Before | Taken | After |
| --- | --- | --- | --- |
| Senior | $10M | $0 | $10M |
| Middle | $4M | $2M | $2M |
| Junior | $3M | $3M | $0 |

The facility owner decides how the underwriting premium is split. The split does not have to follow the size of each tranche, so junior collateral can be paid more for losing first. If a tranche cannot earn, because it is empty or nobody in it has opted in, its share goes to the senior tranche.

## Order and changes

Tranche order is fixed. A new tranche always joins as the most junior. The owner can remove a tranche if the remaining ones can back the debt. Its holders can still withdraw and claim.

A tranche closes to new deposits for good if its assets fall below 1% of its share supply. The contracts call this `killed`, and these docs call it retired.

## What it is not

Senior does not mean safe. A single-tranche facility has no junior layer to protect it, and a large enough loss reaches every tranche. A tranche is also not a pool across borrowers: it backs one facility. For that, use a [vault](vaults.md).

## Next step

[How to provide collateral](../developers/guides/provide-collateral.md)
