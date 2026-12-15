---
type: guide
title: Lock, delegate, and vote with VE
source: ve-governance/src/escrow/VotingEscrowIncreasing_v1_2_0.sol, ve-governance/src/delegation/EscrowIVotesAdapter.sol, ve-governance/src/voting/AddressGaugeVoter.sol, ve-governance/src/voting/IAddressGaugeVoter.sol, ve-governance/src/queue/DynamicExitQueue.sol
---

# Lock, delegate, and vote with VE

Lock tokens, vote for two gauges and withdraw your deposit using [VE v1.4](../plugins/ve-governance/setup.md). The [VE repository](https://github.com/aragon/ve-governance) covers the build and import paths.

Use `escrow`, `adapter`, `voter` and `queue` from the same deployment. Choose two active gauges. Set `amount` to at least `minDeposit()` and fund `holder` with that amount.

Send the calls from the holder's wallet. If you route them through a contract, the VE contracts see that contract as the caller.

```solidity
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {IERC721} from "@openzeppelin/contracts/token/ERC721/IERC721.sol";
import {VotingEscrowV1_2_0} from "@escrow/VotingEscrowIncreasing_v1_2_0.sol";
import {EscrowIVotesAdapter} from "@delegation/EscrowIVotesAdapter.sol";
import {AddressGaugeVoter} from "@voting/AddressGaugeVoter.sol";
import {IAddressGaugeVote} from "@voting/IAddressGaugeVoter.sol";
import {DynamicExitQueue} from "@queue/DynamicExitQueue.sol";
```

## 1. Deposit and choose a delegate

Approve the deposit, create the position and delegate to yourself to vote directly.

```solidity
IERC20(escrow.token()).approve(address(escrow), amount);
uint256 tokenId = escrow.createLock(amount);
adapter.delegate(holder);
```

The holder receives an NFT. Read `locked(tokenId)` for the amount and start time. Compare `votingPower(tokenId)` with `adapter.getVotes(holder)` to see [how much power the position earns and how much the holder can cast](../plugins/ve-governance/delegation.md).

## 2. Cast relative weights

Submit the vote when `voter.votingActive()` is true and `voter.paused()` is false.

```solidity
IAddressGaugeVote.GaugeVote[] memory weights = new IAddressGaugeVote.GaugeVote[](2);
weights[0] = IAddressGaugeVote.GaugeVote({weight: 3, gauge: gaugeA});
weights[1] = IAddressGaugeVote.GaugeVote({weight: 1, gauge: gaugeB});
voter.vote(weights);
```

Gauge A receives about 75% of the votes and B receives 25%. In v1.4's default configuration, these votes carry over to the next epoch. Vote again during an open window to replace the split or include newly earned power.

## 3. Read weights for an allocation

Choose a block for the payout and read the gauge weights at that block.

```solidity
uint256 bucket = voter.getWriteEpochId();
uint256 weightA = voter.epochGaugeVotes(bucket, gaugeA);
uint256 weightB = voter.epochGaugeVotes(bucket, gaugeB);
```

The snippet reads its execution block. In an app or indexer, pin all three RPC calls to the same block because [totals can fall after voting closes](../plugins/ve-governance/gauge-voting.md).

If the only eligible gauges are A with 300 votes and B with 100, a proportional split of 10,000 tokens gives A's recipients 7,500 and B's recipients 2,500. [Create a Merkle campaign](./distribute-tokens.md) with the amount owed to each address.

## 4. Begin an exit

Once the minimum lock period has elapsed, approve the NFT transfer and request withdrawal from the owner's wallet.

```solidity
IERC721(escrow.lockNFT()).approve(address(escrow), tokenId);
escrow.beginWithdrawal(tokenId);
```

The position stops contributing power. Read the withdrawal ticket with `queue.queue(tokenId)`, check the fee with `queue.calculateFee(tokenId)` and use `queue.canExit(tokenId)` to find out when the holder can withdraw.

When eligible, the ticket holder calls `escrow.withdraw(tokenId)` to receive the tokens minus the fee. To keep the position, call `escrow.cancelWithdrawalRequest(tokenId)` while the ticket is pending. Vote again during an open window to include the restored power.

The [withdrawal page](../plugins/ve-governance/withdrawals.md) covers ticket-specific fees and waiting periods.
