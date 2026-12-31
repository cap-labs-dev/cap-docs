---
description: Why the contracts are split the way they are, and how they call each other.
---

# Architecture

**In code:** Facility = `FloatingMarket` or `FixedMarket` · Vault = `Underwriter` · cUSD = `Stablecoin` · stcUSD = `Wrapper`

Cap keeps dollars, credit and collateral in separate contracts, so a failure in one facility cannot reach another's collateral. This page explains the split. For function lists, see the [contract reference](contracts/README.md).

## The contracts

| Contract | Purpose | Proxy |
| --- | --- | --- |
| `Stablecoin` | Issues cUSD, holds the reserve, tracks credit and bad debt | UUPS |
| `Wrapper` | Issues stcUSD | UUPS |
| `Registry` | Creates facilities, tranches and vaults, and assigns their roles | UUPS |
| `InterestRateModel` | Rates and collateral risk settings | UUPS |
| `Oracle` | Collateral prices | UUPS |
| `FloatingMarket`, `FixedMarket` | One per facility | Beacon |
| `Tranche` | Holds collateral for one facility | Beacon |
| `Underwriter` | One per vault | Beacon |
| `AccessManager` | Stores every permission (OpenZeppelin) | None |

## How they fit together

```mermaid
flowchart TD
    R[Registry] -->|creates| M[Facility]
    R -->|creates| T[Tranche]
    R -->|creates| V[Vault]
    V -->|deposits collateral| T
    T -->|collateral value| M
    M -->|mints and burns cUSD| S[Stablecoin]
    W[Wrapper] -->|holds cUSD| S
    I[InterestRateModel] -->|rates and risk settings| M
    O[Oracle] -->|prices| T
```

A facility never holds collateral or USDC. It keeps the debt, asks its tranches what their collateral is worth, and tells `Stablecoin` to mint or burn cUSD.

## Why one cUSD contract

Every facility mints through the same `Stablecoin`. Utilization is therefore one number for the whole protocol, and so is the liquidity rate. The trade-off is that bad debt from any facility reaches every cUSD holder.

## Why beacon proxies

Facilities, tranches and vaults are created over time and there may be many. A beacon lets Cap upgrade all contracts of one type in a single transaction. Shared contracts exist once, so they use UUPS. Cap's `ADMIN` role controls both kinds of upgrade.

## Why permissions live in one place

Each restricted function asks `AccessManager` whether the caller holds the right role. Integrators can check any permission in one contract instead of reading each facility. See [Permissions](../reference/permissions.md).

## Check that an address is genuine

Anyone can deploy a contract that looks like a facility. Call `isMarket`, `isTranche` or `isUnderwriter` on the `Registry` before you send funds to an address.

## Further reading

- [Conventions](conventions.md) covers units and setup.
- [Technical glossary](glossary.md) maps product names to contract names.
- [How to read protocol data](guides/read-protocol-data.md) shows how to list every facility.
