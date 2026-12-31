---
description: How product names in these docs map to contract names in code.
---

# Technical glossary

This page maps each product name in these docs to its name in the contracts.

## Roles

| Docs | In code | Assigned with |
| --- | --- | --- |
| Lender | Holder of `Stablecoin` or `Wrapper` shares | None needed |
| Collateral provider | Depositor role of a `Tranche` or `Underwriter` | `setDepositorRole` |
| Borrower | Borrower role of a market | `setBorrowerRole` |
| Facility owner | `marketOwnerRole` | Set at creation, changed with `setOwnerRole` |
| Curator | `curatorRole` | Set at creation |
| Allocator | Allocator role of an `Underwriter` | `setAllocatorRole` |
| Approved creator | `WHITELISTED` | Granted by Cap |
| Liquidator | `LIQUIDATOR` | Granted by Cap |

## Products and settings

| Docs | In code |
| --- | --- |
| [Facility](../concepts/facilities.md) | Market: `FloatingMarket` or `FixedMarket` |
| [Vault](../concepts/vaults.md) | `Underwriter` |
| [Tranche](../concepts/tranches.md) | `Tranche` |
| [cUSD](../concepts/cusd.md) | `Stablecoin` |
| [stcUSD](../concepts/stcusd.md) | `Wrapper` |
| Reserve vault | `reserveVault` |
| Underwriting rate | `underwriterRate` |
| Premium split | Tranche `weights` |
| Capital cap | `maxCapital` |
| Health | `healthiness()` |
| Retired | `killed` |
| Recorded value of a vault position | `debt(address tranche)` on `Underwriter` |
| Withdrawal queue | ERC-7540 redeem requests |

`Underwriter` is the name of the vault contract. It does not refer to a role.
