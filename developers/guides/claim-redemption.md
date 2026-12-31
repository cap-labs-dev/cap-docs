---
description: Collect USDC or collateral from a queued request.
---

# How to claim a redemption

**In code:** Withdrawal queue = ERC-7540 redeem requests

Claim a queued request once it is ready. The payout is priced when you claim, so check it rather than assuming the value on the day you queued.

## Before you begin

- [Request a redemption](request-redemption.md) and keep its ID.
- Finish the setup in [Conventions](../conventions.md). For a tranche or vault, replace `$CUSD` with its address.

## Steps

1. Read `maxRedeem` for your address. On these contracts it returns the shares you can claim now.
2. Call `redeem` with that amount. It claims across your requests, oldest first.

{% tabs %}
{% tab title="cast" %}
```bash
READY=$(cast call $CUSD "maxRedeem(address)(uint256)" $ME --rpc-url $RPC | cut -d' ' -f1)
cast send $CUSD "redeem(uint256,address,address)" $READY $ME $ME --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { erc4626Abi } from 'viem'
import { account, address, confirm, publicClient, walletClient } from './client'

const cusd = { address: address('CUSD'), abi: erc4626Abi } as const

const ready = await publicClient.readContract({
  ...cusd, functionName: 'maxRedeem', args: [account.address],
})
if (ready === 0n) throw new Error('Nothing to claim yet')
await confirm(await walletClient.writeContract({
  ...cusd, functionName: 'redeem', args: [ready, account.address, account.address],
}))
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IRedeemQueue {
    function claimableRedeemRequest(uint256 requestId, address controller) external view returns (uint256 shares);
    function redeem(uint256 requestId, uint256 shares, address receiver, address controller)
        external
        returns (uint256 assets);
}

contract ClaimRedemption {
    /// Claims one request that this contract controls
    function claim(IRedeemQueue target, uint256 requestId, uint256 minAssets) external returns (uint256 assets) {
        uint256 shares = target.claimableRedeemRequest(requestId, address(this));
        require(shares > 0, "nothing to claim yet");
        assets = target.redeem(requestId, shares, msg.sender, address(this));
        require(assets >= minAssets, "too little received");
    }
}
```
{% endtab %}
{% endtabs %}

If an address has many requests, claim one at a time with `redeem(uint256 requestId, uint256 shares, address receiver, address controller)`. Anyone can transfer a request to you, so a long list can make the combined claim too expensive to run.

## Claim for someone else

The controller must first call `setOperator(address operator, bool approved)`. A token allowance is enough to create a request and is not enough to claim one. An operator chooses where the payout goes, so authenticate every instruction you act on.

## Verify

`maxRedeem` returns 0 when nothing is left to claim now. Your USDC or collateral balance rises by the payout.

```bash
cast call $CUSD "maxRedeem(address)(uint256)" $ME --rpc-url $RPC
```

## Troubleshooting

| Error | Fix |
| --- | --- |
| `ERC4626ExceededMaxRedeem` | You asked for more than is claimable now, or the request ID is closed or belongs to another controller. Read `maxRedeem` or `claimableRedeemRequest` again, since both can fall |
| `NotAuthorized` | The caller is not the controller or its operator |

## Related

- [Withdrawals](../../concepts/withdrawals.md)
- [How to redeem instantly](redeem-instantly.md)
