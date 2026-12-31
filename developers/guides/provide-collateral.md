---
description: Deposit collateral into a tranche or a vault.
---

# How to provide collateral

**In code:** Vault = `Underwriter` · Collateral provider = depositor role

Deposit collateral into a tranche to back one facility, or into a vault to back several. The calls are the same.

{% hint style="warning" %}
Your deposit takes losses before lenders do, and you can lose all of it. Read [Risks](../../overview/risks.md) first.
{% endhint %}

## Before you begin

- Hold the collateral token.
- Check that you are admitted, or that deposits are public. The facility owner controls tranches and the curator controls vaults.
- Finish the setup in [Conventions](../conventions.md). The examples use a tranche. For a vault, replace `$TRANCHE` with its address.

## Steps

1. Check that the address is genuine. Use `isTranche` for a tranche and `isUnderwriter` for a vault.
2. Approve it to take your collateral.
3. Call `deposit`.
4. [Opt in to premium](opt-in.md). Without this step you earn nothing.

{% tabs %}
{% tab title="cast" %}
```bash
AMOUNT=1000000000000000000000 # 1,000 WETH

cast call $REGISTRY "isTranche(address)(bool)" $TRANCHE --rpc-url $RPC
cast send $ASSET "approve(address,uint256)" $TRANCHE $AMOUNT --rpc-url $RPC --account $ACCOUNT
cast send $TRANCHE "deposit(uint256,address)" $AMOUNT $ME --rpc-url $RPC --account $ACCOUNT
cast send $TRANCHE "optIn()" --rpc-url $RPC --account $ACCOUNT
```
{% endtab %}

{% tab title="TypeScript (viem)" %}
```typescript
import { erc20Abi, erc4626Abi, parseAbi, parseUnits } from 'viem'
import { account, address, confirm, publicClient, walletClient } from './client'

const tranche = address('TRANCHE')
const amount = parseUnits('1000', 18)

const genuine = await publicClient.readContract({
  address: address('REGISTRY'), abi: parseAbi(['function isTranche(address) view returns (bool)']),
  functionName: 'isTranche', args: [tranche],
})
if (!genuine) throw new Error('Not a Cap tranche')

await confirm(await walletClient.writeContract({
  address: address('ASSET'), abi: erc20Abi, functionName: 'approve', args: [tranche, amount],
}))
await confirm(await walletClient.writeContract({
  address: tranche, abi: erc4626Abi, functionName: 'deposit', args: [amount, account.address],
}))
await confirm(await walletClient.writeContract({
  address: tranche, abi: parseAbi(['function optIn()']), functionName: 'optIn',
}))
```
{% endtab %}

{% tab title="Solidity" %}
```solidity
pragma solidity ^0.8.20;

interface IERC20 {
    function approve(address spender, uint256 amount) external returns (bool);
}

interface IRegistry {
    function isTranche(address tranche) external view returns (bool);
    function isUnderwriter(address vault) external view returns (bool);
}

interface ICollateralPool {
    function asset() external view returns (address);
    function deposit(uint256 assets, address receiver) external returns (uint256 shares);
    function optIn() external;
}

contract ProvideCollateral {
    IRegistry public immutable registry;

    constructor(IRegistry registry_) {
        registry = registry_;
    }

    /// Deposits collateral this contract holds. This contract must be admitted as a depositor
    function provide(ICollateralPool pool, uint256 assets) external returns (uint256 shares) {
        require(registry.isTranche(address(pool)) || registry.isUnderwriter(address(pool)), "unknown pool");
        require(IERC20(pool.asset()).approve(address(pool), assets), "approve failed");
        shares = pool.deposit(assets, address(this));
        pool.optIn();
    }
}
```
{% endtab %}
{% endtabs %}

A contract that holds these shares must call `optIn()` itself. Nobody else can do it for the contract.

## Verify

Read your shares and whether you are earning.

```bash
cast call $TRANCHE "balanceOf(address)(uint256)" $ME --rpc-url $RPC
cast call $TRANCHE "optedIn(address)(bool)" $ME --rpc-url $RPC
```

## Troubleshooting

| Error | Fix |
| --- | --- |
| `AccessManagedUnauthorized` | You are not on the depositor list. Ask the facility owner or curator |
| `ERC4626ExceededMaxDeposit` | Deposits are closed. The tranche or vault is retired, or the vault's default tranche no longer admits it |
| `FirstDepositTooSmall` | A vault's first deposit must be at least 100,000 of the token's smallest units, which is 0.001 WBTC |

`maxDeposit` shows whether deposits are open. It does not check the depositor list.

The first deposit into an empty tranche or vault gives up 1,000 of the smallest share units, which stay in the contract for good.

## Related

- [How to claim premium](claim-premium.md)
- [How to redeem instantly](redeem-instantly.md)
- [Tranche contract](../contracts/tranche.md) and [vault contract](../contracts/vault.md)
