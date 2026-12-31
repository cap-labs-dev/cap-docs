---
description: Turn stcUSD back into cUSD in one transaction.
---

# How to unstake stcUSD

**In code:** stcUSD = `Wrapper`

Unstake stcUSD to get cUSD back immediately. There is no queue. To reach USDC, redeem the cUSD afterwards.

## Before you begin

- Hold stcUSD, and finish the setup in [Conventions](../conventions.md).
- No approval is needed when you redeem your own stcUSD.

## Steps

1. Read your stcUSD balance.
2. Call `redeem` with the amount, the receiver and the owner.

{% tabs %}
{% tab title="cast" %}
```bash
SHARES=$(cast call $STCUSD "balanceOf(address)(uint256)" $ME --rpc-url $RPC | cut -d' ' -f1)
cast send $STCUSD "redeem(uint256,address,address)" $SHARES $ME $ME --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { erc4626Abi } from 'viem'
import { account, address, confirm, publicClient, walletClient } from './client'

const stcusd = { address: address('STCUSD'), abi: erc4626Abi } as const

const shares = await publicClient.readContract({
  ...stcusd, functionName: 'balanceOf', args: [account.address],
})
await confirm(await walletClient.writeContract({
  ...stcusd, functionName: 'redeem', args: [shares, account.address, account.address],
}))
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IStcUSD {
    function redeem(uint256 shares, address receiver, address owner) external returns (uint256 assets);
}

contract UnstakeStcusd {
    IStcUSD public immutable stcusd;

    constructor(IStcUSD stcusd_) {
        stcusd = stcusd_;
    }

    /// Redeems the caller's stcUSD. The caller must first approve this contract to spend it
    function unstake(uint256 shares) external returns (uint256 cusdAmount) {
        cusdAmount = stcusd.redeem(shares, msg.sender, msg.sender);
    }
}
```
{% endtab %}
{% endtabs %}

To receive an exact amount of cUSD instead, call `withdraw(uint256 assets, address receiver, address owner)`.

## Verify

Your cUSD balance rises by the value of the stcUSD you redeemed.

```bash
cast call $CUSD "balanceOf(address)(uint256)" $ME --rpc-url $RPC
```

## Troubleshooting

| Error | Fix |
| --- | --- |
| `ERC4626ExceededMaxRedeem` | The amount is above the owner's stcUSD balance |
| `ERC20InsufficientAllowance` | The caller is not the owner and has no stcUSD allowance from them |

## Related

- [How to redeem instantly](redeem-instantly.md), to turn cUSD into USDC
- [stcUSD contract](../contracts/stcusd.md)
