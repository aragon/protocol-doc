---
type: concept
title: Positions
tags: [governance, voting]
source: ve-governance/src/escrow/VotingEscrowIncreasing_v1_2_0.sol, ve-governance/src/lock/Lock_v1_2_0.sol
---

# Positions

Each deposit creates a position with its own amount, start time and NFT. The NFT owner controls [withdrawal](./withdrawals.md) and can [delegate voting power](./delegation.md) while retaining ownership.

## Creating a position

The escrow accepts an 18-decimal token. It checks that each deposit meets `minDeposit()` and increases its balance by the exact amount requested. Tokens that charge a transfer fee can fail this check.

Both creation methods pull tokens from the caller. Choose the method according to who should own the position.

| Escrow call | NFT owner |
|---|---|
| `createLock(amount)` | Caller |
| `createLockFor(amount, recipient)` | Recipient |

For example, a DAO issuing positions to grant recipients uses `createLockFor` so each recipient controls their own exit. A contract receiving a position must accept a safe ERC-721 mint.

## Reading a position

Use the token ID to match the escrow record to its owner. The [voting power curve](./voting-power.md) uses the recorded start to calculate the position’s age.

| Query | Meaning |
|---|---|
| `locked(tokenId)` | Deposited amount and recorded start |
| `ownedTokens(account)` | Position IDs owned by an address |
| `votingPower(tokenId)` | Current power of one position |
| NFT's `ownerOf(tokenId)` | Current owner |

## Transfers, merges, and splits

By default, transfers are limited to movements into and out of escrow. The DAO can allow transfers involving a specific address with `setWhitelisted(account, true)` on the NFT contract or allow all transfers with `enableTransfers()`. A transfer updates delegation for both owners.

A merge requires the same owner and approval for both positions. Their recorded starts must match unless both positions have reached the curve’s maturity threshold. The surviving position keeps its start time.

The DAO can enable splitting for an owner with `setEnableSplit(owner, true)` on the escrow or for everyone with `enableSplit()`. Each resulting position must meet the minimum deposit. After a merge or split, refresh the owner's position IDs and delegated voting power.
