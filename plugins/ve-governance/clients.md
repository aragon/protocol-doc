---
type: reference
title: VE client examples
tags: [governance]
reviewed: 2026-12-15
source: https://docs.bedrockdao.com/governance/bedrock-dao, https://docs.katana.network/katana/katana-staking/, https://app.aragon.org/dao/citrea-mainnet/0xA941b1C1D9aDC88C9241aA3ACA59E8B8f0386419/dashboard, https://app.aragon.org/dao/ethereum-mainnet/0xf204245b0B05E9A0780761E326552A569c1D6ceb/members, https://blog.aragon.org/introducing-mode-governance/, https://blog.aragon.org/announcing-the-launch-of-puffer-governance/, https://docs.yieldnest.finance/governance-and-tokenomics/ynd-and-veynd-tokenomics/veynd-parameters
---

# VE client examples

These examples show how protocols use locked voting power for proposals, incentives and rewards. Check the deployed contracts before assuming a published design is still active.

| Protocol | Documented implementation | Useful reference for | Primary evidence |
|---|---|---|---|
| Bedrock | BR staking produces veBR voting power that grows with stake duration. Gauges determine emissions and reward allocation in two-week epochs. | Recurring incentive allocation using growing voting power. | [Bedrock's governance documentation](https://docs.bedrockdao.com/governance/bedrock-dao), reviewed 29 October 2026; [reference case](./bedrock.md) |
| Citrea | xCTR stakers participate in CORE governance. The DAO also has a separate Gauge Admin process. | Separating proposals from gauge administration. | [Citrea DAO dashboard](https://app.aragon.org/dao/citrea-mainnet/0xA941b1C1D9aDC88C9241aA3ACA59E8B8f0386419/dashboard), reviewed 15 December 2026 |
| Cryptex | Keepers represent veCTX voting power from stakers and their delegates in governance votes. | Delegated voting on proposals. | [Cryptex DAO membership](https://app.aragon.org/dao/ethereum-mainnet/0xf204245b0B05E9A0780761E326552A569c1D6ceb/members), reviewed 15 December 2026 |
| Katana | Direct participation through vKAT positions, or automated participation through the transferable avKAT vault token. | Combining a non-transferable position with a liquid vault and an automated voting strategy. | [Katana's staking documentation](https://docs.katana.network/katana/katana-staking/), reviewed 29 October 2026; [reference case](./katana.md) |
| Mode | Stakers allocate gauge weights to direct incentives to protocols. The launch design accepted MODE and MODE/WETH pool tokens. | Using multiple staking assets to allocate ecosystem rewards. | [Aragon’s Mode announcement](https://blog.aragon.org/introducing-mode-governance/), reviewed 15 December 2026 |
| Puffer (historical) | The launch design let PUFFER holders stake for rewards and grow voting power over time. | An early example of time-based voting power. | [Aragon’s Puffer announcement](https://blog.aragon.org/announcing-the-launch-of-puffer-governance/), reviewed 15 December 2026 |
| YieldNest | Staking YND creates a veYND NFT whose voting power grows with time. Holders vote on strategies and incentives. | Connecting position age to governance decisions. | [YieldNest’s veYND parameters](https://docs.yieldnest.finance/governance-and-tokenomics/ynd-and-veynd-tokenomics/veynd-parameters), reviewed 15 December 2026 |

## Choosing a reference

Bedrock illustrates recurring incentive allocation using growing voting power. Katana adds a vault and automation around the participant's position.

These integrations span different contract generations. The [v1.4 walkthrough](../../guides/use-ve-governance.md) documents the component set pinned in this wiki; it is not a deployment recipe for every client above. For an existing integration, identify its escrow, voter, curve, queue, NFT, and adapter before choosing interfaces. The [version reference](./versions-and-upgrades.md) explains the differences that affect that choice.
