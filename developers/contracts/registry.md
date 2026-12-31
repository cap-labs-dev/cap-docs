---
description: Reference for Registry, which creates facilities, tranches and vaults.
---

# Registry contract

**In code:** Facility = market · Vault = underwriter

`Registry` creates every facility, tranche and vault, sets up their roles, and keeps a list of them. Use it to check that an address is genuine.

## Write functions

| Function | Caller | Effect |
| --- | --- | --- |
| `createChildRoles(uint64 parentRoleId, address[][] members)` | Approved creator | Creates one role per member list and returns their IDs. The parent role administers them |
| `createFloatingMarket(address[] _assets, uint256[] _weights, string _name, uint64 _marketOwnerRole)` | Approved creator | Creates a facility and its tranches. Returns their addresses |
| `createFixedMarket(address[] _assets, uint256[] _weights, string _name, uint64 _marketOwnerRole, uint256 _maximumTermLimit, uint256 _minimumTermLimit, uint256 _grace)` | Approved creator | The same, with term settings in seconds |
| `createUnderwriter(address _asset, string _name, string _symbol, uint64 _curatorRole)` | Approved creator | Creates a vault and returns its address |
| `setProtocolFee(address _receiver, uint256 _liquidityFeeRate, uint256 _underwriterFeeRate)` | Governor | Sets the protocol fee. Each rate is up to `0.5e27` |

Approved creators hold the `WHITELISTED` role. Facilities, tranches and vaults also call `createTranche`, `setBorrowerRole`, `setMarketOwnerRole`, `setDepositorRole` and `setAllocatorRole` on the `Registry`. Call the matching function on the facility, tranche or vault instead.

## View functions

| Function | Returns |
| --- | --- |
| `markets(uint256 start, uint256 end)` | Facility addresses. `end` is exclusive |
| `tranches(uint256 start, uint256 end)` | Tranche addresses |
| `underwriters(uint256 start, uint256 end)` | Vault addresses |
| `marketsLength()`, `tranchesLength()`, `underwritersLength()` | Length of each list |
| `isMarket(address market)`, `isTranche(address tranche)`, `isUnderwriter(address underwriter)` | Whether the `Registry` created the address |
| `marketOwnerRole(address _market)` | Role ID of the facility owner |
| `isOperatorRole(uint64 roleId)` | Whether the `Registry` created the role |
| `protocolFee()` | Fee receiver, liquidity fee rate and underwriting fee rate |

## Notes

- A facility's collateral assets need a price and risk settings first. cUSD cannot be collateral.
- New facilities and vaults start closed. Nobody can borrow, deposit or allocate until a role member is added.
- Choose the parent role with care. If its members can never act, membership of the child role is frozen.

## Example

Check that an address is a Cap facility.

```bash
cast call $REGISTRY "isMarket(address)(bool)" $MARKET --rpc-url $RPC
```

## See also

- [How to open a facility](../guides/open-facility.md) and [How to create a vault](../guides/create-vault.md)
- [Registry events](../../reference/events.md#registry)
