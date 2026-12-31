---
description: Draw cUSD from a floating or fixed-term facility.
---

# How to borrow

**In code:** Facility = `FloatingMarket` or `FixedMarket` · Underwriting rate = `underwriterRate`

Draw cUSD from a facility that has admitted your address. Loans are paid out in cUSD, which you can redeem for USDC.

## Before you begin

- Hold the facility's borrower role. The facility owner grants it.
- [Check health](check-health.md) for the amount you want.
- Finish the setup in [Conventions](../conventions.md). Set `$MARKET` to the facility address.
- Know the facility type. A fixed-term facility answers `loanCount()`. A floating one reverts.

## Borrow from a floating facility

1. Read `availableCredit`.
2. Call `borrow` with the recipient and the amount.

{% tabs %}
{% tab title="cast" %}
```bash
PRINCIPAL=100000000000000000000000 # 100,000 cUSD

cast call $MARKET "availableCredit()(uint256)" --rpc-url $RPC
cast send $MARKET "borrow(address,uint256)" $ME $PRINCIPAL --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { parseAbi, parseUnits } from 'viem'
import { account, address, confirm, publicClient, walletClient } from './client'

const market = {
  address: address('MARKET'),
  abi: parseAbi([
    'function availableCredit() view returns (uint256)',
    'function borrow(address recipient, uint256 principal) returns (uint256)',
  ]),
} as const

const principal = parseUnits('100000', 18)
const available = await publicClient.readContract({ ...market, functionName: 'availableCredit' })
if (principal > available) throw new Error('Above available credit')

await confirm(await walletClient.writeContract({
  ...market, functionName: 'borrow', args: [account.address, principal],
}))
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IFloatingFacility {
    function borrow(address recipient, uint256 principal) external returns (uint256 actualPrincipal);
    function healthiness() external view returns (uint256);
}

contract FloatingBorrower {
    IFloatingFacility public immutable market;

    constructor(IFloatingFacility market_) {
        market = market_;
    }

    /// Draws cUSD. This contract must hold the borrower role
    function borrow(address recipient, uint256 principal, uint256 minHealth) external returns (uint256 drawn) {
        drawn = market.borrow(recipient, principal);
        require(market.healthiness() >= minHealth, "health too low");
    }
}
```
{% endtab %}
{% endtabs %}

## Borrow from a fixed-term facility

Premium for the whole term is added to your debt when the loan opens. You set the most you will pay with `maxPremium`.

1. Read `maxPrincipal` for the term. It is the largest draw that fits together with its premium.
2. Quote the premium with `premiumForBorrow`.
3. Call `borrow` with the recipient, amount, term and maximum premium. It returns the loan ID.

{% tabs %}
{% tab title="cast" %}
```bash
PRINCIPAL=100000000000000000000000 # 100,000 cUSD
TERM=7776000 # 90 days
MAX_PREMIUM=5000000000000000000000 # 5,000 cUSD

cast call $MARKET "maxPrincipal(uint256)(uint256)" $TERM --rpc-url $RPC
cast call $MARKET "premiumForBorrow(uint256,uint256)(uint256,uint256)" $PRINCIPAL $TERM --rpc-url $RPC
cast send $MARKET "borrow(address,uint256,uint256,uint256)" $ME $PRINCIPAL $TERM $MAX_PREMIUM --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { parseAbi, parseEventLogs, parseUnits } from 'viem'
import { account, address, confirm, publicClient, walletClient } from './client'

const abi = parseAbi([
  'function premiumForBorrow(uint256 principal, uint256 term) view returns (uint256, uint256)',
  'function borrow(address recipient, uint256 principal, uint256 term, uint256 maxPremium) returns (uint256, uint256)',
  'event BorrowFixed(uint256 indexed id, address indexed recipient, uint256 term, uint256 principal, uint256 premium)',
])
const market = { address: address('MARKET'), abi } as const

const principal = parseUnits('100000', 18)
const term = 90n * 24n * 60n * 60n

const [liquidity, underwriting] = await publicClient.readContract({
  ...market, functionName: 'premiumForBorrow', args: [principal, term],
})
// Allow the price to rise 1% before the transaction lands
const maxPremium = ((liquidity + underwriting) * 101n) / 100n

const receipt = await confirm(await walletClient.writeContract({
  ...market, functionName: 'borrow', args: [account.address, principal, term, maxPremium],
}))
const [loan] = parseEventLogs({ abi, eventName: 'BorrowFixed', logs: receipt.logs })
console.log('Loan ID', loan.args.id, 'premium', loan.args.premium)
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IFixedFacility {
    function borrow(address recipient, uint256 principal, uint256 term, uint256 maxPremium)
        external
        returns (uint256 id, uint256 actualPrincipal);
}

contract FixedBorrower {
    IFixedFacility public immutable market;
    uint256[] public loanIds;

    constructor(IFixedFacility market_) {
        market = market_;
    }

    /// Opens a loan. This contract must hold the borrower role
    function borrow(address recipient, uint256 principal, uint256 term, uint256 maxPremium)
        external
        returns (uint256 id)
    {
        (id,) = market.borrow(recipient, principal, term, maxPremium);
        loanIds.push(id);
    }
}
```
{% endtab %}
{% endtabs %}

To add to a loan that has not expired, call `borrowMore(uint256 id, address recipient, uint256 principal, uint256 maxPremium)`. The remaining term must be at least the facility's minimum.

## Receive USDC

Loans pay out in cUSD. [Redeem it](redeem-instantly.md) to receive USDC, up to what the reserve holds.

## Verify

Your cUSD balance rises by the principal. The facility's debt rises by the principal, plus the premium on a fixed-term loan.

```bash
cast call $MARKET "totalDebt()(uint256)" --rpc-url $RPC
```

## Troubleshooting

| Error | Fix |
| --- | --- |
| `AccessManagedUnauthorized` | Your address does not hold the borrower role. Ask the facility owner |
| `InsufficientLiquidity` | The draw and its premium exceed available credit. On a fixed-term facility, use `maxPrincipal`, because a draw equal to `availableCredit()` leaves no room for premium |
| `PremiumExceedsLimit` | The premium is above `maxPremium`. Quote again |
| `InvalidTerm` | The term is outside `minimumTermLimit()` and `maximumTermLimit()` |
| `Defaulted` | The facility has debt marked as defaulted. Nobody can borrow until it is cleared |
| `InvalidPrice` | No valid collateral price is available |

## Related

- [How to repay a loan](repay.md)
- [Floating and fixed-term loans](../../concepts/loans.md)
