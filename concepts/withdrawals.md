---
description: What you can take out now, and how the queue pays the rest.
---

# Withdrawals

A withdrawal has two parts: you take what is available now and queue the rest. cUSD, tranche shares and vault shares share this system.

## The problem it solves

Backing can be on loan or locked behind debt when you want to leave. A queue pays people in the order they asked, so nobody has to keep retrying or race others to the next available dollar.

## How it works

| Position | Available instantly |
| --- | --- |
| stcUSD | All of it, into cUSD |
| cUSD | USDC in the reserve, less what the queue is owed |
| Tranche shares | Collateral not locked by debt, less the queue |
| Vault shares | The vault's idle collateral, less the queue |

**Example.** The reserve holds 50,000 USDC and the queue is owed 44,000. A holder of 10,000 cUSD can redeem 6,000 now and queue 4,000.

## The queue

Requests are filled oldest first. Each has an ID, and anyone can read its status. You can transfer a request to another address.

Know these limits before you queue:

- You cannot cancel a request.
- Queued shares stop earning and can still lose value.
- The payout is set when you claim. A claimable amount can fall before then if liquidity drops.

## Locked collateral

Debt locks collateral from the most junior tranche upward. Senior collateral is locked only for debt that the junior tranches cannot back.

**Example.** A facility owes $3M. Its senior tranche holds $8M and its junior tranche $2M. Both capital caps are above those amounts. Each dollar of collateral can back $0.70 of debt, which is the liquidation threshold less the buffer.

| Tranche | Debt it backs | Must stay | Can leave |
| --- | --- | --- | --- |
| Junior | $1.4M | $2M | $0 |
| Senior | $1.6M | About $2.29M | About $5.71M |

A capital cap also limits how much debt a junior tranche can back here. Lowering a junior cap can lock more senior collateral.

## What it is not

A queue position is not a reserved payout. The request records a number of shares. Their value and availability are worked out when you claim.

## Next step

[How to redeem instantly](../developers/guides/redeem-instantly.md)
