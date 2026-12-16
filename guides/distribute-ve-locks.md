---
type: guide
title: Turn a Distributor Claim into a VE Position
tags: [governance, permissions]
source: osx-capital-distributor/src/payoutActionEncoders/VotingEscrowLockPayoutActionEncoder.sol, osx-capital-distributor/src/CapitalDistributorPlugin.sol, osx-capital-distributor/src/factories/ActionEncoderFactory.sol, ve-governance/src/escrow/VotingEscrowIncreasing_v1_2_0.sol
---

# Turn a Distributor Claim into a VE Position

A recipient can claim tokens directly into voting escrow. The DAO deposits the tokens and the recipient receives a [VE position NFT](../plugins/ve-governance/positions.md). On a 1,000-token claim with a 2.5% fee, the DAO locks 975 and pays 25 to the fee recipient.

Start with the allocations, proofs and strategy from the [Merkle campaign](./distribute-tokens.md). Use [`VotingEscrowLockPayoutActionEncoder`](https://github.com/aragon/osx-capital-distributor/blob/development/src/payoutActionEncoders/VotingEscrowLockPayoutActionEncoder.sol) for the payout. In a Foundry test directly under `tests/` in the [Distributor checkout](https://github.com/aragon/osx-capital-distributor/tree/development), keep the original imports and add the encoder.

```solidity
import {VotingEscrowLockPayoutActionEncoder} from
    "../src/payoutActionEncoders/VotingEscrowLockPayoutActionEncoder.sol";
```

Use the installed `distributor` and its `dao`. Set `condition` to helper `0` from installation. Set `escrow` to the v1.4 escrow address. Check that `token()` matches `address(token)`, the DAO holds the gross amount and the net deposit meets `minDeposit()`. Contract recipients must accept the NFT.

## 1. Register the encoder

The [deployment script](https://github.com/aragon/osx-capital-distributor/blob/development/script/Deploy.s.sol) registers a vault encoder. Register the VE encoder separately under an unused ID. Anyone can register an ID, and the mapping is permanent. Before reusing an existing entry, check its implementation with `registeredTypes(id)`.

```solidity
bytes32 encoderId = bytes32("ve-lock");
VotingEscrowLockPayoutActionEncoder implementation =
    new VotingEscrowLockPayoutActionEncoder();
distributor.actionEncoderFactory().registerActionEncoder(
    encoderId, address(implementation), "VE lock"
);
```

## 2. Authorize the calls and create the campaign

Reuse `strategy` and `settings` from the Merkle campaign. Set `hasFee` from the strategy's fee terms. Authorize the token approval, the escrow deposit and any fee transfer.

The test uses `vm.startPrank` to simulate calls from the DAO. Submit the same calls through governance in a live deployment.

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

The owner or DAO can change a campaign's escrow with `setupCampaign`. If the address changes, verify the asset and [execution permissions](../plugins/capital-distributor/payouts.md#execution-authorization) again.

## 3. Verify the payout and NFT ownership

Use the recipient's proof and cumulative entitlement. The final argument is empty because the encoder reads the escrow from campaign storage.

```solidity
vm.prank(recipient);
uint256 netAmount = distributor.claimCampaignPayout(
    id, recipient, abi.encode(merkleProof, totalEntitlement), ""
);
assertEq(distributor.getClaimedAmount(id, recipient), totalEntitlement);
```

The DAO approves `netAmount` and calls `createLockFor(netAmount, recipient)`. The escrow pulls the tokens from the DAO and mints a new NFT for each successful claim. If the lock reverts, the approval and claim record roll back together.

Find the new ID in `ownedTokens(recipient)`. Check the deposit with `locked(tokenId)` and confirm ownership with `ownerOf(tokenId)` on the NFT contract.

## Who can submit the claim?

By default, the caller must be the **payout address**. To allow a relayer, the DAO or encoder owner calls `encoder.setAllowedDelegate(relayer, true)` on the campaign instance. Verify with `encoder.canDelegate(relayer)`.

The permission covers every campaign sharing that instance. Allowing `encoder.ANY_ADDR()` opens submission to everyone.

For `claimCampaignPayoutToAddress`, the proof must cover the caller’s allocation. Redirecting the payout to a different address also requires permission on the encoder. The NFT holder chooses [who can vote](../plugins/ve-governance/delegation.md) separately.
