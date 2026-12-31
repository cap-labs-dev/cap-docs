---
description: Reference for FloatingMarket, where debt compounds over time.
---

# Floating facility contract

**In code:** Facility = `FloatingMarket`

`FloatingMarket` keeps one running debt balance for the whole facility. Debt grows continuously. Settings and health are on the [Facilities](facilities.md) page.

## Write functions

| Function | Caller | Effect |
| --- | --- | --- |
| `borrow(address recipient, uint256 principal)` | Borrower | Mints cUSD to the recipient and returns the amount drawn |
| `repay(uint256 amount)` | Anyone | Burns the caller's cUSD and returns the amount repaid |
| `chargePremium()` | Anyone | Pays accrued premium into the vesting pools |
| `liquidate(address recipient, uint256 amount)` | Liquidator | Repays debt and sends collateral to the recipient. Returns the amount repaid and the value taken |
| `writeOff()` | Guardian | Moves unrecoverable debt to bad debt and returns the amount |

Pass `type(uint256).max` to `borrow` for all available credit, or to `repay` for all debt that is not marked as defaulted.

## View functions

| Function | Returns |
| --- | --- |
| `premium()` | Accrued liquidity and underwriting premium not yet paid out |
| `index()` | Growth factor applied to the debt |
| `lastPremiumUpdate()` | When premium was last paid out |

## Notes

- Debt grows whether or not anyone calls `chargePremium()`. The call only decides when holders start receiving the premium.
- `borrow`, `repay`, `liquidate` and `writeOff` charge accrued premium first.
- Rounding can make the amount drawn or repaid differ slightly from the amount you pass. Use the returned value.

## Example

Read premium that has accrued and has not been paid out.

```bash
cast call $MARKET "premium()(uint256,uint256)" --rpc-url $RPC
```

## See also

- [How to borrow](../guides/borrow.md) and [How to repay a loan](../guides/repay.md)
- [How to liquidate a facility](../guides/liquidate.md)
