---
type: concept
title: VE setup and administration
tags: [governance, permissions, upgradeability]
source: ve-governance/src/setup/GaugeVoterSetup_v1_4_0.sol, ve-governance/src/factory/GaugesDaoFactory_v1_4_0.sol, ve-governance/src/escrow/VotingEscrowIncreasing_v1_2_0.sol, ve-governance/script/deploy/DeployGauges_v1_4_0.s.sol
---

# VE setup and administration

`GaugesDaoFactoryV1_4_0` creates a DAO, installs a multisig and sets up an independent voting system for each underlying token. For each token, `GaugeVoterSetupV1_4_0` deploys the voter proxy and six helpers. The [installation process](../../framework/plugin-setup-processor.md) applies their [OSx permissions](../../core/permissions.md).

## Component set

| Contract | Role |
|---|---|
| `AddressGaugeVoter` | Address-based gauge allocations |
| `VotingEscrowV1_2_0` | Underlying tokens and positions |
| `LinearIncreasingCurve` | Position and total power |
| `DynamicExitQueue` | Withdrawal tickets and fees |
| `ClockV1_2_0` | Epochs, checkpoints, voting windows |
| `LockV1_2_0` | Position NFT ownership |
| `EscrowIVotesAdapter` | Address delegation and historical queries |

The setup returns the curve, queue, escrow, clock, NFT and adapter in that order. The factory then connects the escrow to those contracts. If you install through the setup directly, you must make those calls yourself.

Use `getDeployment()` and `getDeploymentParameters()` for the original installation. Read current implementations, permissions and references onchain to account for later DAO actions.

The factory revokes its temporary installation permissions before returning. The deployment script sets `daoExecutor` to zero. Setting it to another address gives that address permission to execute DAO actions.

## Administrative authority

The setup gives the DAO the component administration and upgrade roles. It can manage gauges, pause the voter, change the voter's adapter or hook setting, configure escrow deposits and splitting, manage NFT transfer whitelists, and configure new exit tickets. Escrow and delegation have separate pause controls.

The multisig initially governs the DAO. The DAO can also delegate individual positions through the adapter and collect fees from the queue.

The escrow rejects attempts to replace a nonzero curve, queue, clock or adapter address. The NFT setter can run once. The escrow administrator can change the voter with `setVoter`.

## Other configurations

Use the [version map](./versions-and-upgrades.md) to compare configurations and upgrade paths. The [deployment guide](https://github.com/aragon/ve-governance/blob/develop/README.md#deployment-configuration) covers v1.4 installation and verification.

To use escrow power for proposals, install a voting plugin that supports the adapter's timestamp clock.
