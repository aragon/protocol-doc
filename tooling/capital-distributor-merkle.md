---
type: guide
title: Capital Distributor Merkle tools
source: osx-capital-distributor/script/utils/GenerateMerkleTree.s.sol, osx-capital-distributor/script/utils/GenerateProof.s.sol, osx-capital-distributor/script/utils/VerifyProof.s.sol
---

# Capital Distributor Merkle tools

Generate a Merkle root for [`MerkleDistributorStrategy`](https://github.com/aragon/osx-capital-distributor/blob/development/src/allocatorStrategies/MerkleDistributorStrategy.sol) and a proof for each recipient. Install dependencies and run the commands from the [Distributor repository root](https://github.com/aragon/osx-capital-distributor/blob/development/README.md#local-development).

## Recipient data

Use one entry per address, with the total entitlement in the payout token's smallest units:

```json
[
  { "account": "0x1111111111111111111111111111111111111111", "amount": 1000000000000000000 },
  { "account": "0x2222222222222222222222222222222222222222", "amount": 2000000000000000000 }
]
```

Combine duplicate addresses before generating the tree. The script reads `amount` as a `uint256`. If you prepare the JSON in JavaScript, preserve the exact digits of large token amounts. Converting them to `Number` can lose precision.

## Generate a root and proofs

Save the list as `script/fixtures/recipients.json`. These commands replace the generated tree and proof files under `script/fixtures/`.

```sh
mkdir -p script/fixtures/proofs
forge script script/utils/GenerateMerkleTree.s.sol:GenerateMerkleTree \
  --sig "run(string)" "script/fixtures/recipients.json"
forge script script/utils/GenerateProof.s.sol:GenerateProof
```

`GenerateMerkleTree` writes `script/fixtures/merkle-tree.json`. `GenerateProof` reads that tree and writes each recipient's amount, leaf, root and proof to `script/fixtures/proofs/proof-<address>.json`.

The scripts use [sorted pairs](../plugins/capital-distributor/merkle-allocations.md#leaf-and-proof-encoding) and carry any unpaired node to the next level. `GenerateProof` verifies each proof and reverts on failure.

## Verify a proof

Set `MERKLE_ROOT`, `RECIPIENT`, and `TOTAL_ENTITLEMENT` from the generated proof file. Set `MERKLE_PROOF` to its hash
array in bracket notation, such as `[0x123...,0x456...]`, using the complete hashes.

```sh
forge script script/utils/VerifyProof.s.sol:VerifyProof \
  --sig "verifyProof(bytes32,address,uint256,bytes32[])" \
  "$MERKLE_ROOT" "$RECIPIENT" "$TOTAL_ENTITLEMENT" "$MERKLE_PROOF"
```

Check the printed result. Both `VALID` and `INVALID` can return a successful process exit code. For multiple files, run the command once per proof and check each result.

## Use the generated data

Continue with the [campaign walkthrough](../guides/distribute-tokens.md#2-prepare-the-dao-actions) to submit the root and claim with the resulting proof data.
