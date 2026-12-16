---
type: concept
title: VE Governance
tags: [governance, voting]
source: ve-governance/src/setup/GaugeVoterSetup_v1_4_0.sol, ve-governance/src/factory/GaugesDaoFactory_v1_4_0.sol, ve-governance/src/voting/AddressGaugeVoter.sol
---

# VE Governance

VE Governance lets a DAO allocate a budget by vote. Token holders lock tokens in escrow to earn [voting power](./ve-governance/voting-power.md). Each funding option is a [gauge](./ve-governance/gauge-voting.md). A DAO can give each project a gauge and divide its budget in proportion to the votes each receives.

## Set up governance

Choose which token to lock, how voting power changes over time and the terms for withdrawing tokens. [Setup and Permissions](./ve-governance/setup.md) covers the contracts the factory installs and the settings the DAO can change.

## How votes work

Each deposit creates a [position NFT](./ve-governance/positions.md). Its owner can [delegate](./ve-governance/delegation.md) voting power to themselves or another address. Delegates split their votes across active gauges during the voting window.

With the default curve, voting power grows with the age of the position. Requesting a [withdrawal](./ve-governance/withdrawals.md) removes that power while the tokens wait in the exit queue.

Follow [Configure and Run a Gauge Vote](../guides/use-ve-governance.md) to register two projects, test the vote and calculate their allocations.

## Advanced

### From votes to payouts

Choose the eligible gauges and a block at which to [read the results](./ve-governance/gauge-voting.md#read-gauge-results). If two eligible projects receive 300 and 100 votes, a proportional split of 10,000 tokens gives them 7,500 and 2,500 tokens.

For a new distribution, publish the recipients and amounts through a [Capital Tree Merkle Claim budget](./capital-tree/examples/merkle-claims.md). If each payout should create a VE position, use the [Capital Distributor lock encoder](../guides/distribute-ve-locks.md).
