---
description: One page per contract, with its functions, callers and return values.
---

# Contract reference

Each page lists a contract's write functions, who can call them, and its view functions. Units and special values are on the [Conventions](../conventions.md) page. Source code is in the [cap-contracts repository](https://github.com/cap-labs-dev/cap-contracts/tree/cap-network/contracts).

| Page | In code | Purpose |
| --- | --- | --- |
| [cUSD](cusd.md) | `Stablecoin` | Issues cUSD, holds the reserve, tracks bad debt |
| [stcUSD](stcusd.md) | `Wrapper` | Issues stcUSD |
| [Facilities](facilities.md) | `BaseMarket` | Functions both facility types share |
| [Floating facility](floating-market.md) | `FloatingMarket` | Loans with compounding interest |
| [Fixed-term facility](fixed-market.md) | `FixedMarket` | Loans with a set term and upfront premium |
| [Tranche](tranche.md) | `Tranche` | Holds collateral for one facility |
| [Vault](vault.md) | `Underwriter` | Pools collateral and allocates it to tranches |
| [Registry](registry.md) | `Registry` | Creates facilities, tranches and vaults |
| [Interest rate model](interest-rate-model.md) | `InterestRateModel` | Rates and collateral risk settings |
| [Oracle](oracle.md) | `Oracle` | Collateral prices |
| [Shared functions](shared-functions.md) | `PremiumVesting`, `ERC7540AsyncRedeem` | Premium and withdrawals on cUSD, tranches and vaults |

Restricted functions revert with `AccessManagedUnauthorized` when the caller lacks the role. [Permissions](../../reference/permissions.md) lists every role, [Events](../../reference/events.md) every event, and [Errors](../../reference/errors.md) every error.
