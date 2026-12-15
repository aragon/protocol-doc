---
type: concept
title: Distributor payout actions
tags: [permissions, security]
source: osx-capital-distributor/src/CapitalDistributorPlugin.sol, osx-capital-distributor/src/payoutActionEncoders/VaultDepositPayoutActionEncoder.sol, osx-capital-distributor/src/payoutActionEncoders/VotingEscrowLockPayoutActionEncoder.sol
---

# Distributor payout actions

The [Distributor](../capital-distributor.md) builds a token transfer for a direct payment. For a vault deposit or VE lock, an encoder builds the calls that approve and deposit the tokens. The [DAO](../../core/execution.md) executes all calls together. If one reverts, the claim rolls back.

## Included paths

| Path | Configuration | Actions executed by the DAO |
|---|---|---|
| Direct transfer | Encoder ID `bytes32(0)` | Token `transfer(recipient, netAmount)` |
| Vault deposit | Registered vault encoder; initialization data `abi.encode(vault)` | Token `approve(vault, netAmount)`, then vault `deposit(netAmount, recipient)` |
| [VE lock](../../guides/distribute-ve-locks.md) | Registered VE lock encoder with `abi.encode(escrow)` | Token `approve(escrow, netAmount)`, then escrow `createLockFor(netAmount, recipient)` |

When a strategy charges a fee, the plugin deducts it from the claim and adds a separate transfer to the fee recipient.

Before choosing a vault, check that it accepts the campaign token and credits shares to the recipient. The encoder leaves asset validation to the integrator and sets no minimum share output. Its owner or DAO can change the vault for future claims with `setupCampaign`.

## Execution authorization

After [installation](./setup.md), the DAO uses `allowSelectors` to authorize each call on a specific contract. Use `disallowSelectors` to revoke it.

| Payout path | Targets and selectors to allow |
|---|---|
| Direct transfer | `transfer(address,uint256)` on the payout token |
| Vault deposit | `approve(address,uint256)` on the token and `deposit(uint256,address)` on the vault |
| VE lock | `approve(address,uint256)` on the token and `createLockFor(uint256,address)` on the escrow |
| Vault deposit or VE lock with fees | Also allow `transfer(address,uint256)` on the token |

The [permission condition](../../common/permission-conditions.md) checks which functions the DAO may call on each contract. The allocation strategy determines how much a recipient can claim. Campaigns share the treasury balance.

## Token behavior

Use a token that reverts on a failed transfer. The DAO ignores the boolean returned by `IERC20.transfer`, so a token returning `false` can leave a claim recorded even though the recipient received nothing. Campaign creation checks for a successful static `transferFrom` from the zero address and rejects such tokens. Test failure behavior separately.
