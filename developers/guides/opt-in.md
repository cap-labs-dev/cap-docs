---
description: Start earning premium on cUSD, tranche shares or vault shares.
---

# How to opt in to premium

Call `optIn()` to start earning premium on cUSD, tranche shares or vault shares. Without it, your shares carry the same risk and earn nothing. stcUSD holders can skip this page.

## Before you begin

- Finish the setup in [Conventions](../conventions.md). The examples use a tranche. For cUSD or a vault, replace `$TRANCHE` with its address.
- You need no role. You can opt in before or after you hold shares.

## Steps

1. Call `optIn()` once per contract. It covers shares you hold now and shares you receive later.

{% tabs %}
{% tab title="cast" %}
```bash
cast send $TRANCHE "optIn()" --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { parseAbi } from 'viem'
import { address, confirm, walletClient } from './client'

await confirm(await walletClient.writeContract({
  address: address('TRANCHE'), abi: parseAbi(['function optIn()']), functionName: 'optIn',
}))
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IPremium {
    function optIn() external;
    function optedIn(address account) external view returns (bool);
}

contract OptIn {
    /// Starts earning on shares this contract holds
    function start(IPremium target) external {
        target.optIn();
        require(target.optedIn(address(this)), "not opted in");
    }
}
```
{% endtab %}
{% endtabs %}

You earn from this point on. Premium that vested before you opted in goes to the holders who were already in.

## Verify

```bash
cast call $TRANCHE "optedIn(address)(bool)" $ME --rpc-url $RPC
```

The call returns `true`.

## Troubleshooting

| Problem | Cause |
| --- | --- |
| `claimable` stays at 0 on a tranche | The facility has no debt, or no premium has vested yet |
| `claimable` stays at 0 on a vault | Cap has not yet collected premium for the vault with `report` |
| A contract's shares earn nothing | The contract itself must call `optIn()` |

To stop earning, call `optOut()`. Premium you earned before that stays claimable.

## Related

- [How to claim premium](claim-premium.md)
- [Rates and premiums](../../concepts/rates-and-premiums.md)
