---
type: reference
title: VE client examples
tags: [governance]
reviewed: 2026-12-15
source: https://docs.bedrockdao.com/governance/bedrock-dao, https://docs.katana.network/katana/katana-staking/, https://app.aragon.org/dao/citrea-mainnet/0xA941b1C1D9aDC88C9241aA3ACA59E8B8f0386419/dashboard, https://app.aragon.org/dao/ethereum-mainnet/0xf204245b0B05E9A0780761E326552A569c1D6ceb/members, https://blog.aragon.org/introducing-mode-governance/, https://blog.aragon.org/announcing-the-launch-of-puffer-governance/, https://docs.yieldnest.finance/governance-and-tokenomics/ynd-and-veynd-tokenomics/veynd-parameters
---

# VE client examples

Compare how protocols use locked voting power to set incentives, vote on proposals and manage rewards.

| Protocol | How holders participate | Source |
|---|---|---|
| [Bedrock](./bedrock.md) | Staking BR earns veBR voting power that grows over time and resets each season. Gauge votes direct rewards in two-week epochs. | [Governance](https://docs.bedrockdao.com/governance/bedrock-dao) |
| Citrea | xCTR stakers vote on CORE proposals. The DAO handles gauge administration separately. | [DAO dashboard](https://app.aragon.org/dao/citrea-mainnet/0xA941b1C1D9aDC88C9241aA3ACA59E8B8f0386419/dashboard) |
| Cryptex | Keepers cast the veCTX votes of stakers and their delegates on proposals. | [DAO membership](https://app.aragon.org/dao/ethereum-mainnet/0xf204245b0B05E9A0780761E326552A569c1D6ceb/members) |
| [Katana](./katana.md) | Holders can vote directly with vKAT or hold transferable avKAT shares and let the vault vote. | [Staking](https://docs.katana.network/katana/katana-staking/) |
| Mode | At launch, stakers could use MODE or MODE/WETH pool tokens to direct rewards to protocols. | [Launch announcement](https://blog.aragon.org/introducing-mode-governance/) |
| Puffer (historical) | Staking PUFFER earned rewards and increased voting power over time. | [Launch announcement](https://blog.aragon.org/announcing-the-launch-of-puffer-governance/) |
| YieldNest | Staking YND creates a veYND NFT. Voting power grows over time and lets holders vote on strategies and incentives. | [veYND parameters](https://docs.yieldnest.finance/governance-and-tokenomics/ynd-and-veynd-tokenomics/veynd-parameters) |

## Adapting an example

Before adapting the [v1.4 walkthrough](../../guides/use-ve-governance.md), match the deployed escrow, voter, curve, queue, NFT and adapter to the [version map](./versions-and-upgrades.md).
