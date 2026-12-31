---
description: Collect vested premium, paid in cUSD.
---

# How to claim premium

Claim premium that has vested on your cUSD, tranche shares or vault shares. It is paid in cUSD. stcUSD has nothing to claim.

## Before you begin

- [Opt in](opt-in.md) and wait for premium to vest.
- Finish the setup in [Conventions](../conventions.md). The examples use a tranche. For cUSD or a vault, replace `$TRANCHE` with its address.

## Steps

1. Read `claimable` for your address.
2. Call `claim` with the address that should receive the cUSD.

{% tabs %}
{% tab title="cast" %}
```bash
cast call $TRANCHE "claimable(address)(uint256)" $ME --rpc-url $RPC
cast send $TRANCHE "claim(address)" $ME --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { formatUnits, parseAbi } from 'viem'
import { account, address, confirm, publicClient, walletClient } from './client'

const tranche = {
  address: address('TRANCHE'),
  abi: parseAbi([
    'function claimable(address user) view returns (uint256)',
    'function claim(address recipient) returns (uint256)',
  ]),
} as const

const claimable = await publicClient.readContract({
  ...tranche, functionName: 'claimable', args: [account.address],
})
console.log(`${formatUnits(claimable, 18)} cUSD to claim`)
await confirm(await walletClient.writeContract({
  ...tranche, functionName: 'claim', args: [account.address],
}))
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IPremium {
    function claim(address recipient) external returns (uint256 premium);
}

contract ClaimPremium {
    /// Claims premium earned by shares this contract holds
    function claim(IPremium target, address recipient) external returns (uint256 premium) {
        premium = target.claim(recipient);
    }
}
```
{% endtab %}
{% endtabs %}

`claim` always pays the caller's own premium. If nothing is claimable, it returns 0 and does not revert.

## Verify

Your cUSD balance rises by the claimed amount.

```bash
cast call $CUSD "balanceOf(address)(uint256)" $ME --rpc-url $RPC
```

## Troubleshooting

| Problem | Cause |
| --- | --- |
| `claimable` is 0 | You have not opted in, or nothing has vested. See [How to opt in to premium](opt-in.md#troubleshooting) |
| Premium stopped growing after a withdrawal request | Queued shares do not earn |

## Related

- [Rates and premiums](../../concepts/rates-and-premiums.md)
- [Shared functions](../contracts/shared-functions.md)
