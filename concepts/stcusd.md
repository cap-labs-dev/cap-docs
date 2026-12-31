---
description: Staked cUSD, which earns premium without claiming.
---

# stcUSD

stcUSD is staked cUSD. Its value in cUSD rises as borrowers' premium vests, so there is nothing to claim.

## The problem it solves

cUSD holders have to opt in and claim premium themselves. stcUSD opts in for everyone who holds it. It collects premium on each deposit and withdrawal, and adds it to the value of every stcUSD.

## How it works

You stake cUSD and receive stcUSD at the current price. When you unstake, you receive cUSD at the price on that day.

**Example.** 1 stcUSD is worth 1.05 cUSD when you stake 1,050 cUSD, so you receive 1,000 stcUSD. The price later rises to 1.08. Unstaking returns 1,080 cUSD.

Going from USDC to stcUSD takes two transactions: mint cUSD, then stake it. Each may need a token approval first.

## Leaving

Unstaking returns cUSD immediately and has no queue. Turning that cUSD into USDC depends on the [reserve](reserve.md). If the reserve is short, the [queue](withdrawals.md) is on cUSD.

## What it is not

stcUSD does not pay a fixed rate. Its return depends on how much borrowers owe, the liquidity rate, and how much cUSD has opted in. stcUSD can also lose value: it holds cUSD, so it carries any [bad debt](liquidation-and-losses.md#bad-debt).

## Next step

[How to stake cUSD for stcUSD](../developers/guides/stake-cusd.md)
