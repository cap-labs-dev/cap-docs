---
description: Burn cUSD to reduce a facility's debt.
---

# How to repay a loan

**In code:** Facility = `FloatingMarket` or `FixedMarket`

Repay a loan in part or in full with cUSD. Anyone can repay any facility's debt, at any time.

## Before you begin

- Hold enough cUSD. If you have USDC, [deposit it for cUSD](deposit-usdc.md) first.
- You need no approval. `repay` burns cUSD straight from the caller.
- For a fixed-term loan, know its ID. [Read the loans](read-protocol-data.md#list-fixed-term-loans) if you do not.
- Finish the setup in [Conventions](../conventions.md).

{% hint style="info" %}
Repaying a fixed-term loan early does not refund premium for the unused days.
{% endhint %}

## Repay a floating facility

1. Call `repay` with the amount. Use the maximum value to clear all of it, because debt grows every second.

{% tabs %}
{% tab title="cast" %}
```bash
AMOUNT=50000000000000000000000 # 50,000 cUSD. For everything, use $(cast max-uint)
cast send $MARKET "repay(uint256)" $AMOUNT --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { parseAbi, parseUnits } from 'viem'
import { address, confirm, walletClient } from './client'

// For the full balance, use maxUint256 from viem
await confirm(await walletClient.writeContract({
  address: address('MARKET'), abi: parseAbi(['function repay(uint256 amount) returns (uint256)']),
  functionName: 'repay', args: [parseUnits('50000', 18)],
}))
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IFloatingFacility {
    function repay(uint256 amount) external returns (uint256 repaid);
}

contract FloatingRepayer {
    /// Repays with cUSD this contract holds. No approval is needed
    function repay(IFloatingFacility market, uint256 amount) external returns (uint256 repaid) {
        repaid = market.repay(amount);
    }
}
```
{% endtab %}
{% endtabs %}

## Repay a fixed-term loan

1. Read the loan's debt.
2. Call `repay` with the loan ID and the amount.

{% tabs %}
{% tab title="cast" %}
```bash
LOAN_ID=0
AMOUNT=50000000000000000000000 # 50,000 cUSD. For everything, use $(cast max-uint)

cast call $MARKET "debt(uint256)(uint256)" $LOAN_ID --rpc-url $RPC
cast send $MARKET "repay(uint256,uint256)" $LOAN_ID $AMOUNT --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { parseAbi, parseUnits } from 'viem'
import { address, confirm, publicClient, walletClient } from './client'

const market = {
  address: address('MARKET'),
  abi: parseAbi([
    'function debt(uint256 id) view returns (uint256)',
    'function repay(uint256 id, uint256 amount) returns (uint256)',
  ]),
} as const
const loanId = 0n

console.log('Owed', await publicClient.readContract({ ...market, functionName: 'debt', args: [loanId] }))
// For the full balance, use maxUint256 from viem
await confirm(await walletClient.writeContract({
  ...market, functionName: 'repay', args: [loanId, parseUnits('50000', 18)],
}))
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IFixedFacility {
    function repay(uint256 id, uint256 amount) external returns (uint256 repaid);
}

contract FixedRepayer {
    /// Repays with cUSD this contract holds. No approval is needed
    function repay(IFixedFacility market, uint256 loanId, uint256 amount) external returns (uint256 repaid) {
        repaid = market.repay(loanId, amount);
    }
}
```
{% endtab %}
{% endtabs %}

If the amount is above what you owe, the facility takes only what is owed.

## Verify

Debt falls by the amount repaid.

```bash
cast call $MARKET "totalDebt()(uint256)" --rpc-url $RPC
```

## Troubleshooting

| Error | Fix |
| --- | --- |
| `ERC20InsufficientBalance` | The caller holds less cUSD than the amount |
| `InvalidAmount` | Nothing is left to repay. Either the loan is closed, or all the remaining debt is marked as defaulted |
| `LoanNotFound` | The loan ID does not exist. IDs start at 0 |
| `EnforcedPause` | cUSD is paused, so it cannot be burned |

## Related

- [How to extend a fixed-term loan](extend-loan.md)
- [How to borrow](borrow.md)
