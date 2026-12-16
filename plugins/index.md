# Plugins

A `DAO.sol` contract installs plugins through the [plugin framework](../framework/index.md). Proposal-based governance plugins share [common building blocks](../common/index.md), including the [proposal lifecycle](../common/proposal.md) and [membership model](../common/membership.md).

VE Governance records gauge allocations. Capital Tree automates recurring capital flows. Capital Distributor manages claims against a DAO treasury.

**Exact signatures for the proposal-governance plugins:** the generated ABI references include their public functions, events, errors and constants with NatSpec: [token voting](../abi/token-voting-plugin/index.md), [multisig](../abi/multisig-plugin/index.md), [admin](../abi/admin-plugin/index.md), [SPP](../abi/staged-proposal-processor-plugin/index.md), [lock to vote](../abi/lock-to-vote-plugin/index.md).

## Token Voting Plugin

Token-weighted "one token, one vote" governance:

- [Token Voting Plugin](./token-voting-plugin.md) — the plugin overview, proposal lifecycle, and permissions. **Start here.**
- [Voting power](./token-voting-plugin/voting-power.md) — the token, the snapshot, delegation, and who may propose.
- [Governance tokens](./token-voting-plugin/governance-tokens.md) — mint a new token, reuse an `IVotes` token, or wrap an existing ERC-20.

**The shared voting model** (the Token Voting Plugin builds on it; other voting plugins can reuse it):

- [Majority voting](./majority-voting.md) — the support / participation / approval thresholds and pass-fail math.
- [Voting modes](./voting-modes.md) — Standard vs Early Execution vs Vote Replacement.

## Multisig Plugin

Approval by a fixed member set: a proposal passes once `minApprovals` members approve:

- [Multisig Plugin](./multisig-plugin.md) — the approval model, proposal lifecycle, and permissions. **Start here.**
- [Membership & eligibility](./multisig-plugin/membership.md) — managing members, the `minApprovals` invariant, and the two-speed eligibility model.

## Admin Plugin

Direct execution by a single trusted address, no vote, no window, for bootstrapping and fully-controlled `DAO.sol` contracts:

- [Admin Plugin](./admin-plugin.md) — the zero-width proposal lifecycle, the centralization trade-off, and migrating away.

## Staged Proposal Processor (SPP)

Meta-governance: orchestrate other plugins into a multi-stage pipeline (e.g. multisig → token vote → admin):

- [Staged Proposal Processor (SPP)](./spp-plugin.md) — the model, why to compose plugins, the rule condition, and setup. **Start here.**
- [Stages & bodies](./spp-plugin/stages-and-bodies.md) — the data model, and the approval / optimistic / timelock stage shapes.
- [Lifecycle & state machine](./spp-plugin/lifecycle.md) — how a proposal advances, the push/pull tally, cancel/edit.
- [Composing bodies](./spp-plugin/composing-bodies.md) — making a plugin (or an external Safe) usable as a stage body.

## Lock to Vote Plugin

Token-weighted voting where power comes from tokens you *lock* into escrow (custody), not from a balance snapshot:

- [Lock to Vote Plugin](./lock-to-vote-plugin.md) — lock-vs-snapshot, the voting model, and permissions. **Start here.**
- [The LockManager](./lock-to-vote-plugin/lock-manager.md) — the vault and its unlock rules.

## VE Governance

- [VE Governance](./ve-governance.md) explains how a DAO can use locked tokens to allocate a budget.
- [Setup and Permissions](./ve-governance/setup.md) covers installation and the settings the DAO controls.
- [Positions](./ve-governance/positions.md) covers ownership, transfers, merges and splits.
- [Voting Power](./ve-governance/voting-power.md) compares linear and flat curves.
- [Delegation](./ve-governance/delegation.md) explains how the adapter supplies votes to a delegate.
- [Gauge Voting](./ve-governance/gauge-voting.md) covers voting windows and how to read results.
- [Withdrawals](./ve-governance/withdrawals.md) explains exit tickets and fees.
- [Versions and Upgrades](./ve-governance/versions-and-upgrades.md) maps each setup to its contracts.

## Capital Tree

Compose and run recurring, automated capital flows for buybacks, swaps, treasury operations and more:

- [Capital Tree](./capital-tree.md) — the overview and reading paths. **Start here.**
- [Concepts](./capital-tree/concepts.md) — how budgets, nodes, actions and splitters form a flow, with a worked example.
- [Budgets](./capital-tree/budgets/index.md) — how much capital is available: a balance, a stream or a claimable entitlement.
- [Actions](./capital-tree/actions/index.md) and [Splitters](./capital-tree/splitters/index.md) — what happens to each allocation and how it branches.
- [Examples](./capital-tree/examples/index.md) — compose the pieces into buybacks, donations and distributions.
- [Setup and permissions](./capital-tree/setup.md) — install a flow and control who can run or change it.
- [Capital Tree vs Capital Distributor](./capital-tree/comparison.md) compares the flows each plugin supports.

## Capital Distributor

- [Capital Distributor](./capital-distributor.md) explains how a DAO pays claims from its treasury.
- [Setup and Permissions](./capital-distributor/setup.md) covers installation and registration of strategies and encoders.
- [Campaigns and Claims](./capital-distributor/campaigns.md) covers timing, fees and who can claim.
- [Merkle Allocations](./capital-distributor/merkle-allocations.md) explains how to encode proofs and update a root.
- [Payouts](./capital-distributor/payouts.md) lists the calls the DAO must authorize for each payout.

## Where to start

New to the framework? Read [what a plugin is](../framework/plugins.md) and [how installation works](../framework/plugin-setup-processor.md) first, then any plugin here.
