---
type: reference
title: Capital Tree vs Capital Distributor
tags: [automation, treasury]
source: capital-tree/src/CapitalTreePlugin.sol, capital-tree/src/budgets/, capital-tree/src/actions/, capital-tree/src/splitters/WeightSplitter.sol, osx-capital-distributor/src/CapitalDistributorPlugin.sol, osx-capital-distributor/src/allocatorStrategies/MerkleDistributorStrategy.sol, osx-capital-distributor/src/payoutActionEncoders/
---

# Capital Tree vs Capital Distributor

[Capital Tree](../capital-tree.md) succeeds [Capital Distributor](../capital-distributor.md). We recommend it for new automated capital flows. A DAO can combine a budget, actions and splitters in one flow. For example, a [recurring buyback](./examples/buyback.md) can spend tokens as they accrue, then split the purchased tokens between a burn and a treasury transfer.

For a new airdrop, start with a [Merkle Claim budget](./budgets/merkle-claim.md) and [Transfer to Beneficiary](./actions/transfer-to-beneficiary.md). Choose the legacy Distributor only if you need an audited implementation that Capital Tree does not yet provide, such as [paying claims into voting escrow](../../guides/distribute-ve-locks.md). Check the reports in the [Distributor repository](https://github.com/aragon/osx-capital-distributor) against the version you plan to deploy.

## Supported flows

A ✓ means the plugin ships with the components for that flow. A ✗ means you need additional code or a separate integration. The comparison uses the [documented versions](../../repositories.md).

| Capability | Capital Tree | Capital Distributor |
|---|:---:|:---:|
| Pay ERC-20 tokens from the DAO treasury | ✓ | ✓ |
| Publish cumulative Merkle allocations and update the root | ✓ | ✓ |
| Let claimants choose a payout address | ✓ | ✓ |
| Run [automated buybacks](./actions/open-fill.md) | ✓ | ✗ |
| Spend a [streaming budget](./budgets/stream.md) | ✓ | ✗ |
| [Split funds by weight](./splitters/weight.md) across multiple actions | ✓ | ✗ |
| [Donate to a vault](./actions/vault-donate.md) for existing shareholders | ✓ | ✗ |
| [Deposit into a vault](../capital-distributor/payouts.md) and issue shares to the recipient | ✗ | ✓ |
| Create a VE position for each claim | ✗ | ✓ |
| Set [start and end times](../capital-distributor/campaigns.md#state-and-time) per campaign | ✗ | ✓ |
| Relay a direct token claim for another account | ✗ | ✓ |
| [Batch claims](../capital-distributor/campaigns.md#claim-callers-and-destinations) across campaigns in one call | ✗ | ✓ |

For example, a DAO paying rewards to existing vault shareholders can use Tree to donate assets to the vault. If each claimant should receive new vault shares, use Distributor's vault deposit encoder.
