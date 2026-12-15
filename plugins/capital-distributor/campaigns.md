---
type: concept
title: Distributor campaigns and claims
tags: [governance]
source: osx-capital-distributor/src/CapitalDistributorPlugin.sol, osx-capital-distributor/src/interfaces/ICapitalDistributorPlugin.sol, osx-capital-distributor/src/utils/RatioUtils.sol
---

# Distributor campaigns and claims

A [Distributor](../capital-distributor.md) campaign sets who can claim a token, when they can claim it and how the DAO pays them.

Call `createCampaign` with nonempty metadata, `StrategyConfig`, `PayoutConfig` and `CampaignSettings`. The caller needs `CAMPAIGN_MANAGER_PERMISSION_ID`. The DAO funds claims from its treasury as recipients submit them.

## State and time

A campaign starts in `ACTIVE`. Recipients can claim while it is active, from the start timestamp up to but excluding the end timestamp. Set either bound to zero to omit it. A start must be at or after creation. An end must be in the future and after the start.

Before expiry, a manager can pause, resume or permanently end the campaign. Ending sets the state to `ENDED`. Expiry stops claims while leaving the stored state unchanged.

`isCampaignActive` and `isCampaignPaused` both check the time window. For example, a paused campaign returns `false` from `isCampaignPaused` before its start.

## Entitlements and fees

The strategy returns the recipient's total allocation. The plugin deducts previous claims before calculating the fee.

```text
newly claimable = total entitlement - previously claimed
fee = ceil(newly claimable × fee basis points / 10,000)
recipient payout = newly claimable - fee
```

With 1,000 units left to claim and a 2.5% fee, the DAO pays 975 to the recipient and 25 to the fee recipient. The plugin records all 1,000 as claimed. The [strategy factory](./setup.md#strategy-and-encoder-registries) caps fees at 1,000 basis points (10%).

To quote a payout, read the total with `getCampaignPayout(id, recipient, strategyData)` and prior claims with `getClaimedAmount(id, recipient)`. Check the campaign window, DAO balance and [execution permissions](./payouts.md) before submitting.

## Claim callers and destinations

- `claimCampaignPayout` checks the specified recipient’s allocation and pays that address. A relayer can submit the claim.
- `claimCampaignPayoutToAddress` verifies the caller's own entitlement and pays the address they choose.

The [VE lock encoder](../../guides/distribute-ve-locks.md#who-can-submit-the-claim) also checks who submitted the claim. A caller paying a different address needs permission on the encoder.

`PayoutClaimed` records the entitlement holder and net amount. For redirected claims, read the destination from the call.

`batchClaimCampaignPayout` accepts four equal-length arrays: campaign IDs, recipients, strategy data, and encoder data, with a maximum of 50 entries. Any reverting entry rolls back the entire batch.
