---
type: reference
title: VE versions and upgrades
source: ve-governance/src/setup/GaugeVoterSetup.sol, ve-governance/src/setup/GaugeVoterSetup_v1_1_0.sol, ve-governance/src/setup/GaugeVoterSetup_v1_2_0.sol, ve-governance/src/setup/GaugeVoterSetup_v1_3_0.sol, ve-governance/src/setup/GaugeVoterSetup_v1_4_0.sol, ve-governance/src/setup/GaugeVoterSetupSeason.sol, ve-governance/src/factory/upgrades/UpgradeFactory_v1_0_0__v1_2_0.sol, ve-governance/src/factory/upgrades/UpgradeFactory_v1_0_0__v1_3_0.sol, ve-governance/src/factory/upgrades/UpgradeFactory_v1_0_0__Season.sol, ve-governance/src/escrow/VotingEscrowIncreasing.sol, ve-governance/src/escrow/VotingEscrowIncreasing_v1_2_0.sol, ve-governance/src/curve/QuadraticIncreasingCurve.sol, ve-governance/src/curve/LinearIncreasingCurveNoSupply.sol, ve-governance/audits/AUDIT_3.md, ve-governance/audits/AUDIT_4.md
---

# VE versions and upgrades

To identify a VE deployment, start with the setup that installed it. The setup selects the contracts and the factory connects them.

Several versions reuse earlier components. For example, v1.4 uses `VotingEscrowV1_2_0`, `LockV1_2_0` and `ClockV1_2_0`.

## Configuration map

Start with v1.4 for a new integration. For an existing DAO, match its contracts to the table below.

The table reflects the [recorded source snapshot](../../repositories.md). Setup links open the current `develop` branch.

| Setup | Voter | Curve | Exit queue | Other relevant components |
| --- | --- | --- | --- | --- |
| [v1.0](https://github.com/aragon/ve-governance/blob/develop/src/setup/GaugeVoterSetup.sol) | `TokenGaugeVoter` | `QuadraticIncreasingEscrow` | `ExitQueue` | Original escrow, NFT, and clock; configurable warmup |
| [v1.1](https://github.com/aragon/ve-governance/blob/develop/src/setup/GaugeVoterSetup_v1_1_0.sol) | `TokenGaugeVoterV1_1_0` | `QuadraticIncreasingEscrow` | `ExitQueue` | Original escrow, NFT, and clock; configurable warmup |
| [v1.2](https://github.com/aragon/ve-governance/blob/develop/src/setup/GaugeVoterSetup_v1_2_0.sol) | `AddressGaugeVoter` | `LinearIncreasingCurveNoSupply` | `ExitQueue` | v1.2 escrow, NFT, and clock; `EscrowIVotesAdapter` |
| [v1.3](https://github.com/aragon/ve-governance/blob/develop/src/setup/GaugeVoterSetup_v1_3_0.sol) | `AddressGaugeVoter` | `LinearIncreasingCurve` | `ExitQueue` | v1.2 escrow, NFT, and clock; adapter; total-power accounting |
| [v1.4](https://github.com/aragon/ve-governance/blob/develop/src/setup/GaugeVoterSetup_v1_4_0.sol) | `AddressGaugeVoter` | `LinearIncreasingCurve` | `DynamicExitQueue` | v1.2 escrow, NFT, and clock; adapter; updated factory integration |
| [Season](https://github.com/aragon/ve-governance/blob/develop/src/setup/GaugeVoterSetupSeason.sol) | `TokenGaugeVoterSeason` | `QuadraticIncreasingCurveSeason` | `ExitQueue` | Original escrow and NFT with `ClockSeason` |

The v1.2 no-supply curve's `supplyAt` reverts, so a governance consumer cannot use it to calculate quorum from total historical escrow voting power.

Season has its own clock, curve and voter. Use its timing rules when reading votes.

## Identifying an existing deployment

Record the following for each deployment.

- The chain, factory, DAO, and selected component set.
- The proxy addresses and their current implementations.
- The setup and repository revision used for deployment or the latest upgrade.
- Curve and adapter construction parameters, clock behavior, and withdrawal terms.
- DAO execution, component administration, pause, and upgrade permissions.

Factory getters describe the original installation. Read the proxies and settings onchain to see subsequent upgrades and configuration changes.

When reviewing an older setup, compare its source and dependency revisions with the deployed versions.

## Upgrade tooling

Choose the factory for the transition you plan to make.

| Factory | Intended transition |
| --- | --- |
| [UpgradeFactory_v1_0_0__v1_2_0.sol](https://github.com/aragon/ve-governance/blob/develop/src/factory/upgrades/UpgradeFactory_v1_0_0__v1_2_0.sol) | Original configuration to v1.2 |
| [UpgradeFactory_v1_0_0__v1_3_0.sol](https://github.com/aragon/ve-governance/blob/develop/src/factory/upgrades/UpgradeFactory_v1_0_0__v1_3_0.sol) | Original configuration to v1.3 |
| [UpgradeFactory_v1_0_0__Season.sol](https://github.com/aragon/ve-governance/blob/develop/src/factory/upgrades/UpgradeFactory_v1_0_0__Season.sol) | Original configuration to Season |

For a v1.0 to v1.4 migration, plan a separate upgrade path. The regression test under `test/v1_4_0/upgrade/` exercises the v1.3 upgrade factory.

For a proposed migration, inspect the factory's imported components, permission changes, helper wiring, and storage compatibility. Verify how existing positions, queued exits, curve history, and delegation will be represented afterward. Rehearse the exact transaction sequence against a recorded fork of the actual deployment.

## Migration timing

The original escrow rounds a deposit's start up to the next weekly checkpoint. From v1.2, the escrow rounds down. A position created just before an upgrade can therefore have a start time in the future.

Rehearse the migration with deposits on both sides of a checkpoint and positions still in the original quadratic curve's warmup period. Test pending withdrawals and delegation under the DAO's pause permissions.

Sources: [original escrow](https://github.com/aragon/ve-governance/blob/develop/src/escrow/VotingEscrowIncreasing.sol), [newer escrow](https://github.com/aragon/ve-governance/blob/develop/src/escrow/VotingEscrowIncreasing_v1_2_0.sol), [original curve](https://github.com/aragon/ve-governance/blob/develop/src/curve/QuadraticIncreasingCurve.sol), [Audit 4 scope notes](https://github.com/aragon/ve-governance/blob/de5ecc39adbba3eadf31042d8afa99d11044b0c6/audits/AUDIT_4.md).

## Review evidence

The [audit directory](https://github.com/aragon/ve-governance/tree/de5ecc39adbba3eadf31042d8afa99d11044b0c6/audits) includes the reports and their scope notes. Check the files and revisions listed for [Audit 3](https://github.com/aragon/ve-governance/blob/de5ecc39adbba3eadf31042d8afa99d11044b0c6/audits/AUDIT_3.md) and [Audit 4](https://github.com/aragon/ve-governance/blob/de5ecc39adbba3eadf31042d8afa99d11044b0c6/audits/AUDIT_4.md) against your deployment.

Review any differences in curve coefficients, implementations or migration paths separately.

See the [repository README](https://github.com/aragon/ve-governance/blob/develop/README.md) for build and test commands and the [deployment guide](../../deployment/ve-governance.md) for configuration and verification.
