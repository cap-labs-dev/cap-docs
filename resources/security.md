---
description: How to report a vulnerability, and where to find audits.
---

# Security

Report a vulnerability in Cap privately, before you tell anyone else.

## Report a vulnerability

Use the [Sherlock bug bounty](https://audits.sherlock.xyz/bug-bounties/114). It pays up to $1m, and its page lists the scope and rules.

[PLACEHOLDER: whether the bounty covers the v2 contracts]

If the bounty does not cover your finding, contact the team directly.

[PLACEHOLDER: security contact address and encryption key]

Do not open a public GitHub issue or post in Telegram about an unfixed vulnerability.

## Audits

The [Audits](audits.md) page lists published reports.

## Check a contract address

Compare any address with the [Addresses](../reference/addresses.md) page before you use it. For a facility, tranche or vault, ask the `Registry` whether it created the address:

```bash
cast call $REGISTRY "isMarket(address)(bool)" $MARKET --rpc-url $RPC
cast call $REGISTRY "isTranche(address)(bool)" $TRANCHE --rpc-url $RPC
cast call $REGISTRY "isUnderwriter(address)(bool)" $VAULT --rpc-url $RPC
```
