---
type: concept
title: Delegation
tags: [governance, voting]
source: ve-governance/src/delegation/EscrowIVotesAdapter.sol, ve-governance/src/delegation/DelegationHelper.sol, ve-governance/src/setup/GaugeVoterSetup_v1_4_0.sol, token-voting-plugin/src/TokenVotingSetup.sol, token-voting-plugin/src/TokenVoting.sol
---

# Delegation

A delegate votes with the [power of the positions](./voting-power.md) assigned to them. The holder keeps the NFTs and the right to withdraw the tokens.

A position contributes votes once its holder calls `delegate(address)`. The holder can select their own address or another delegate. New positions follow that choice by default. Delegating to the zero address removes the delegation.

`EscrowIVotesAdapter` updates delegated power when positions are minted, transferred, merged, split or withdrawn. A delegate must vote again during an open window to apply an increase to an existing [gauge vote](./gauge-voting.md).

## Token Voting

`EscrowIVotesAdapter` implements the OpenZeppelin `IVotes` interface. Use its address as the voting token for the standard OSx [Token Voting plugin](../token-voting-plugin.md) with timestamp support. The same delegated power can then count toward DAO proposals and gauge votes.

Token Voting reads [historical voting power](../token-voting-plugin/voting-power.md#block-based-vs-timestamp-based-tokens) at the proposal snapshot. For example, if a holder changes delegates after the snapshot, the original delegate retains that weight for the proposal.

The adapter requires direct delegation. Calls to `delegateBySig` revert.

## Queries and clock

| Adapter method | Meaning |
|---|---|
| `getVotes(account)` | Current power delegated to the address |
| `getPastVotes(account, timestamp)` | Delegated power at a past timestamp |
| `getPastTotalSupply(timestamp)` | Historical total escrow power, including undelegated power |
| `balanceOf(account)` | Number of owned position NFTs |
| `clock()`, `CLOCK_MODE()` | Timestamp clock and its declaration |

## Selective position delegation

To delegate individual positions, use `setDelegateAddress`, `delegate(uint256[])` and `undelegate(uint256[])`. All three require `DELEGATION_TOKEN_ROLE`, which the setup grants to the DAO. The caller must own the positions passed to the token-list methods.
