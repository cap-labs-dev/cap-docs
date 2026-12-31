---
description: Changes to Cap's contracts that affect integrations.
---

# Changelog

This page records contract changes that can break an integration, newest first.

## v2

[PLACEHOLDER: release date]

v2 upgrades cUSD and stcUSD at their existing addresses and replaces every other core contract. For a summary aimed at users, see [What's new in v2](../overview/whats-new-in-v2.md).

### Update your cUSD integration

| Task | v1 | v2 |
| --- | --- | --- |
| Mint | `mint(address _asset, uint256 _amountIn, uint256 _minAmountOut, address _receiver, uint256 _deadline)` | `deposit(uint256 assets, address receiver)`, USDC only |
| Redeem for USDC now | `burn(address _asset, uint256 _amountIn, uint256 _minAmountOut, address _receiver, uint256 _deadline)` | `instantRedeem(uint256 shares, address receiver, address owner)` |
| Redeem when the reserve is short | The transaction fails | `requestRedeem`, then `redeem` to claim |
| Quote a redemption | `getBurnAmount(address _asset, uint256 _amountIn)` | `convertToAssets(uint256 shares)` |
| Price | Oracle price, with fees | 1 USDC for 1 cUSD, no fee |

On v2, `redeem` claims a queued request, and `previewRedeem` and `previewWithdraw` revert. See [Shared functions](../developers/contracts/shared-functions.md#differences-from-erc-4626).

### Added

- Tranches and vaults that hold collateral in Cap's own contracts
- Fixed-term facilities
- A withdrawal queue on cUSD, tranches and vaults
- `optIn()` and `claim()`, so cUSD can earn without being staked
- The `Registry`, which lists every facility, tranche and vault

### Removed

| v1 contract | Replaced by |
| --- | --- |
| Vault, Minter and Fractional Reserve | [cUSD](../developers/contracts/cusd.md) |
| Lender | [Facilities](../developers/contracts/facilities.md) |
| Delegation and shared security networks | [Tranches](../developers/contracts/tranche.md) |
| Fee Auction and Fee Receiver | [Premium vesting](../developers/contracts/shared-functions.md#premium-functions) |
| Access Control | [`AccessManager`](../reference/permissions.md) |

### Unchanged

- cUSD and stcUSD addresses and balances
- stcUSD's ERC-4626 interface
