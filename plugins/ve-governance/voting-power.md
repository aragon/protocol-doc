---
type: concept
title: VE voting-power curve
tags: [governance, voting]
source: ve-governance/src/curve/LinearIncreasingCurve.sol, ve-governance/src/libs/CurveConstantLib.sol, ve-governance/src/clock/Clock_v1_2_0.sol, ve-governance/script/deploy/DeployGauges_v1_4_0.s.sol, ve-governance/src/escrow/VotingEscrowIncreasing_v1_2_0.sol, ve-governance/src/libs/CurveConstantLibFlat.sol
---

# VE voting-power curve

A [position's](./positions.md) voting power depends on how many tokens it holds and how long they have been locked.

The v1.4 deployment script gives the curve and [delegation adapter](./delegation.md) the same growth rate. The formula below omits fixed-point rounding.

```text
age = min(max(query timestamp - recorded start, 0), 104 weeks)
power = deposited amount × (1 + age / 104 weeks)
```

A position with 100 tokens has about 150 units of voting power after 52 weeks. Power levels off at about 200 units after 104 weeks. Read `votingPower(tokenId)` for the actual value, including any changes to the position.

## The recorded start

The v1.4 escrow rounds the start down to the beginning of the current week on its clock. A deposit halfway through that week already has half a week of growth. The [minimum lock period](./withdrawals.md) uses the same start.

The tokens remain in escrow until the holder [withdraws](./withdrawals.md).

## Implementation choices

Set the same coefficients and maximum epoch count in the curve and adapter constructors so both calculate the same voting power. To use the flat curve in `CurveConstantLibFlat`, change how the deployment script constructs the implementations.

The linear curve keeps `warmupPeriod` for storage compatibility. The older quadratic curve applies a warmup. See the [version map](./versions-and-upgrades.md#configuration-map) for the curve each setup uses.
