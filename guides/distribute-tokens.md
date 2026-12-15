---
type: guide
title: Distribute tokens through a Merkle campaign
source: osx-capital-distributor/src/CapitalDistributorPlugin.sol, osx-capital-distributor/src/interfaces/ICapitalDistributorPlugin.sol, osx-capital-distributor/src/allocatorStrategies/MerkleDistributorStrategy.sol, osx-capital-distributor/src/CapitalDistributorPluginSetup.sol, osx-capital-distributor/script/utils/GenerateMerkleTree.s.sol, osx-capital-distributor/script/utils/GenerateProof.s.sol
---

# Distribute tokens through a Merkle campaign

Pay a list of recipients from a DAO treasury using [Capital Distributor](../plugins/capital-distributor.md). Start with the amount owed to each address, for example from [VE gauge results](./use-ve-governance.md#3-read-weights-for-an-allocation). Each recipient can prove their allocation and claim it directly.

[Install Distributor](../plugins/capital-distributor/setup.md) and fund the DAO with the payout token. Check the Merkle strategy's implementation, ID and fee terms in the DAO's strategy factory. The deployment script uses `bytes32("merkle-distributor-strategy")`. Substitute your registered ID if it differs.

Use a Foundry test or script in the [Distributor repository](https://github.com/aragon/osx-capital-distributor). Set `distributor` to the installed plugin, `condition` to installation helper `0` and `token` to the payout token.

## 1. Prepare allocations and proofs

Use the [Merkle tools](../tooling/capital-distributor-merkle.md) to generate and verify the tree. Set `merkleRoot` to its root and publish the list and proofs together.

## 2. Prepare the DAO actions

Import the plugin types, DAO action type, and execution condition:

```solidity
import {IERC20} from "@openzeppelin/contracts/interfaces/IERC20.sol";
import {Action} from "@aragon/commons/executors/IExecutor.sol";
import {ExecuteSelectorCondition} from "@aragon/conditions/ExecuteSelectorCondition.sol";
import {CapitalDistributorPlugin} from "../src/CapitalDistributorPlugin.sol";
import {ICapitalDistributorPlugin} from "../src/interfaces/ICapitalDistributorPlugin.sol";
```

Submit both actions through [DAO governance](./manage-permissions.md). The first lets Distributor transfer the payout token. The second creates the campaign.

```solidity
ExecuteSelectorCondition.SelectorTarget memory allowed =
    ExecuteSelectorCondition.SelectorTarget({where: address(token), selectors: new bytes4[](1)});
allowed.selectors[0] = IERC20.transfer.selector;

ICapitalDistributorPlugin.StrategyConfig memory strategy =
    ICapitalDistributorPlugin.StrategyConfig({
        strategyId: bytes32("merkle-distributor-strategy"),
        strategyParams: "",
        initData: abi.encode(merkleRoot)
    });
ICapitalDistributorPlugin.PayoutConfig memory payout =
    ICapitalDistributorPlugin.PayoutConfig({
        token: token, actionEncoderId: bytes32(0), actionEncoderInitData: ""
    });
ICapitalDistributorPlugin.CampaignSettings memory settings =
    ICapitalDistributorPlugin.CampaignSettings({startTime: 0, endTime: uint64(block.timestamp + 30 days)});

Action[] memory actions = new Action[](2);
actions[0] = Action({
    to: address(condition), value: 0,
    data: abi.encodeCall(ExecuteSelectorCondition.allowSelectors, (allowed))
});
actions[1] = Action({
    to: address(distributor), value: 0,
    data: abi.encodeCall(ICapitalDistributorPlugin.createCampaign,
        (bytes("ipfs://campaign-metadata"), strategy, payout, settings))
});
```

Encoder ID `bytes32(0)` selects a direct transfer. Any fee uses the same transfer permission. Read the campaign ID from `CampaignCreated`.

Other DAO spending can reduce the balance available for claims. Check [token behavior and permissions](../plugins/capital-distributor/payouts.md) before opening the campaign. To issue position NFTs, [use the VE lock encoder](./distribute-ve-locks.md).

## 3. Claim the allocation

A recipient or relayer submits the proof and total entitlement for `recipient`:

```solidity
bytes memory strategyData = abi.encode(merkleProof, totalEntitlement);
uint256 netAmount = distributor.claimCampaignPayout(campaignId, recipient, strategyData, "");
```

The DAO pays `recipient` the amount left after prior claims and fees. Only the entitlement holder can redirect a claim, using `claimCampaignPayoutToAddress` with their own proof.

Check eligibility with `isCampaignActive(campaignId)`. To [quote a payout](../plugins/capital-distributor/campaigns.md), subtract `getClaimedAmount` from `getCampaignPayout` and apply the fee to the difference.

## 4. Change entitlements when needed

During the claim window, have the DAO pause the campaign, call `updateCampaignMerkleRoot` on the strategy and resume the campaign. Publish new proofs using [cumulative allocations](../plugins/capital-distributor/merkle-allocations.md#updating-a-root).
