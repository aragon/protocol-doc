---
type: reference
title: VE Governance audit coverage
tags: [security, governance]
source: ve-governance/audits/audit_halborn.pdf, ve-governance/audits/VE Governance Updates _ SSC.pdf, ve-governance/audits/halborn-3.pdf, ve-governance/audits/VE Governance plugin - Audit 4 _ SSC.pdf, ve-governance/src
---

# VE Governance audit coverage

The [VE snapshot](https://github.com/aragon/ve-governance/tree/de5ecc39adbba3eadf31042d8afa99d11044b0c6/src) contains 55 Solidity files. Halborn's [fourth report](https://github.com/aragon/ve-governance/blob/de5ecc39adbba3eadf31042d8afa99d11044b0c6/audits/VE%20Governance%20plugin%20-%20Audit%204%20_%20SSC.pdf) names 20 of them. For a [v1.4 integration](./versions-and-upgrades.md#configuration-map), check the delegation adapter first. Its implementation and interface changed after the report's last listed remediation.

## From Audit 4 to the snapshot

Compare the [assessed revision](https://github.com/aragon/ve-governance/tree/f743c125405760f7531c990a7891cbf86556d1dd/src) with [the merge of the last listed fix](https://github.com/aragon/ve-governance/commit/bd1ddfa265635395fd9d663e4bb5d3540c0219cf), then with the snapshot. The report cites PRs #177, #178, #180 and #179. These counts compare file contents, including comments.

| Files named in Audit 4 | Count | Status at the snapshot |
|---|---:|---|
| Clock and interface, both linear curves and their shared interface, escrow interface, lock, gauge DAO factories and voter setups for v1.2 through v1.4, address voter and interface, delegation helper | 16 | Byte-for-byte matches to the assessed files at `f743c12`. |
| `escrow/VotingEscrowIncreasing_v1_2_0.sol`, `queue/DynamicExitQueue.sol` | 2 | Changed during the [remediation period](https://github.com/aragon/ve-governance/compare/f743c12...bd1ddfa). Both match `bd1ddfa`. |
| `delegation/EscrowIVotesAdapter.sol`, `delegation/IEscrowIVotesAdapter.sol` | 2 | [PR #188](https://github.com/aragon/ve-governance/pull/188) changed checkpoint handling, delegation authorization and the corresponding error. The four reports do not establish coverage of those edits. |

One additional file changed during remediation. `queue/IDynamicExitQueue.sol` accompanies the queue implementation but is absent from the report's file list. The [later comparison](https://github.com/aragon/ve-governance/compare/bd1ddfa...de5ecc3) includes tests and other files. Its only Solidity changes under `src/` are the two delegation files.

## The other 35 Solidity files

The earlier reports cover [the original contracts](https://github.com/aragon/ve-governance/blob/de5ecc39adbba3eadf31042d8afa99d11044b0c6/audits/audit_halborn.pdf) at `98912bf`, [VE updates](https://github.com/aragon/ve-governance/blob/de5ecc39adbba3eadf31042d8afa99d11044b0c6/audits/VE%20Governance%20Updates%20_%20SSC.pdf) at `0d22c32` and [Audit 3](https://github.com/aragon/ve-governance/blob/de5ecc39adbba3eadf31042d8afa99d11044b0c6/audits/halborn-3.pdf) at `15e61fd`. A historical name or rename establishes lineage only. Compare the actual code before relying on that review.

| Evidence | Current filenames under `src/` |
|---|---|
| Identical to Audit 1 (2) | `ProxyLib.sol`, `SignedFixedPointMathLib.sol` |
| Earlier scope names with different contents (15) | `Clock.sol`, `IClock.sol`, `IEscrowCurveIncreasing.sol`, `IVotingEscrowIncreasing.sol`, `VotingEscrowIncreasing.sol`, `GaugesDaoFactory.sol`, `GaugesDaoFactory_v1_1_0.sol`, `UpgradeFactory_v1_0_0__v1_3_0.sol`, `CurveConstantLib.sol`, `IERC721EMB.sol`, `ILock.sol`, `Lock.sol`, `ExitQueue.sol`, `IExitQueue.sol`, `GaugeVoterSetup_v1_1_0.sol` |
| Renamed from Audit 1 or [Audit 2's linked scope](https://github.com/aragon/ve-governance/pull/41) (5) | `QuadraticIncreasingCurve.sol`, `GaugeVoterSetup.sol`, `ITokenGaugeVoter.sol`, `TokenGaugeVoter.sol`, `TokenGaugeVoter_v1_1_0.sol` |

For the remaining **13 files**, the four reports and the renames above provide no clear scope match. This is a limit of the available evidence. Other reviews may exist.

| Area | Files |
|---|---|
| Season | `ClockSeason.sol`, `IClockSeason.sol`, `QuadraticIncreasingCurveSeason.sol`, `GaugesDaoFactorySeason.sol`, `UpgradeFactory_v1_0_0__Season.sol`, `GaugeVoterSetupSeason.sol`, `TokenGaugeVoterSeason.sol` |
| Factories and libraries | `MultisigDaoFactory.sol`, `UpgradeFactory_v1_0_0__v1_2_0.sol`, `CurveConstantLibFlat.sol` |
| Interfaces | `IDeprecated.sol`, `IDynamicExitQueue.sol`, `IGaugeVoter.sol` |

To reproduce the comparison in a VE checkout, use the report scope lists alongside these diffs. Check the [setup imports](./setup.md) for the configuration you intend to use.

```sh
git diff --name-status f743c12 bd1ddfa -- 'src/*.sol'
git diff --name-status bd1ddfa de5ecc3 -- 'src/*.sol'
git diff --name-status -M30% 98912bf de5ecc3 -- 'src/*.sol'
git diff --name-status -M30% b3e47b8 de5ecc3 -- 'src/*.sol'
```
