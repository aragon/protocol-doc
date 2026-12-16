---
type: concept
title: Merkle Allocations
tags: [governance]
source: osx-capital-distributor/src/allocatorStrategies/MerkleDistributorStrategy.sol, osx-capital-distributor/src/allocatorStrategies/AllocatorStrategyBase.sol
---

# Merkle Allocations

A Merkle root lets the DAO publish one value onchain for a whole recipient list. To claim, a recipient supplies a proof that their address and total allocation appear on that list. `MerkleDistributorStrategy` verifies the proof against the [campaign's](./campaigns.md) root.

## Leaf and proof encoding

Hash each address and amount once to build a leaf.

```solidity
bytes32 leaf = keccak256(abi.encodePacked(recipient, totalEntitlement));
```

Sort each pair before hashing it to match OpenZeppelin's `MerkleProof`. Double-hashing a leaf produces an incompatible proof.

Campaign creation passes `abi.encode(merkleRoot)` as the strategy's `initData`. A claim passes `abi.encode(merkleProof, totalEntitlement)` as strategy auxiliary data, where the proof is a `bytes32[]`.

The leaf covers only the address and amount. If two campaigns share a root, a recipient can use the same proof in each because each tracks claims separately.

## Updating a root

Pause the campaign during its claim window. Check that `isCampaignPaused(campaignId)` returns `true`, then have the strategy owner or DAO call `updateCampaignMerkleRoot(campaignId, abi.encode(newRoot))`. Supply a different, nonzero root.

Use cumulative allocations in the replacement list. If a recipient has claimed 1,000 and the new allocation is 1,200, they can claim another 200 before fees. Reducing the allocation to 900 leaves the original payment intact and nothing more to claim.

Publish the new list and proofs together. Use the [Merkle tools](../../tooling/capital-distributor-merkle.md) to generate them and the [campaign walkthrough](../../guides/distribute-tokens.md) to submit a claim.
