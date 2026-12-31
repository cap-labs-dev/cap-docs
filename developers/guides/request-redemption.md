---
description: Queue shares that cannot be redeemed now.
---

# How to request a redemption

**In code:** Withdrawal queue = ERC-7540 redeem requests

Queue cUSD, tranche shares or vault shares when less is available than you want to take out. Requests are filled oldest first.

## Before you begin

- [Redeem what is available instantly](redeem-instantly.md) first.
- Accept the terms of the queue. A request cannot be cancelled, stops earning, and can lose value until you claim it.
- Finish the setup in [Conventions](../conventions.md). For a tranche or vault, replace `$CUSD` with its address.

## Steps

1. Call `requestRedeem` with the shares, the controller and the owner. The controller is the address that can claim.
2. Save the request ID.

{% tabs %}
{% tab title="cast" %}
```bash
REST=100000000000000000000 # 100 cUSD

cast send $CUSD "requestRedeem(uint256,address,address)" $REST $ME $ME --rpc-url $RPC --account $ACCOUNT

# IDs of your open requests
cast call $CUSD "requestsOf(address)(uint256[])" $ME --rpc-url $RPC
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { parseAbi, parseEventLogs, parseUnits } from 'viem'
import { account, address, confirm, walletClient } from './client'

const abi = parseAbi([
  'function requestRedeem(uint256 shares, address controller, address owner) returns (uint256 requestId)',
  'event RedeemRequest(address indexed controller, address indexed owner, uint256 indexed requestId, address sender, uint256 shares)',
])

const receipt = await confirm(await walletClient.writeContract({
  address: address('CUSD'), abi, functionName: 'requestRedeem',
  args: [parseUnits('100', 18), account.address, account.address],
}))
const [request] = parseEventLogs({ abi, eventName: 'RedeemRequest', logs: receipt.logs })
console.log('Request ID', request.args.requestId)
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IRedeemQueue {
    function requestRedeem(uint256 shares, address controller, address owner) external returns (uint256 requestId);
}

contract RequestRedemption {
    event Requested(address target, uint256 requestId, uint256 shares);

    /// Queues shares this contract holds. This contract stays the controller, so only it can claim
    function request(IRedeemQueue target, uint256 shares) external returns (uint256 requestId) {
        requestId = target.requestRedeem(shares, address(this), address(this));
        emit Requested(address(target), requestId, shares);
    }
}
```
{% endtab %}
{% endtabs %}

## Verify

Read how much of the request is waiting and how much is ready. The two add up to the unclaimed shares.

```bash
ID=1
cast call $CUSD "pendingRedeemRequest(uint256,address)(uint256)" $ID $ME --rpc-url $RPC
cast call $CUSD "claimableRedeemRequest(uint256,address)(uint256)" $ID $ME --rpc-url $RPC
```

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `ERC20InsufficientBalance` | The owner holds fewer shares than requested |
| `ERC20InsufficientAllowance` | The caller is neither the owner nor an operator, and has no share allowance |
| `ZeroShares` | Request more than zero |
| Both values read 0 | The request is fully claimed, or the second argument is not its controller |

To hand a request to another address, call `transferRequest(uint256 requestId, address to)`.

## Related

- [How to claim a redemption](claim-redemption.md)
- [Shared functions](../contracts/shared-functions.md)
