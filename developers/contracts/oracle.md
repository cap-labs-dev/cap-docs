---
description: Reference for Oracle, which prices collateral in USD.
---

# Oracle contract

`Oracle` returns collateral prices in USD with 18 decimals. It does not price cUSD. For that, see [Price sources](../price-sources.md).

## Functions

| Function | Caller | Effect |
| --- | --- | --- |
| `price(address _asset)` | Anyone (view) | Current price, or 0 if none is valid |
| `sources(address _asset)` | Anyone (view) | Configured price sources |
| `setSource(address _asset, ((address adapter, bytes payload, uint256 staleness) primary, (address adapter, bytes payload, uint256 staleness) secondary)[] _sources)` | Governor | Replaces the price sources. An empty list removes them |

## How a price is built

Each source has a primary and a secondary feed, each with its own staleness limit. The secondary is used only when the primary fails, is stale or returns 0. The two are not compared, so a wrong but fresh primary price is accepted.

A price can multiply several sources. For wstETH, that could be wstETH to ETH, then ETH to USD. If any source has no valid price, the result is 0.

`ChainlinkAdapter` reads a Chainlink feed and converts its answer to 18 decimals.

## When there is no price

`price` returns 0 and does not revert. Facilities and tranches treat 0 as an error, so borrowing, liquidation and withdrawals that need the price stop until it returns.

## Example

```bash
cast call $ORACLE "price(address)(uint256)" $ASSET --rpc-url $RPC
```

## See also

- [Risks](../../overview/risks.md#wrong-or-missing-prices)
- [Permissions](../../reference/permissions.md)
