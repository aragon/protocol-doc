---
type: concept
title: Voting Power
tags: [governance, voting]
source: ve-governance/src/curve/LinearIncreasingCurve.sol, ve-governance/src/libs/CurveConstantLib.sol, ve-governance/src/clock/Clock_v1_2_0.sol, ve-governance/script/deploy/DeployGauges_v1_4_0.s.sol, ve-governance/src/escrow/VotingEscrowIncreasing_v1_2_0.sol, ve-governance/src/libs/CurveConstantLibFlat.sol
---

# Voting Power

A [position's](./positions.md) voting power depends on how many tokens it holds and how long they have been locked.

The default linear curve rewards longer commitments. A flat curve gives the same weight to equal deposits regardless of age.

![A 100-token position grows from 100 to 200 votes over 104 weeks on the linear curve. The flat curve stays at 100.](./voting-power.svg)

For the linear curve, the following formula omits fixed-point rounding.

```text
age = min(max(query timestamp - recorded start, 0), 104 weeks)
power = deposited amount × (1 + age / 104 weeks)
```

A position with 100 tokens has about 150 units of voting power after 52 weeks. Power levels off at about 200 units after 104 weeks. Read `votingPower(tokenId)` for the actual value, including any changes to the position.

## The recorded start

The escrow rounds the start down to the beginning of the current week on its clock. A deposit halfway through that week already has half a week of growth. The [minimum lock period](./withdrawals.md) uses the same start.

The tokens remain in escrow until the holder [withdraws](./withdrawals.md).

## Implementation choices

Choose the curve when deploying the implementations. To keep a 100-token position at 100 votes throughout its lifetime, use the flat curve. In `DeployGauges_v1_4_0.s.sol` in the [VE repository](https://github.com/aragon/ve-governance), replace the `CurveConstantLib` import with this alias.

```solidity
import {CurveConstantLibFlat as CurveConstantLib} from "@libs/CurveConstantLibFlat.sol";
```

The script passes the same coefficients and maximum epoch count to the curve and [delegation adapter](./delegation.md). Keep them in sync so the delegate receives the power the position earns. The escrow [sets the curve address once](./setup.md#administrative-authority).

[Polaris Finance’s fork of Aragon VE](https://github.com/Polaris-Finance/ve-governance) takes a different approach. Its `LinearDecreasingCurve` reduces voting power to zero as a fixed-term lock approaches expiry. Audit coverage for this implementation is unconfirmed. Verify the scope of any audit against the revision you intend to use.

The linear curve keeps `warmupPeriod` for storage compatibility. The older quadratic curve applies a warmup. See the [version map](./versions-and-upgrades.md#configuration-map) for the curve each setup uses.
