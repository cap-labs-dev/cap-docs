---
description: Reference for the Wrapper contract, which issues stcUSD.
---

# stcUSD contract

**In code:** stcUSD = `Wrapper`

`Wrapper` is a standard ERC-4626 vault over cUSD, with permit. It has opted in to cUSD premium and collects it on every deposit and withdrawal. It has no withdrawal queue.

## Write functions

Anyone can call these.

| Function | Effect |
| --- | --- |
| `deposit(uint256 assets, address receiver)` | Takes cUSD and returns the stcUSD minted |
| `mint(uint256 shares, address receiver)` | Mints an exact stcUSD amount and returns the cUSD taken |
| `redeem(uint256 shares, address receiver, address owner)` | Burns stcUSD and returns the cUSD paid |
| `withdraw(uint256 assets, address receiver, address owner)` | Pays an exact cUSD amount and returns the stcUSD burned |

## View functions

| Function | Returns |
| --- | --- |
| `totalAssets()` | cUSD held plus claimable premium |
| `convertToAssets(uint256 shares)` | Value of stcUSD in cUSD |
| `convertToShares(uint256 assets)` | stcUSD for an amount of cUSD |
| `previewDeposit(uint256 assets)`, `previewRedeem(uint256 shares)` | Exact quotes. These work here, unlike on cUSD |
| `maxRedeem(address owner)` | The owner's stcUSD balance |

## Notes

- `redeem` here redeems a wallet balance, as in standard ERC-4626. On cUSD, tranches and vaults it claims a queued request.
- Staking and unstaking still work while cUSD is paused, because they transfer cUSD.

## Example

Read the price of 1 stcUSD in cUSD.

```bash
cast call $STCUSD "convertToAssets(uint256)(uint256)" 1000000000000000000 --rpc-url $RPC
```

## See also

- [How to stake cUSD for stcUSD](../guides/stake-cusd.md)
- [How to unstake stcUSD](../guides/unstake-stcusd.md)
