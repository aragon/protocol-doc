---
type: concept
title: VE positions and ownership
tags: [governance, voting]
source: ve-governance/src/escrow/VotingEscrowIncreasing_v1_2_0.sol, ve-governance/src/lock/Lock_v1_2_0.sol
---

# VE positions and ownership

When you deposit tokens, the escrow records the amount and start time under a new token ID. The owner of the corresponding `LockV1_2_0` NFT controls withdrawal.

## Creating a position

The underlying token must have 18 decimals. A deposit must meet `minDeposit()` and increase the escrow's balance by exactly the requested amount, which excludes fee-on-transfer deposits.

Use `createLock(amount)` for your own position or `createLockFor(amount, recipient)` to mint the NFT to someone else. Both pull tokens from the caller. A contract recipient must accept a safe ERC-721 mint.

Each deposit creates a separate position. The [curve](./voting-power.md) uses its recorded start to calculate voting power. To combine deposits, check the merge rules below.

| Query | Meaning |
|---|---|
| `locked(tokenId)` | Deposited amount and recorded start |
| `ownedTokens(account)` | Position IDs owned by an address |
| `votingPower(tokenId)` | Current power of one position |
| NFT's `ownerOf(tokenId)` | Current owner |

A holder can [delegate the votes](./delegation.md) while keeping the NFT and withdrawal rights.

## Transfers, merges, and splits

By default, holders can transfer NFTs to and from escrow. Other transfers require a whitelisted sender or recipient, or globally enabled transfers. A transfer updates delegation for both owners.

**Merge.** Both positions must have the same owner, and the caller needs approval for both. Their starts must match unless both have reached the curve's maturity threshold.

**Split.** The owner must be on the split whitelist unless splitting is enabled globally. Each resulting position must meet the minimum deposit.

Both operations update delegated voting power.

To recover the underlying tokens, [request a withdrawal](./withdrawals.md).
