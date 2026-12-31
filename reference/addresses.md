---
description: Contract addresses by network.
---

# Addresses

This page lists Cap's deployed contracts. Check an address here before you send a transaction.

## Ethereum mainnet

Chain ID 1. cUSD and stcUSD keep their v1 addresses.

| Contract | Address |
| --- | --- |
| cUSD | `0xcCcc62962d17b8914c62D74FfB843d73B2a3cccC` |
| stcUSD | `0x88887bE419578051FF9F4eb6C858A951921D8888` |
| USDC | `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` |
| Cap Token | `0x99991c6AAbba5a096f24f250b73580F5179b9999` |
| `AccessManager` | [PLACEHOLDER: set at launch] |
| `Registry` | [PLACEHOLDER: set at launch] |
| `InterestRateModel` | [PLACEHOLDER: set at launch] |
| `Oracle` | [PLACEHOLDER: set at launch] |
| Timelock | `0xD8236031d8279d82E615aF2BFab5FC0127A329ab` |

Facilities, tranches and vaults are created over time. List them from the `Registry`, as in [How to read protocol data](../developers/guides/read-protocol-data.md).

### External price feeds

| Feed | Address |
| --- | --- |
| [RedStone cUSD](https://app.redstone.finance/app/feeds/ethereum-mainnet/cusd_fundamental/) | `0x9A5a3c3Ed0361505cC1D4e824B3854De5724434A` |
| [Morpho stcUSD](https://etherscan.io/address/0x8E3386B2f6084eB1B0988070c3d826995BD175c0) | `0x8E3386B2f6084eB1B0988070c3d826995BD175c0` |

## MegaETH mainnet

| Contract | Address |
| --- | --- |
| cUSD | `0xcCcc62962d17b8914c62D74FfB843d73B2a3cccC` |
| stcUSD | `0x88887bE419578051FF9F4eb6C858A951921D8888` |
| Timelock Controller | `0x0000000035A7744F94e6949431CE20EA77312a55` |

## Tempo mainnet

| Contract | Address |
| --- | --- |
| cUSD | `0x20C0000000000000000000000520792DcCccCccC` |
| stcUSD | `0x20c0000000000000000000008EE4fcFF88888888` |
| Timelock Controller | `0x0000000035A7744F94e6949431CE20EA77312a55` |

## Katana mainnet

| Contract | Address |
| --- | --- |
| cUSD | `0xcCcc62962d17b8914c62D74FfB843d73B2a3cccC` |
| stcUSD | `0x88887bE419578051FF9F4eb6C858A951921D8888` |
| Timelock Controller | `0x0000000035A7744F94e6949431CE20EA77312a55` |

## Sepolia testnet

Chain ID 11155111.

{% hint style="warning" %}
Sepolia runs an earlier version, commit `bc5be38`. Collateral risk settings, protocol fees, curator fees and defaulted debt differ from these docs. [PLACEHOLDER: replace after redeployment]
{% endhint %}

| Contract | Address |
| --- | --- |
| cUSD | `0x2796fA14E1f9F3A1C94f23Bf90411cC2F00873ac` |
| stcUSD | `0x59Cfac120c82940484ce8748D1ADce26c33c2C83` |
| Mock USDC | `0x45a27ef13e09DAE84082FD9ac91F3cAa43Bf6aEa` |
| `Registry` | `0x0BA132Aa4c856cE040f3c0c37e2B0f588b88C209` |
| `AccessManager` | `0x3B26dBD9a371Fa6f1337E236aCBe65Fb61a6dE93` |
| `InterestRateModel` | `0x148904E22062E1B0e1bC2B11E61feF635867152F` |
| `Oracle` | `0xa8c4eAe47e9A3678d402591A19F97cb63031fCfA` |

## Multisigs

| Multisig | Address |
| --- | --- |
| Developer | `0xb8FC49402dF3ee4f8587268FB89fda4d621a8793` |
| Cap Token owner | `0x80A216738E4e49B262Deae6bEb6578Bdf164c2eA` |

The Cap Token owner multisig has these signers:

- `0xDD30a4712e6B34926d4f5aA99c1881573407538C`
- `0xdf466Fa3ddd0042d990FA9A023e040884CBaD439`
- `0x7c29F6A93df60Bcd3B20f03B57a2F9e698FD4128`
- `0x62D0b3c0a77bE77EaB2060266a95FfaD9e6A3F51`
- `0xA62f87A9D4B5EE1F83cb644Ea076832A396101b8`

## v1 contracts

These served v1 on Ethereum mainnet. v2 does not use them.

[PLACEHOLDER: whether each stays live after the upgrade]

| Contract | Address |
| --- | --- |
| Debt USDC | `0xfa8C6D0b95d9191B5A1D51C868Da2BDFd6C04Ff9` |
| Oracle | `0xcD7f45566bc0E7303fB92A93969BB4D3f6e662bb` |
| Lender | `0x15622c3dbbc5614E6DFa9446603c1779647f01FC` |
| Access Control | `0x7731129a10d51e18cDE607C5C115F26503D2c683` |
| Delegation | `0xF3E3Eae671000612CE3Fd15e1019154C1a4d693F` |
| Fee Auction | `0xa1a20aBdc873CF291c22Ce3C8968EC06277324D0` |
| Fee Receiver | `0x0036c7b9b62c53F47c804a5643F0c09f864beF0b` |
| USDC Fractional Reserve Vault | `0x3Ed6aa32c930253fc990dE58fF882B9186cd0072` |
| cUSD Adapter | `0xAcc9ce4C15A0F6A2bec49C3F81261d60553D2Faf` |
| stcUSD Adapter | `0xdf48Eb321B38bc19E7F5b2CCA8242Cc6B9a6EcD0` |
| Symbiotic Network | `0x98e52Ea7578F2088c152E81b17A9a459bF089f2a` |
| Symbiotic Network Middleware | `0x09A3976d8D63728d20DCDFEe1e531C206Ba91225` |
| Symbiotic Vault Factory | `0x0B92300C8494833E504Ad7d36a301eA80DbBAE2e` |
| Symbiotic Agent Manager | `0x08A728CF4E6b39f4AFa059c6eE376103722953eA` |
