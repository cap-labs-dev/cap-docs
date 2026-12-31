---
description: Pooled collateral that a curator spreads across tranches.
---

# Vaults

A vault pools one collateral asset and allocates it across [tranches](tranches.md). Its depositors back several facilities without managing each position.

## The problem it solves

Backing one facility concentrates risk, and picking facilities takes work. A vault gives that work to a curator, who can charge for it.

## How it works

Two roles run a vault. One address can hold both.

| Role | Controls |
| --- | --- |
| Curator | Which tranches the vault can use, who can deposit, the fee and the vesting period |
| Allocator | How much goes to each tranche, and where new deposits are sent |

The curator adds a tranche to the vault's list. The facility owner must also admit the vault as a depositor. The allocator can then move collateral in.

**Example.** A vault holds 1,000 WETH. The allocator puts 600 in one tranche, 300 in another and leaves 100 idle. A liquidation takes half of the first tranche. The vault loses 300 WETH, which is 30% for every depositor.

## Recorded value

A vault stores a recorded value for each position. That value updates when collateral moves or when Cap reports the position. After a loss, withdrawals can use an older, higher value until the next report. Deposits are priced more carefully: they value the default tranche live.

A vault retires permanently if its recorded assets fall below 1% of its share supply. Deposits stop. Withdrawals and claims stay open.

## Leaving

Only idle collateral can leave instantly. The rest waits until the allocator pulls it back from tranches. See [Withdrawals](withdrawals.md).

## What it is not

A vault is not the reserve that backs cUSD. It holds collateral such as WETH, and its depositors take losses before lenders do. In the contracts, a vault is named `Underwriter`.

## Next step

Depositors can follow [How to provide collateral](../developers/guides/provide-collateral.md). Curators can follow [How to create a vault](../developers/guides/create-vault.md).
