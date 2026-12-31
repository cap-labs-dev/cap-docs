---
description: What borrowers pay, how the rate is set, and how holders receive it.
---

# Rates and premiums

Premium is what a borrower pays for a loan, in cUSD. It has two parts: the liquidity rate pays lenders, and the underwriting rate pays collateral providers.

## The problem it solves

Lenders and collateral providers take different risks, so one shared interest rate would misprice both. Splitting the rate lets each part move for its own reason. The liquidity rate follows demand for dollars. The underwriting rate follows the facility owner's view of the borrower.

## How it works

**Example.** A borrower takes a fixed-term loan of 1,000,000 cUSD for 73 days, one fifth of a year. The liquidity rate is 10% and the underwriting rate is 2%.

| Part | Calculation | Amount |
| --- | --- | --- |
| Liquidity premium | 1,000,000 × 10% × 73 ÷ 365 | 20,000 cUSD |
| Underwriting premium | 1,000,000 × 2% × 73 ÷ 365 | 4,000 cUSD |
| Debt when the loan opens | 1,000,000 + 20,000 + 4,000 | 1,024,000 cUSD |

These amounts are before any protocol or curator fee.

## Liquidity rate

The liquidity rate rises with [utilization](reserve.md) and is shared across the protocol. It climbs slowly up to a target, then faster. These values are the defaults in the deployment script. [PLACEHOLDER: confirm launch values]

| Utilization | Liquidity rate per year |
| --- | --- |
| 0% | 5% |
| 80% | 10% |
| 100% | 20% |

Cap can apply a multiplier to a facility's liquidity rate. The default is 1.

Fixed-term loans use an average of recent utilization. A brief deposit or withdrawal then has less effect on a rate that is locked for months. Cap can also turn on term pricing. When it is on, shorter terms pay a higher annual liquidity rate and the longest term pays the plain rate.

## Underwriting rate

The facility owner sets the underwriting rate, up to a maximum set by Cap. On a fixed-term facility, a change applies to new loans and extensions. On a floating facility, it applies to all debt from that point.

## Vesting

Premium is released gradually to current holders. This stops someone from depositing just before a payment and leaving with a share of it.

| Pool | Default vesting period |
| --- | --- |
| cUSD and stcUSD | 7 days |
| Tranche in a floating facility | 12 hours |
| Tranche in a fixed-term facility | Half the maximum loan term |
| Vault | 12 hours |

The release slows over time. About 63% vests after one period and 86% after two. Premium goes to whoever holds shares as it vests, whatever date they joined.

Holders of cUSD, tranche shares and vault shares earn only after they opt in. stcUSD has opted in already. Vault depositors wait through two stages: premium vests in the tranche, Cap collects it for the vault, then it vests again in the vault.

## Fees

| Fee | Taken from | Limit | Status |
| --- | --- | --- | --- |
| Curator fee | Premium collected by a vault | 50% | Set by each curator |
| Protocol fee | Liquidity and underwriting premium | 50% of each | [PLACEHOLDER: confirm it is off at launch] |

Neither fee changes what the borrower pays.

## What it is not

The rate a borrower pays is not the yield a lender earns. Lenders share the liquidity premium across all cUSD that has opted in, after any protocol fee, and receive it as it vests.

## Next step

[How to opt in to premium](../developers/guides/opt-in.md)
