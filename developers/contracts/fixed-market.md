---
description: Reference for FixedMarket, where each loan has its own term and upfront premium.
---

# Fixed-term facility contract

**In code:** Facility = `FixedMarket`

`FixedMarket` keeps a separate debt and expiry for each loan and charges the full premium when a loan opens. Settings and health are on the [Facilities](facilities.md) page.

## Write functions

| Function | Caller | Effect |
| --- | --- | --- |
| `borrow(address recipient, uint256 principal, uint256 term, uint256 maxPremium)` | Borrower | Opens a loan. Returns its ID and the principal |
| `borrowMore(uint256 id, address recipient, uint256 principal, uint256 maxPremium)` | Borrower | Adds to a loan that has not expired. The remaining term must be at least the minimum |
| `extend(uint256 id, uint256 extension, uint256 maxPremium)` | Borrower | Adds time and charges premium on the whole loan. Returns the time added |
| `repay(uint256 id, uint256 amount)` | Anyone | Burns the caller's cUSD and returns the amount repaid |
| `extendAdmin(uint256 id, uint256 extension, uint256 maxPremium)` | Keeper | Rolls an expired loan after the grace period |
| `liquidate(uint256[] ids, address recipient, uint256 amount)` | Liquidator | Repays the listed loans and sends collateral to the recipient. IDs must be in ascending order |
| `writeOff(uint256 id)` | Guardian | Moves a loan's unrecoverable debt to bad debt and returns the amount |
| `setTermLimits(uint256 _maximumTermLimit, uint256 _minimumTermLimit)` | Governor | Changes the limits. Existing loans keep their expiry |

Pass `type(uint256).max` as the principal for the largest draw that fits, as the term for the maximum term, or as the extension for the longest one allowed.

## View functions

| Function | Returns |
| --- | --- |
| `loanCount()` | Number of loans. IDs run from 0 to `loanCount() - 1` |
| `debt(uint256 id)`, `expiry(uint256 id)` | One loan's debt, and its expiry as a Unix timestamp |
| `premiumForBorrow(uint256 principal, uint256 term)` | Liquidity and underwriting premium for a new draw |
| `premiumForExtension(uint256 chargeableDebt, uint256 term)` | The same for an extension |
| `maxPrincipal(uint256 term)` | Largest draw that fits with its premium |
| `minimumTermLimit()`, `maximumTermLimit()`, `grace()` | Term settings in seconds |

## Notes

- Quotes can change before your transaction lands. Protect every draw and extension with `maxPremium`.
- Extending an expired loan adds the overdue time to the term being charged.
- `extendAdmin` does not check the credit limit, so a rolled loan can take the facility above it.
- Repaying early does not refund premium.

## Example

Quote a 90-day draw of 100,000 cUSD. The two results are the liquidity premium and the underwriting premium.

```bash
cast call $MARKET "premiumForBorrow(uint256,uint256)(uint256,uint256)" 100000000000000000000000 7776000 --rpc-url $RPC
```

## See also

- [How to borrow](../guides/borrow.md) and [How to extend a fixed-term loan](../guides/extend-loan.md)
- [Floating and fixed-term loans](../../concepts/loans.md)
