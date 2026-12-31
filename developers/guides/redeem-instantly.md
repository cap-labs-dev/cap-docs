---
description: Take out whatever is available now from cUSD, a tranche or a vault.
---

# How to redeem instantly

**In code:** cUSD = `Stablecoin` · Vault = `Underwriter`

Use `instantRedeem` to turn a wallet balance into USDC or collateral, up to the amount available now. The same calls work on cUSD, tranche shares and vault shares. For stcUSD, [unstake](unstake-stcusd.md) first.

{% hint style="warning" %}
Do not call `redeem` for this. On these contracts, `redeem` claims a queued request and does not touch your wallet balance.
{% endhint %}

## Before you begin

- Hold cUSD, tranche shares or vault shares.
- Finish the setup in [Conventions](../conventions.md). The examples use cUSD. For a tranche or vault, replace `$CUSD` with its address.

## Steps

1. Read `maxInstantRedeem` for your address.
2. Call `instantRedeem` with that amount or less.

{% tabs %}
{% tab title="cast" %}
```bash
NOW=$(cast call $CUSD "maxInstantRedeem(address)(uint256)" $ME --rpc-url $RPC | cut -d' ' -f1)
cast send $CUSD "instantRedeem(uint256,address,address)" $NOW $ME $ME --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { parseAbi } from 'viem'
import { account, address, confirm, publicClient, walletClient } from './client'

const cusd = {
  address: address('CUSD'),
  abi: parseAbi([
    'function maxInstantRedeem(address owner) view returns (uint256)',
    'function instantRedeem(uint256 shares, address receiver, address owner) returns (uint256)',
  ]),
} as const

const available = await publicClient.readContract({
  ...cusd, functionName: 'maxInstantRedeem', args: [account.address],
})
await confirm(await walletClient.writeContract({
  ...cusd, functionName: 'instantRedeem', args: [available, account.address, account.address],
}))
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IInstantRedeem {
    function maxInstantRedeem(address owner) external view returns (uint256 shares);
    function instantRedeem(uint256 shares, address receiver, address owner) external returns (uint256 assets);
}

contract RedeemInstantly {
    /// Redeems shares this contract holds. Works on cUSD, tranches and vaults
    function redeem(IInstantRedeem target, uint256 shares, uint256 minAssets) external returns (uint256 assets) {
        uint256 available = target.maxInstantRedeem(address(this));
        if (shares > available) shares = available;
        assets = target.instantRedeem(shares, msg.sender, address(this));
        require(assets >= minAssets, "too little received");
    }
}
```
{% endtab %}
{% endtabs %}

`instantRedeem` has no minimum output. If your contract needs one, check the returned amount, as the Solidity example does.

## Verify

Read your balance of the asset you received.

```bash
cast call $USDC "balanceOf(address)(uint256)" $ME --rpc-url $RPC
```

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `ERC4626ExceededMaxRedeem` | The amount is above `maxInstantRedeem`. Redeem less and [queue the rest](request-redemption.md) |
| `maxInstantRedeem` returns 0 on cUSD | The reserve is owed to the queue or invested, or cUSD is paused |
| `maxInstantRedeem` returns 0 on a tranche | The collateral is locked by debt, or its price is unavailable |
| `maxInstantRedeem` returns 0 on a vault | The vault has no idle collateral left after the queue |
| `PreviewNotSupported` | Use `convertToAssets` or `quoteWithdraw` instead of `previewRedeem` and `previewWithdraw` |

## Related

- [How to request a redemption](request-redemption.md)
- [Withdrawals](../../concepts/withdrawals.md)
