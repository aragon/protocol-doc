---
type: concept
title: VE gauge voting and result accounting
tags: [governance, voting]
source: ve-governance/src/voting/AddressGaugeVoter.sol, ve-governance/src/voting/IAddressGaugeVoter.sol, ve-governance/src/clock/Clock_v1_2_0.sol
---

# VE gauge voting and result accounting

A gauge represents an option that can receive votes. Each gauge has an address and metadata. A delegate calls `vote(GaugeVote[])` with a weight for each chosen gauge. Weights of 3 and 1 split voting power roughly 75% and 25%, allowing for rounding.

Choose each active gauge once. Each weight must remain positive after normalization. Vote again to replace your allocation or call `reset()` to clear it. Both require an open voting window and an unpaused voter.

## The voting window

`ClockV1_2_0` divides time into two-week epochs. Voting opens one hour into each epoch and closes one hour before the end of the first week. For an epoch starting at Unix timestamp `E`, the exact window is

```text
E + 1 hour <= timestamp < E + 1 week - 1 hour
```

Check both `votingActive()` and `paused()` before submitting a vote. The epoch schedule stays fixed during pauses.

## Two accounting modes

By default, v1.4 enables `enableUpdateVotingPowerHook`. This lets the escrow notify the voter when delegated power falls. The setting also determines when the voter measures power and how long votes last.

| Behavior | Hook enabled | Hook disabled |
|---|---|---|
| Power used when casting | Current `getVotes(account)` | `getPastVotes(account, currentEpochStart())` |
| `getWriteEpochId()` | `0` | Current epoch ID |
| Allocation lifetime | Persists across epochs | Stored separately by epoch |
| Position/delegation changes | Hook can reduce allocations | Uses the epoch-start power snapshot |

With the hook enabled, a reduction can lower a gauge's total even after voting closes. To count extra power from growth or new deposits, the delegate must vote again while the window is open.

When the DAO changes modes, existing votes stay under their original IDs. Indexers must use the mode in effect at the block they query.

## Read results for a payout

Call `getWriteEpochId()` to find the ID under which the voter stores totals. Pass it to `epochGaugeVotes(id, gauge)` and `epochTotalVotingPowerCast(id)`. For an individual vote, `votes(account, gauge)` selects the ID automatically. Events report the current epoch even when the voter stores totals under ID `0`.

Read all values at the same historical block so later changes cannot affect the payout. Decide whether to include inactive gauges. Deactivating a gauge stops new votes but leaves existing weights in the totals.

Apply your budget and rounding rules to the eligible weights. Publish the resulting recipient list through [Capital Distributor](../capital-distributor.md).

## Keep in mind

- Closing the voting window does not freeze hook-enabled totals.
- Your allocation policy determines who receives each gauge’s share.
