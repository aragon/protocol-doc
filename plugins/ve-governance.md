---
type: concept
title: VE Governance
tags: [governance, voting]
source: ve-governance/src/setup/GaugeVoterSetup_v1_4_0.sol, ve-governance/src/factory/GaugesDaoFactory_v1_4_0.sol, ve-governance/src/voting/AddressGaugeVoter.sol
---

# VE Governance

With vote escrow (VE), you lock tokens to earn voting power. You can vote directly or delegate your votes to another address.

Each option on the ballot is a [gauge](./ve-governance/gauge-voting.md). For example, a DAO funding three projects can give each project a gauge and use the votes to divide its budget.

## What a participant does

1. Deposit tokens in escrow. You receive a [position NFT](./ve-governance/positions.md) that gives you the right to withdraw them.
2. [Delegate](./ve-governance/delegation.md) to yourself to vote directly, or choose someone to vote for you.
3. During the voting window, you or your delegate can split votes among [active gauges](./ve-governance/gauge-voting.md).
4. When you're ready to exit, [request a withdrawal](./ve-governance/withdrawals.md) and collect your tokens after the waiting period.

In v1.4, your [voting power](./ve-governance/voting-power.md) grows with the amount you lock and the age of your position. The [walkthrough](../guides/use-ve-governance.md) shows each step.

## From votes to payments

Your protocol chooses which gauges qualify, when to read the results and who receives each gauge's share of the budget.

Publish the amounts in a [Capital Distributor](./capital-distributor.md) campaign so recipients can claim them. You can also [lock each payout in VE](../guides/distribute-ve-locks.md).

## Set up governance

The [setup guide](./ve-governance/setup.md) explains which contracts the factory installs and which [permissions](../core/permissions.md) the DAO receives.

See how [other protocols](./ve-governance/clients.md) use gauges, including how [Katana](./ve-governance/katana.md) automates voting for vault depositors.
