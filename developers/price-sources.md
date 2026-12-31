---
description: Where to get a reliable price for cUSD and stcUSD.
---

# Price sources

Use the redemption value of cUSD and stcUSD as your price, read from the contracts or from an external feed. Contract addresses are on the [Addresses](../reference/addresses.md) page.

## Onchain value

cUSD redeems for USDC, and stcUSD redeems for cUSD. Both contracts report the current value.

```bash
# USDC for 1 cUSD, with 6 decimals
cast call $CUSD "convertToAssets(uint256)(uint256)" 1000000000000000000 --rpc-url $RPC

# cUSD for 1 stcUSD, with 18 decimals
cast call $STCUSD "convertToAssets(uint256)(uint256)" 1000000000000000000 --rpc-url $RPC
```

To price stcUSD in USDC, convert to cUSD first, then pass that amount to `convertToAssets` on cUSD.

cUSD returns `1000000` unless Cap has recorded bad debt. While bad debt is above zero, the value depends on the amount, so quote the size you hold. See [Bad debt](../concepts/liquidation-and-losses.md#bad-debt).

These calls assume one USDC is worth one dollar. They also do not tell you whether the reserve can pay now. Read `maxInstantRedeem(address)` for that.

## External feeds

| Feed | Covers | Link |
| --- | --- | --- |
| RedStone | cUSD reserve value | [`0x9A5a3c3Ed0361505cC1D4e824B3854De5724434A`](https://etherscan.io/address/0x9A5a3c3Ed0361505cC1D4e824B3854De5724434A), documented in the [RedStone app](https://app.redstone.finance/app/token/cUSD_FUNDAMENTAL/) |
| DefiLlama | cUSD | [Coins API for cUSD](https://coins.llama.fi/prices/current/ethereum:0xcccc62962d17b8914c62d74ffb843d73b2a3cccc) |
| DefiLlama | stcUSD | [Coins API for stcUSD](https://coins.llama.fi/prices/current/ethereum:0x88887be419578051ff9f4eb6c858a951921d8888) |

DefiLlama documents its endpoints in the [Coins API reference](https://api-docs.defillama.com/#tag/coins/get/prices/current/%7Bcoins%7D).

[PLACEHOLDER: whether the RedStone feed and the v1 oracle price for cUSD keep updating after the v2 upgrade]

## Avoid pool prices

Do not use a Curve, Uniswap or similar pool as your main reference. cUSD mints and redeems directly against USDC, so there is little reason to keep deep liquidity in a pool. Shallow pools are noisy and easy to move.

## If you used the v1 methods

`assets()`, `totalSupply(address)` and `getRedeemAmount(uint256)` do not exist on v2 cUSD. Use `convertToAssets` instead. The v2 `Oracle` prices collateral and is not a source for cUSD.
