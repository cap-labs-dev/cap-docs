---
description: Push back a fixed-term loan's due date.
---

# How to extend a fixed-term loan

**In code:** Facility = `FixedMarket`

Extend a fixed-term loan to move its due date. The facility charges premium on the loan's full outstanding debt for the added time.

## Before you begin

- Hold the facility's borrower role. Any borrower on the facility can extend any of its loans.
- Know the loan ID.
- Check that the new total fits the credit limit. The premium is added to the debt.
- Finish the setup in [Conventions](../conventions.md).

## Steps

1. Read the loan's debt and expiry.
2. Quote the premium with `premiumForExtension`.
3. Call `extend` with the loan ID, the added seconds and the maximum premium.

{% tabs %}
{% tab title="cast" %}
```bash
LOAN_ID=0
EXTENSION=2592000 # 30 days
MAX_PREMIUM=5000000000000000000000 # 5,000 cUSD

cast call $MARKET "expiry(uint256)(uint256)" $LOAN_ID --rpc-url $RPC
DEBT=$(cast call $MARKET "debt(uint256)(uint256)" $LOAN_ID --rpc-url $RPC | cut -d' ' -f1)
cast call $MARKET "premiumForExtension(uint256,uint256)(uint256,uint256)" $DEBT $EXTENSION --rpc-url $RPC
cast send $MARKET "extend(uint256,uint256,uint256)" $LOAN_ID $EXTENSION $MAX_PREMIUM --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { parseAbi } from 'viem'
import { address, confirm, publicClient, walletClient } from './client'

const market = {
  address: address('MARKET'),
  abi: parseAbi([
    'function debt(uint256 id) view returns (uint256)',
    'function premiumForExtension(uint256 debt, uint256 term) view returns (uint256, uint256)',
    'function extend(uint256 id, uint256 extension, uint256 maxPremium) returns (uint256)',
  ]),
} as const
const loanId = 0n
const extension = 30n * 24n * 60n * 60n

const debt = await publicClient.readContract({ ...market, functionName: 'debt', args: [loanId] })
const [liquidity, underwriting] = await publicClient.readContract({
  ...market, functionName: 'premiumForExtension', args: [debt, extension],
})
// Allow the price to rise 1% before the transaction lands
const maxPremium = ((liquidity + underwriting) * 101n) / 100n

await confirm(await walletClient.writeContract({
  ...market, functionName: 'extend', args: [loanId, extension, maxPremium],
}))
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IFixedFacility {
    function extend(uint256 id, uint256 extension, uint256 maxPremium) external returns (uint256 actualExtension);
    function expiry(uint256 id) external view returns (uint256);
}

contract LoanExtender {
    /// Extends a loan. This contract must hold the borrower role
    function extend(IFixedFacility market, uint256 id, uint256 extension, uint256 maxPremium)
        external
        returns (uint256 newExpiry)
    {
        market.extend(id, extension, maxPremium);
        newExpiry = market.expiry(id);
    }
}
```
{% endtab %}
{% endtabs %}

## Limits on the added time

| Loan | Allowed extension | Time charged |
| --- | --- | --- |
| Not expired | Up to `maximumTermLimit()` less the time remaining | The extension |
| Expired | Between `minimumTermLimit()` and `maximumTermLimit()` | The extension plus the overdue time |

An expired loan's new term starts now. **Example.** A loan is 2 days overdue and you extend it by 30 days. It expires 30 days from now, and you pay premium for 32 days.

## Verify

Read the new expiry, a Unix timestamp in seconds.

```bash
cast call $MARKET "expiry(uint256)(uint256)" $LOAN_ID --rpc-url $RPC
```

## Troubleshooting

| Error | Fix |
| --- | --- |
| `InvalidTerm` | The extension is outside the limits above |
| `PremiumExceedsLimit` | The premium is above `maxPremium`. For an expired loan, quote with the overdue time added |
| `InsufficientLiquidity` | The new debt is above the credit limit. Repay part of it first |
| `LoanClosed` | The loan is already repaid |
| `Defaulted` | The facility has debt marked as defaulted |

## Related

- [How to repay a loan](repay.md)
- [Floating and fixed-term loans](../../concepts/loans.md)
