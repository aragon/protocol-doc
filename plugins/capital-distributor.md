---
type: concept
title: Capital Distributor
tags: [governance]
source: osx-capital-distributor/src/CapitalDistributorPlugin.sol, osx-capital-distributor/src/interfaces/ICapitalDistributorPlugin.sol
---

# Capital Distributor

> We recommend Capital Tree over the legacy Capital Distributor for new automated capital flows. [Compare the two plugins](./capital-tree/comparison.md).

Capital Distributor lets people claim ERC-20 tokens from a DAO treasury. Use it for airdrops, grants or rewards based on [VE gauge results](./ve-governance/gauge-voting.md).

Each distribution is a campaign. You choose who can claim, how much each person can receive and how the DAO pays them.

## The claim path

1. The DAO creates a [campaign](./capital-distributor/campaigns.md) and chooses a strategy to calculate each recipient's allocation.
2. The recipient submits a claim. For a [Merkle campaign](./capital-distributor/merkle-allocations.md), a proof verifies their address and total allocation against the published root.
3. The plugin subtracts previous claims, deducts any fee from the balance and records the claim.
4. The [DAO pays the recipient](./capital-distributor/payouts.md) in tokens, vault shares or a VE position NFT.

For vault deposits and VE locks, an encoder builds the calls the DAO executes. If a call reverts, the entire claim rolls back.

## Funding and control

Campaigns share the DAO treasury. Other spending can leave too few tokens for outstanding claims, so track the balance against the total still owed.

After [installation](./capital-distributor/setup.md), the DAO must authorize the [calls each payout requires](./capital-distributor/payouts.md#execution-authorization). Until then, even a valid claim will revert.

Start with [a Merkle campaign](../guides/distribute-tokens.md) or [issue a VE position for each claim](../guides/distribute-ve-locks.md).
