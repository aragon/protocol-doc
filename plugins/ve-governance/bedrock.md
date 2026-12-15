---
type: reference
title: Bedrock reference case
tags: [governance]
reviewed: 2026-10-29
source: https://docs.bedrockdao.com/governance/bedrock-dao, https://docs.bedrockdao.com/governance/br-and-vebr
---

# Bedrock reference case

[Bedrock](https://docs.bedrockdao.com/governance/bedrock-dao) stakers lock BR to earn veBR voting power. They vote on gauges to direct emissions and rewards in two-week epochs.

## Seasonal resets

[veBR](https://docs.bedrockdao.com/governance/br-and-vebr) is non-transferable. Voting power grows the longer a holder stakes BR, then resets at the season boundary.

A seasonal reset affects how the clock divides time, how the curve measures age and how the voter counts power. Compare the [Season and v1.4 configurations](./versions-and-upgrades.md#configuration-map) when choosing those contracts.

## Applying the example

1. Decide [what each gauge represents](./gauge-voting.md) and who receives its share of rewards.
2. Check the deployed clock, curve and voter before choosing an interface. The [VE walkthrough](../../guides/use-ve-governance.md) uses v1.4.
3. Check voting power immediately before and after a reset. Include a position opened near the boundary and one awaiting withdrawal.

[Katana](./katana.md) illustrates how a vault can vote on behalf of stakers.
