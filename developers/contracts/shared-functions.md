---
description: Premium and withdrawal functions on cUSD, tranches and vaults.
---

# Shared functions

**In code:** Withdrawal queue = ERC-7540 redeem requests

cUSD, tranches and vaults all include the functions on this page. stcUSD does not.

## Differences from ERC-4626

Read this first if you use a generic vault adapter.

| Function | Behaviour on cUSD, tranches and vaults |
| --- | --- |
| `redeem`, `withdraw` | Claim a queued request. They do not redeem a wallet balance |
| `maxRedeem`, `maxWithdraw` | Report claimable requests, not the balance |
| `previewRedeem`, `previewWithdraw` | Revert. Use `convertToAssets` or `quoteWithdraw` |
| `instantRedeem`, `instantWithdraw` | Redeem from a wallet balance |

## Premium functions

| Function | Effect |
| --- | --- |
| `optIn()`, `optOut()` | Starts or stops earning for the caller |
| `claim(address recipient)` | Pays the caller's vested premium in cUSD and returns the amount |
| `claimable(address user)` | Premium the user can claim now |
| `optedIn(address account)` | Whether the account earns |
| `stakedSupply()` | Shares that are earning |
| `remaining()` | Premium not yet vested |
| `vestingPeriod()` | Vesting period in seconds |
| `premiumPerSecond()` | Current release rate |

Queued shares move to the contract and stop earning. Premium earned before that stays claimable.

## Instant withdrawal functions

| Function | Effect |
| --- | --- |
| `maxInstantRedeem(address _owner)` | Shares the owner can redeem now |
| `maxInstantWithdraw(address _owner)` | The same, in assets |
| `instantRedeem(uint256 _shares, address _receiver, address _owner)` | Redeems now and returns the assets paid |
| `instantWithdraw(uint256 _assets, address _receiver, address _owner)` | Pays an exact asset amount now and returns the shares burned |
| `quoteWithdraw(uint256 assets)` | Shares needed for an asset amount |

## Queue functions

| Function | Effect |
| --- | --- |
| `requestRedeem(uint256 _shares, address _controller, address _owner)` | Queues shares and returns a request ID |
| `requestsOf(address controller)` | Open request IDs |
| `controllerOf(uint256 _requestId)` | Who controls a request |
| `pendingRedeemRequest(uint256 _requestId, address _controller)` | Shares still waiting |
| `claimableRedeemRequest(uint256 _requestId, address _controller)` | Shares that can be claimed now |
| `redeem(uint256 _shares, address _receiver, address _controller)` | Claims across requests, oldest first, and returns the assets paid |
| `redeem(uint256 _requestId, uint256 _shares, address _receiver, address _controller)` | Claims one request |
| `withdraw(uint256 _assets, address _receiver, address _controller)` | Claims an exact asset amount across requests |
| `withdraw(uint256 _requestId, uint256 _assets, address _receiver, address _controller)` | Claims an exact asset amount from one request |
| `transferRequest(uint256 _requestId, address _to)` | Hands a request to another address |
| `setOperator(address operator, bool approved)` | Lets another address claim and transfer requests |
| `redemptionQueue()` | Total shares waiting |

## Notes

- Claims have no minimum output. Check the returned amount in your own contract.
- A claimable amount can fall before you claim it.
- Accounts with many requests should claim by ID, because a combined claim can cost too much gas.
- An operator chooses where the payout goes, so approve only addresses you trust.

## Example

Read what an address can redeem now and what it can claim from the queue.

```bash
cast call $CUSD "maxInstantRedeem(address)(uint256)" $ME --rpc-url $RPC
cast call $CUSD "maxRedeem(address)(uint256)" $ME --rpc-url $RPC
```

## See also

- [How to redeem instantly](../guides/redeem-instantly.md), [request](../guides/request-redemption.md) and [claim](../guides/claim-redemption.md)
- [How to opt in to premium](../guides/opt-in.md)
