---
type: concept
title: Distributor setup and administration
tags: [permissions, upgradeability]
source: osx-capital-distributor/src/CapitalDistributorPluginSetup.sol, osx-capital-distributor/src/factories/AllocatorStrategyFactory.sol, osx-capital-distributor/src/factories/ActionEncoderFactory.sol, osx-capital-distributor/src/factories/FactoryBase.sol, osx-capital-distributor/src/allocatorStrategies/AllocatorStrategyBase.sol, osx-capital-distributor/src/payoutActionEncoders/PayoutActionEncoderBase.sol
---

# Distributor setup and administration

Installing Distributor gives the DAO an upgradeable plugin and a helper that limits which calls the plugin can ask the DAO to execute. Supply two factories, one for allocation strategies and one for payout encoders.

## Installation

Installation data is `abi.encode(strategyFactory, actionEncoderFactory)`. Both addresses must be nonzero. `prepareInstallation` returns the plugin, the helper at index `0`, and five [permission changes](../../core/permissions.md):

| Target | Grantee | Permission |
|---|---|---|
| Distributor plugin | DAO | `CAMPAIGN_MANAGER_PERMISSION_ID` |
| Distributor plugin | DAO | `SET_METADATA_PERMISSION_ID` |
| Distributor plugin | DAO | `UPGRADE_PLUGIN_PERMISSION_ID` |
| DAO | Distributor, with the execution condition | `EXECUTE_PERMISSION_ID` |
| Execution condition | DAO | `MANAGE_SELECTORS_PERMISSION_ID` |

The [PluginSetupProcessor](../../framework/plugin-setup-processor.md) applies the permissions. The DAO then authorizes the [payout calls](./payouts.md#execution-authorization) each campaign needs.

The DAO controls proxy upgrades. This setup's `prepareUpdate` reverts with `NotImplemented`.

## Strategy and encoder registries

Anyone can register an implementation that supports the required interface under an unused `bytes32` ID. Each ID permanently identifies one implementation. Strategy registration also sets the fee recipient and rate, capped at 10%.

Check the implementation and fee terms in the factory before choosing an ID.

The factory reuses an instance when the type ID, DAO, calling plugin and initialization parameters match. An instance stores each campaign's root, vault or escrow by campaign ID. The plugin initially owns the instance. Both the owner and the DAO can manage it.

Follow the [deployment guide](https://github.com/aragon/osx-capital-distributor/blob/development/README.md#guides-and-source) for a new DAO. An existing DAO can install Distributor through its current governance process.
