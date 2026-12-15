---
type: concept
title: VE withdrawals and exit fees
tags: [governance, voting]
source: ve-governance/src/escrow/VotingEscrowIncreasing_v1_2_0.sol, ve-governance/src/queue/DynamicExitQueue.sol
---

# VE withdrawals and exit fees

To withdraw a [position](./positions.md), request an exit and collect your tokens after the waiting period. The queue issues a ticket that fixes the terms of your exit.

## Start, complete, or cancel

1. Approve the escrow to transfer the position NFT.
2. Call `beginWithdrawal(tokenId)`. It checks the minimum lock requirement, removes the position's power, takes NFT custody, and queues the ticket for its owner.
3. Once `canExit(tokenId)` is true, the ticket holder calls `withdraw(tokenId)`. The NFT is burned and the underlying tokens are returned minus the exit fee.

The minimum lock period ends at the recorded position start plus `minLock`. The escrow also blocks withdrawal at the creation timestamp, including for newly created tokens merged or split into the position.

To cancel a pending exit, call `cancelWithdrawalRequest(tokenId)` as the ticket holder. You get the NFT back with its original amount and start. Delegation updates immediately. The delegate must vote again during an open window to use the restored power in [gauge votes](./gauge-voting.md).

## Ticket terms

The queue saves the waiting period and fee rules when it issues a ticket. Later changes apply to new tickets.

| Fee mode | Waiting period and fee |
|---|---|
| Fixed | Exit after the configured wait, at a fixed percentage |
| Tiered | Exit after a minimum wait; higher fee through the full cooldown boundary, lower fee afterward |
| Dynamic | Exit after a minimum wait; fee declines linearly toward the lower rate |

Rates use basis points (100 means 1%) and durations use seconds. The v1.4 setup starts with a fixed fee. The queue administrator can change the mode for new tickets.

Read `queue(tokenId)` for the terms and `ticketHolder(tokenId)` for the claimant. Check `canExit(tokenId)` before submitting a withdrawal. Quote the fee in underlying tokens with `calculateFee(tokenId)`. The global `getTimeBasedFee(elapsed)` can use newer rules than the ticket.

A caller with `WITHDRAW_ROLE` can collect accumulated exit fees from the queue.
