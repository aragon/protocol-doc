---
type: guide
title: Configure and Run a Gauge Vote
tags: [governance, voting]
source: ve-governance/src/setup/GaugeVoterSetup_v1_4_0.sol, ve-governance/src/voting/AddressGaugeVoter.sol, ve-governance/src/clock/Clock_v1_2_0.sol, ve-governance/test/v1_4_0/base/EscrowBase.sol, ve-governance/test/v1_4_0/integration/votingWithDelegations/Voting.sol
---

# Configure and Run a Gauge Vote

Suppose your DAO has 10,000 tokens to divide between two projects. Give each project a gauge, test how the voter counts votes and use the results to calculate each project's share.

## 1. Set the rules for the round

Start with an [installed VE voting system](../plugins/ve-governance/setup.md). Confirm the staking token, [voting power curve](../plugins/ve-governance/voting-power.md) and delegation adapter. The example uses the default setup, where delegates vote with their current power and votes carry over between epochs.

The [clock sets the voting window](../plugins/ve-governance/gauge-voting.md#the-voting-window). Publish the opening and closing times, eligible gauges and how you will select the block for measuring votes. For this round, count only the two project gauges and use the last block before voting closes. If neither receives votes, keep the budget in the treasury.

## 2. Register the gauges

The DAO receives `GAUGE_ADMIN_ROLE` on the voter at installation. Include one call to `createGauge(projectAddress, metadataURI)` per project in a [DAO proposal](./create-vote-execute.md). Use a unique, nonzero address for each gauge and publish metadata that identifies the project.

New gauges are active immediately. For a returning project, check `gaugeExists` and `isActive` and use `activateGauge` to restore an inactive gauge. If the voter starts paused, include `unpause()` after registration. Confirm that both gauges are active and the voter is unpaused before announcing the round.

## 3. Test the vote in Foundry

In the [VE repository](https://github.com/aragon/ve-governance), save this test as `test/v1_4_0/GaugeRound.t.sol`. The test fixture installs the contracts and grants the test contract permission to register gauges. One test account supplies all the votes so you can check the split directly.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.17;

import {EscrowBase} from "./base/EscrowBase.sol";
import {IGaugeVote} from "./versions.sol";

contract GaugeRoundTest is EscrowBase {
    function test_GaugeRound() public {
        address projectA = makeAddr("Project A");
        address projectB = makeAddr("Project B");
        voter.createGauge(projectA, "ipfs://project-a");
        voter.createGauge(projectB, "ipfs://project-b");
        assertTrue(voter.isActive(projectA) && voter.isActive(projectB));

        mintAndApproveEscrow(100 ether);
        escrow.createLock(100 ether);
        ivotesAdapter.delegate(address(this));

        vm.warp(voter.epochVoteStart());
        assertTrue(voter.votingActive() && !voter.paused());
        uint256 power = ivotesAdapter.getVotes(address(this));
        assertGt(power, 0);

        IGaugeVote.GaugeVote[] memory weights = new IGaugeVote.GaugeVote[](2);
        weights[0] = IGaugeVote.GaugeVote({gauge: projectA, weight: 3});
        weights[1] = IGaugeVote.GaugeVote({gauge: projectB, weight: 1});
        voter.vote(weights);

        uint256 id = voter.getWriteEpochId();
        assertEq(voter.epochGaugeVotes(id, projectA), power * 3 / 4);
        assertEq(voter.epochGaugeVotes(id, projectB), power / 4);
    }
}
```

Run the test from the repository root.

```sh
forge test --match-contract GaugeRoundTest
```

The test checks each gauge against the delegate's power at the time of the vote. Solidity rounds each share down to the nearest whole unit of voting power.

## 4. Calculate the allocations

Once the selected block is final, record its number and hash. Pin all three reads below to that block. A later withdrawal can [reduce the totals](../plugins/ve-governance/gauge-voting.md#read-gauge-results) even after voting closes.

```solidity
uint256 id = voter.getWriteEpochId();
uint256 weightA = voter.epochGaugeVotes(id, projectA);
uint256 weightB = voter.epochGaugeVotes(id, projectB);
```

If the combined weight is positive, multiply the budget by each project’s weight and divide by the combined weight. If the results are 300 and 100, project A receives 7,500 tokens and project B receives 2,500. Calculate in the token's smallest units and leave any rounding remainder in the treasury.

Publish the block, gauge addresses, weights and amounts so others can reproduce the calculation. The DAO can then [distribute the funds](../plugins/ve-governance.md#from-votes-to-payouts).
