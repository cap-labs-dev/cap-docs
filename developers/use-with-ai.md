---
description: Connect an AI assistant to these docs so it answers from current pages.
---

# Use with AI

You can connect an AI assistant to these docs, so it answers from the current pages instead of its training data.

| Method | Use |
| --- | --- |
| `https://docs.cap.app/~gitbook/mcp` | MCP server for assistants and coding tools |
| `https://docs.cap.app/llms.txt` | Index of every page |
| Add `.md` to a page URL | One page as Markdown |

## Connect Claude Code

```bash
claude mcp add --transport http cap-docs https://docs.cap.app/~gitbook/mcp
```

The server searches and reads the docs. It cannot read balances or prepare transactions.

## Facts to put in your prompt

Assistants often get these wrong when they generate code for Cap:

- `redeem` on cUSD, tranches and vaults claims a queued request. Use `instantRedeem` for a wallet balance.
- USDC has 6 decimals and cUSD has 18.
- Contract names differ from product names. A vault is `Underwriter` and a facility is a market.
- Loans are paid out and repaid in cUSD.
- Tranche and vault depositors must call `optIn()` to earn premium.

Check every address against the [Addresses](../reference/addresses.md) page before you send a transaction.
