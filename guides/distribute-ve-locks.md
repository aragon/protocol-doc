---
type: guide
title: Turn a Distributor claim into a VE position
tags: [governance, permissions]
source: osx-capital-distributor/src/payoutActionEncoders/VotingEscrowLockPayoutActionEncoder.sol, osx-capital-distributor/src/CapitalDistributorPlugin.sol, osx-capital-distributor/src/factories/ActionEncoderFactory.sol, ve-governance/src/escrow/VotingEscrowIncreasing_v1_2_0.sol
---

# Turn a Distributor claim into a VE position

Use [`VotingEscrowLockPayoutActionEncoder`](https://github.com/aragon/osx-capital-distributor/blob/development/src/payoutActionEncoders/VotingEscrowLockPayoutActionEncoder.sol) when the recipient should receive a [VE position NFT](../plugins/ve-governance/positions.md) instead of liquid tokens or vault shares. For a new claim of 1,000 tokens with a 2.5% strategy fee, the DAO locks 975 tokens for the recipient and transfers 25 to the fee recipient. The claim consumes the full 1,000.

Start with the [Merkle campaign walkthrough](./distribute-tokens.md). Keep its allocations, proofs and strategy. Replace the direct payout configuration and authorizations with the steps below. The snippets run inside a Foundry test in the [Distributor checkout](https://github.com/aragon/osx-capital-distributor/tree/development). Use the walkthrough’s imports in a test directly under `tests/` and add the encoder import.

```solidity
import {VotingEscrowLockPayoutActionEncoder} from
    "../src/payoutActionEncoders/VotingEscrowLockPayoutActionEncoder.sol";
```

Bind `distributor` to the installed `CapitalDistributorPlugin`, `dao` to its DAO, and `condition` to installation helper 0. Use an `address escrow` for the v1.4 voting escrow. Verify that its `token()` equals `address(token)`, the DAO holds the gross allocation, and the net amount meets `minDeposit()`. A contract recipient must accept the NFT.

## 1. Register the encoder

The standard [deployment script](../deployment/capital-distributor.md) registers the vault encoder. A VE campaign needs a separate entry in the same action encoder factory. This example uses a fresh ID. If the factory already has a VE entry, read `registeredTypes(id)` and verify the implementation before reusing it.

```solidity
bytes32 encoderId = bytes32("ve-lock");
VotingEscrowLockPayoutActionEncoder implementation =
    new VotingEscrowLockPayoutActionEncoder();
distributor.actionEncoderFactory().registerActionEncoder(
    encoderId, address(implementation), "VE lock"
);
```

Registration is permissionless and IDs cannot be replaced. The [encoder source at the assessed revision](https://github.com/aragon/osx-capital-distributor/blob/6a40cfb3bc7aa467eacad17a4a7fb0daf998c0d2/src/payoutActionEncoders/VotingEscrowLockPayoutActionEncoder.sol) matches the file named in [Halborn's encoder report](https://github.com/aragon/osx-capital-distributor/blob/4300812ceb7ca192e2c0a30d377155b08c92f47d/audits/VotingEscrowLockPayoutActionEncoder%20Contract%20_%20SSC.pdf). That review covers the encoder only.

## 2. Authorize the calls and create the campaign

Use `strategy` and `settings` from the walkthrough. Set `hasFee` from the registered strategy's fee terms. The DAO must approve the escrow on the token and call `createLockFor` on the escrow. A fee adds a token transfer. In a live DAO, submit these calls through governance. Here `vm.startPrank` simulates the DAO.

```solidity
uint256 id;
{
    ICapitalDistributorPlugin.PayoutConfig memory payout =
        ICapitalDistributorPlugin.PayoutConfig({
            token: token,
            actionEncoderId: encoderId,
            actionEncoderInitData: abi.encode(escrow)
        });

    bytes4[] memory tokenCalls = new bytes4[](hasFee ? 2 : 1);
    tokenCalls[0] = IERC20.approve.selector;
    if (hasFee) tokenCalls[1] = IERC20.transfer.selector;
    bytes4[] memory escrowCalls = new bytes4[](1);
    escrowCalls[0] = bytes4(keccak256("createLockFor(uint256,address)"));

    vm.startPrank(address(dao));
    condition.allowSelectors(ExecuteSelectorCondition.SelectorTarget(address(token), tokenCalls));
    condition.allowSelectors(ExecuteSelectorCondition.SelectorTarget(escrow, escrowCalls));
    id = distributor.createCampaign("ipfs://ve-campaign", strategy, payout, settings);
    vm.stopPrank();
}

VotingEscrowLockPayoutActionEncoder encoder = VotingEscrowLockPayoutActionEncoder(
    address(distributor.getCampaign(id).actionEncoder)
);
assertEq(encoder.campaignVotingEscrow(id), escrow);
```

Check the campaign's encoder instance after creation. Its owner or DAO can call `setupCampaign` again to change the escrow for future claims. Recheck the asset and [execution permissions](../plugins/capital-distributor/payouts.md#execution-authorization) if the target changes.

## 3. Claim and verify ownership

Use the recipient's proof and cumulative entitlement. The final argument is empty because the encoder reads the escrow from campaign storage.

```solidity
vm.prank(recipient);
uint256 netAmount = distributor.claimCampaignPayout(
    id, recipient, abi.encode(merkleProof, totalEntitlement), ""
);
assertEq(distributor.getClaimedAmount(id, recipient), totalEntitlement);
```

The DAO approves exactly `netAmount`, then calls `createLockFor(netAmount, recipient)`. The escrow pulls the tokens from the DAO. Verify the new ID in `ownedTokens(recipient)`, the amount in `locked(tokenId)`, and the NFT's `ownerOf(tokenId)`. A later positive claim creates another position. If the lock reverts, the approval and claim record roll back together.

## Who can submit the claim?

The encoder compares the transaction caller with the **payout address**. Self-claims work by default. For a relayer, the DAO or encoder owner calls `encoder.setAllowedDelegate(relayer, true)` on the campaign instance. Check `encoder.canDelegate(relayer)` before submitting. This permission applies to every campaign sharing that instance. Allowing `encoder.ANY_ADDR()` opens submission to everyone.

With `claimCampaignPayoutToAddress`, the proof still belongs to the caller. If the destination differs, the caller also needs the encoder's delegate permission. This permission concerns claim submission only. [VE vote delegation](../plugins/ve-governance/delegation.md) is a separate decision.
