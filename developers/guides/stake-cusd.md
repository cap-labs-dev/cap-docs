---
description: Turn cUSD into stcUSD so it earns premium without claiming.
---

# How to stake cUSD for stcUSD

**In code:** cUSD = `Stablecoin` · stcUSD = `Wrapper`

Stake cUSD to receive stcUSD, whose value in cUSD rises as premium vests.

## Before you begin

- Hold cUSD. See [How to deposit USDC for cUSD](deposit-usdc.md).
- Finish the setup in [Conventions](../conventions.md).

## Steps

1. Approve stcUSD to take your cUSD.
2. Call `deposit` on stcUSD.

{% tabs %}
{% tab title="cast" %}
```bash
CUSD_AMOUNT=500000000000000000000 # 500 cUSD

cast send $CUSD "approve(address,uint256)" $STCUSD $CUSD_AMOUNT --rpc-url $RPC --account $ACCOUNT
cast send $STCUSD "deposit(uint256,address)" $CUSD_AMOUNT $ME --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { erc20Abi, erc4626Abi, parseUnits } from 'viem'
import { account, address, confirm, walletClient } from './client'

const amount = parseUnits('500', 18)

await confirm(await walletClient.writeContract({
  address: address('CUSD'), abi: erc20Abi, functionName: 'approve', args: [address('STCUSD'), amount],
}))
await confirm(await walletClient.writeContract({
  address: address('STCUSD'), abi: erc4626Abi, functionName: 'deposit', args: [amount, account.address],
}))
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IERC20 {
    function approve(address spender, uint256 amount) external returns (bool);
    function transferFrom(address from, address to, uint256 amount) external returns (bool);
}

interface IStcUSD {
    function deposit(uint256 assets, address receiver) external returns (uint256 shares);
}

contract StakeCusd {
    IERC20 public immutable cusd;
    IStcUSD public immutable stcusd;

    constructor(IERC20 cusd_, IStcUSD stcusd_) {
        cusd = cusd_;
        stcusd = stcusd_;
    }

    /// Takes cUSD from the caller and sends them stcUSD
    function stake(uint256 cusdAmount) external returns (uint256 shares) {
        require(cusd.transferFrom(msg.sender, address(this), cusdAmount), "transfer failed");
        require(cusd.approve(address(stcusd), cusdAmount), "approve failed");
        shares = stcusd.deposit(cusdAmount, msg.sender);
    }
}
```
{% endtab %}
{% endtabs %}

## Verify

Read your balance, then its value in cUSD. The value includes premium that has vested but not yet been collected.

```bash
SHARES=$(cast call $STCUSD "balanceOf(address)(uint256)" $ME --rpc-url $RPC | cut -d' ' -f1)
cast call $STCUSD "convertToAssets(uint256)(uint256)" $SHARES --rpc-url $RPC
```

## Troubleshooting

| Error | Fix |
| --- | --- |
| `ZeroShares` | The amount is too small to buy one unit of stcUSD. Stake more |
| `ERC20InsufficientBalance` | You hold less cUSD than you tried to stake |

Staking still works while cUSD is paused, because it transfers cUSD and does not mint or burn it.

## Related

- [How to unstake stcUSD](unstake-stcusd.md)
- [stcUSD contract](../contracts/stcusd.md)
