---
type: concept
title: Gauge Voting
tags: [governance, voting]
source: ve-governance/src/voting/AddressGaugeVoter.sol, ve-governance/src/voting/IAddressGaugeVoter.sol, ve-governance/src/clock/Clock_v1_2_0.sol
---

# Gauge Voting

A gauge identifies a project or other option on the ballot. The DAO decides which gauges can receive votes and how the results determine allocations.

## Manage gauges

The [setup](./setup.md) grants the DAO `GAUGE_ADMIN_ROLE` on the voter. Use `getAllGauges()` to list registered addresses and `getGauge(address)` to check each gauge's status and metadata.

| DAO action | Effect |
|---|---|
| `createGauge(address, metadataURI)` | Registers a new active gauge |
| `updateGaugeMetadata(address, metadataURI)` | Updates the description while retaining the gauge address and votes |
| `deactivateGauge(address)` | Stops new votes while keeping existing weights in the totals |
| `activateGauge(address)` | Reopens an existing gauge for voting |
| `pause()` and `unpause()` | Suspend and resume voting across all gauges |

## The voting window

`ClockV1_2_0` divides time into two-week epochs. Voting opens one hour into each epoch and closes one hour before the end of the first week. For an epoch starting at Unix timestamp `E`, the exact window is

```text
E + 1 hour <= timestamp < E + 1 week - 1 hour
```

Check `votingActive()` and `paused()` together. Pausing the voter leaves the clock running, so a pause can consume the rest of a voting window.

During the window, a delegate can replace their entire allocation with `vote(GaugeVote[])` or clear it with `reset()`. Each active gauge can appear once per ballot. A normalized weight that rounds down to zero causes the vote to revert. See the [two-project Foundry test](../../guides/use-ve-governance.md#3-test-the-vote-in-foundry).

## Read gauge results

By default, votes carry over between epochs. A withdrawal or a change in delegation can reduce a gauge's total even after voting closes. Delegates must vote again to include newly earned power.

Choose a block for the allocation and read every value at that block.

1. Call `getWriteEpochId()` to find the ID under which the voter stores totals.
2. Read `epochGaugeVotes(id, gauge)` for each gauge and `epochTotalVotingPowerCast(id)` for the total across all gauges.
3. Apply the eligibility rules for the round. If any gauge is excluded, divide each eligible weight by the sum of the eligible weights.

See [From votes to payouts](../ve-governance.md#from-votes-to-payouts) for an example.

## Advanced

### Vote accounting

The DAO can change how the voter measures and stores power by changing the `enableUpdateVotingPowerHook` setting. The default setup enables the hook so the escrow can report reductions in delegated power.

| Behavior | Hook enabled | Hook disabled |
|---|---|---|
| Power used when casting | Current `getVotes(account)` | `getPastVotes(account, currentEpochStart())` |
| `getWriteEpochId()` | `0` | Current epoch ID |
| Allocation lifetime | Persists across epochs | Stored separately by epoch |
| Position/delegation changes | Hook can reduce allocations | Uses the epoch-start power snapshot |

When the DAO switches modes, existing votes stay under their original IDs. Use the mode in effect at the block you query. Events report the current epoch even when the storage ID is `0`. For an individual vote, `votes(account, gauge)` selects the ID automatically.
