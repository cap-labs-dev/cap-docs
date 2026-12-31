---
description: Units, special values, and the setup that every code example uses.
---

# Conventions

This page lists the number formats Cap's contracts use and the setup for the code examples in these docs.

## Units

| Value | Format |
| --- | --- |
| cUSD, stcUSD and debt | 18 decimals |
| USDC | 6 decimals |
| Collateral | The token's own decimals |
| Tranche and vault shares | The same decimals as the collateral token |
| Prices and USD values | 18 decimals |
| Rates, ratios and health | 27 decimals. `1e27` is 1, or 100% |
| Terms, grace and vesting periods | Seconds |

## Special values

`type(uint256).max` means "the maximum" in four places: the principal and term when borrowing, the amount when repaying, and the length of an extension.

`type(uint64).max` is the public role. A depositor role set to it lets anyone deposit.

## Names

The docs use product names in text and contract names in code. Pages where they differ start with an **In code** line. The [technical glossary](glossary.md) lists them all.

## Set up cast

The shell examples use [Foundry](https://getfoundry.sh)'s `cast`. Set these variables first. Contract addresses are on the [Addresses](../reference/addresses.md) page.

| Variable | Value |
| --- | --- |
| `$RPC` | Your RPC URL |
| `$ACCOUNT` | The name of your Foundry keystore account |
| `$ME` | The address of that account |
| `$USDC`, `$CUSD`, `$STCUSD` | Token addresses |
| `$REGISTRY`, `$IRM`, `$AM` | `Registry`, `InterestRateModel` and `AccessManager` addresses |
| `$ASSET` | A collateral token address |
| `$MARKET`, `$TRANCHE`, `$VAULT` | A facility, tranche or vault address |

`cast` prints large numbers with a note after them, such as `1000000 [1e6]`. The examples use `cut -d' ' -f1` where a later command needs the number alone.

## Set up TypeScript

The TypeScript examples use [viem](https://viem.sh). Save this file as `client.ts` next to them. It reads the same variables from the environment.

```typescript
// client.ts
import { createPublicClient, createWalletClient, getAddress, http, type Hash } from 'viem'
import { privateKeyToAccount } from 'viem/accounts'
import { sepolia } from 'viem/chains'

export function env(name: string): string {
  const value = process.env[name]
  if (!value) throw new Error(`Set ${name}`)
  return value
}

export const address = (name: string) => getAddress(env(name))

export const account = privateKeyToAccount(env('PRIVATE_KEY') as Hash)
const transport = http(env('RPC'))
export const publicClient = createPublicClient({ chain: sepolia, transport })
export const walletClient = createWalletClient({ account, chain: sepolia, transport })

// Wait for a transaction and throw if it reverted
export async function confirm(hash: Hash) {
  const receipt = await publicClient.waitForTransactionReceipt({ hash })
  if (receipt.status !== 'success') throw new Error(`Reverted: ${hash}`)
  return receipt
}
```

Change `sepolia` to `mainnet` for Ethereum. Load the key from a secret store and never commit it.

## Set up Solidity

The Solidity examples compile on their own with version 0.8.20 or later. Each contract holds the tokens and positions itself, so an address that needs a role must be the contract's address. They leave out access control on your own functions. Add it before you deploy.
