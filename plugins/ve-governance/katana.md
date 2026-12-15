---
type: reference
title: Katana reference case
tags: [governance]
reviewed: 2026-10-29
source: https://github.com/katana-network/katana-docs/blob/7c044eb1b3bf3e97e75ec298775463cc56bc5ded/docs/katana/katana-staking.md, https://github.com/katana-network/katana-docs/blob/7c044eb1b3bf3e97e75ec298775463cc56bc5ded/docs/katana/how-to/kat-token-overview.md, https://github.com/katana-network/katana-docs/blob/7c044eb1b3bf3e97e75ec298775463cc56bc5ded/docs/katana/how-to/kat-convert-vkat-to-avkat.md, https://github.com/katana-network/katana-docs/blob/7c044eb1b3bf3e97e75ec298775463cc56bc5ded/docs/katana/how-to/kat-vote-on-gauges.md
---

# Katana reference case

[Katana](https://docs.katana.network/katana/katana-staking/) lets KAT holders manage their own votes or have a vault vote and compound rewards for them.

## Positions and vault shares

| Path | What the participant holds | Who manages participation |
|---|---|---|
| Lock KAT directly | A non-transferable vKAT position NFT | The holder votes on gauges and claims rewards. |
| Deposit KAT into the avKAT vault | Transferable ERC-4626 vault shares | A strategy manages the underlying vKAT position, votes, collects rewards, and compounds them. |

You can transfer or sell [avKAT shares](https://docs.katana.network/katana/how-to/kat-token-overview/) while the vault holds the underlying vKAT position.

If you already hold a vKAT NFT, [deposit it into the vault](https://docs.katana.network/katana/how-to/kat-convert-vkat-to-avkat/) with `depositTokenId(tokenId, receiver)`. To recover KAT, redeem your shares for a vKAT position, then withdraw through escrow. Include both steps when estimating exit time.

## Voting and reward payments

Direct voters [claim rewards through Merkl](https://docs.katana.network/katana/katana-staking/). For avKAT holders, the vault claims and reinvests those rewards.

## Before integrating

Start with Katana's [contract addresses](https://docs.katana.network/katana/how-to/kat-token-overview/#contract-addresses-reference).

- Katana's [voting tutorial](https://docs.katana.network/katana/how-to/kat-vote-on-gauges/) passes a token ID to `vote` and `reset`. The v1.4 [address voter](./gauge-voting.md) identifies voters by address. Choose the calls that match the deployed voter's ABI.
- Read the vault's redemption terms and the escrow queue's current fees and waiting periods before quoting an exit.
