---
type: concept
title: Withdrawals
tags: [governance, voting]
source: ve-governance/src/escrow/VotingEscrowIncreasing_v1_2_0.sol, ve-governance/src/queue/DynamicExitQueue.sol
---

# Withdrawals

The DAO sets how long a [position](./positions.md) must stay locked and what it costs to exit. Voting power ends when the exit request succeeds. The holder collects the tokens after the waiting period.

## Configure the exit policy

The queue administrator uses `setMinLock(secondsLocked)` to set the minimum age for requesting an exit. The queue measures age from the position’s [recorded start](./voting-power.md#the-recorded-start). The escrow also blocks an exit at the creation timestamp, including when a newly created position was merged or split.

Choose a fee schedule for new tickets. Durations use seconds and rates use basis points, so `200` means 2%.

| Goal | Call on the exit queue |
|---|---|
| Require the same wait and fee for everyone | `setFixedExitFeePercent(rate, wait)` |
| Offer a lower fee after a deadline | `setTieredExitFeePercent(base, early, cooldown, minCooldown)` |
| Reduce the fee gradually as holders wait | `setDynamicExitFeePercent(minFee, maxFee, cooldown, minCooldown)` |

The default setup uses a fixed fee. For tiered and dynamic fees, the full cooldown must exceed the minimum wait and the early rate must exceed the final rate.

## Ticket terms

The queue saves the waiting period and fee rules when it issues a ticket. Later changes apply to new tickets.

![Example exit fees. Fixed tickets charge 2% from day four. Tiered and dynamic tickets allow exits from day one at 5%. The tiered rate drops to 2% just after day four. The dynamic rate reaches 2% on day four.](./exit-fees.svg)

In this example, a holder withdrawing 100 tokens after two days pays 5 tokens with a tiered ticket or about 4 with a dynamic ticket. A fixed ticket first allows withdrawal on day four.

At exactly four days, the tiered ticket still costs 5 tokens. Its fee drops to 2 tokens one second later. The dynamic fee reaches 2 tokens at the four-day mark.

## Track a withdrawal

After the owner approves the escrow to transfer the NFT, `beginWithdrawal(tokenId)` moves it into escrow and issues a ticket to the owner. Use `ticketHolder(tokenId)` to identify who can collect or cancel while the escrow holds the NFT.

Read `queue(tokenId)` for the saved terms and `calculateFee(tokenId)` for the current fee in token units. The global `getTimeBasedFee(elapsed)` can reflect a newer policy.

- **Completion.** Once `canExit(tokenId)` returns true, the ticket holder can call `withdraw(tokenId)`. The escrow burns the NFT and pays the holder the deposit minus the fee. An account with `WITHDRAW_ROLE` can collect accumulated fees from the queue.
- **Cancellation.** The ticket holder can call `cancelWithdrawalRequest(tokenId)` to recover the NFT with its original amount and start. Delegated power updates immediately. The delegate must vote again during an open window to include the restored power in [gauge votes](./gauge-voting.md).
