---
type: concept
title: VE delegation
tags: [governance, voting]
source: ve-governance/src/delegation/EscrowIVotesAdapter.sol, ve-governance/src/delegation/DelegationHelper.sol, ve-governance/src/setup/GaugeVoterSetup_v1_4_0.sol
---

# VE delegation

A delegate votes with the [power of the positions](./voting-power.md) assigned to them. The holder keeps the NFTs and the right to withdraw the tokens.

Call `delegate(address)` with your own address to vote directly, another address to let someone else vote, or the zero address to remove delegation. Once you choose a delegate, new positions follow that choice by default.

`EscrowIVotesAdapter` updates delegated power when positions are minted, transferred, merged, split or withdrawn. To apply an increase to an existing [gauge vote](./gauge-voting.md), vote again during an open window.

## Queries and clock

| Adapter method | Meaning |
|---|---|
| `getVotes(account)` | Current power delegated to the address |
| `getPastVotes(account, timestamp)` | Delegated power at a past timestamp |
| `getPastTotalSupply(timestamp)` | Historical total escrow power, including undelegated power |
| `balanceOf(account)` | Number of owned position NFTs |
| `clock()`, `CLOCK_MODE()` | Timestamp clock and its declaration |

For [proposal voting](../token-voting-plugin/voting-power.md#block-based-vs-timestamp-based-tokens), use a plugin that reads voting power at a timestamp. Use `getPastVotes` for a voter's weight at the proposal snapshot. The adapter rejects `delegateBySig`, so holders must delegate directly.

## Selective position delegation

To delegate individual positions, use `setDelegateAddress`, `delegate(uint256[])` and `undelegate(uint256[])`. All three require `DELEGATION_TOKEN_ROLE`, which v1.4 grants to the DAO. The caller must own the positions passed to the token-list methods.

## Keep in mind

- A holder must choose a delegate before their positions contribute delegated votes.
- When calculating quorum, `getPastTotalSupply` includes power from holders who have yet to delegate.
