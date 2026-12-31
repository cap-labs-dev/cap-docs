---
description: Turn USDC into the same amount of cUSD.
---

# How to deposit USDC for cUSD

**In code:** cUSD = `Stablecoin`

Deposit USDC to mint cUSD at one for one. Do this to lend on Cap, or to get the cUSD you need to repay a loan.

## Before you begin

- Finish the setup in [Conventions](../conventions.md).
- Hold USDC and some ETH for gas. No role is needed.
- Remember the units: USDC has 6 decimals and cUSD has 18. Depositing `1000000` mints `1000000000000000000`.

## Steps

1. Approve cUSD to take your USDC.
2. Call `deposit` with the USDC amount and the address that receives cUSD.

{% tabs %}
{% tab title="cast" %}
```bash
USDC_AMOUNT=1000000000 # 1,000 USDC

cast send $USDC "approve(address,uint256)" $CUSD $USDC_AMOUNT --rpc-url $RPC --account $ACCOUNT
cast send $CUSD "deposit(uint256,address)" $USDC_AMOUNT $ME --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { erc20Abi, erc4626Abi, parseUnits } from 'viem'
import { account, address, confirm, walletClient } from './client'

const amount = parseUnits('1000', 6)

await confirm(await walletClient.writeContract({
  address: address('USDC'), abi: erc20Abi, functionName: 'approve', args: [address('CUSD'), amount],
}))
await confirm(await walletClient.writeContract({
  address: address('CUSD'), abi: erc4626Abi, functionName: 'deposit', args: [amount, account.address],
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

interface ICUSD {
    function deposit(uint256 assets, address receiver) external returns (uint256 shares);
}

contract DepositUsdc {
    IERC20 public immutable usdc;
    ICUSD public immutable cusd;

    constructor(IERC20 usdc_, ICUSD cusd_) {
        usdc = usdc_;
        cusd = cusd_;
    }

    /// Takes USDC from the caller and sends them cUSD
    function deposit(uint256 usdcAmount) external returns (uint256 cusdAmount) {
        require(usdc.transferFrom(msg.sender, address(this), usdcAmount), "transfer failed");
        require(usdc.approve(address(cusd), usdcAmount), "approve failed");
        cusdAmount = cusd.deposit(usdcAmount, msg.sender);
    }
}
```
{% endtab %}
{% endtabs %}

## Verify

Read your cUSD balance. After a 1,000 USDC deposit it rises by `1000000000000000000000`.

```bash
cast call $CUSD "balanceOf(address)(uint256)" $ME --rpc-url $RPC
```

## Troubleshooting

| Error | Fix |
| --- | --- |
| `ERC4626ExceededMaxDeposit` | cUSD is paused. Wait until `paused()` returns `false` |
| `ERC20InsufficientAllowance`, or USDC's own allowance error | Approve cUSD for at least the deposit amount |

## Related

- [How to stake cUSD for stcUSD](stake-cusd.md), so your cUSD earns
- [cUSD contract](../contracts/cusd.md)
