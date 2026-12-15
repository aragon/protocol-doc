---
type: example
title: "Buyback and Donate: avKAT"
tags: [automation, treasury]
source: capital-tree/script/Recipes.sol, capital-tree/src/actions/VaultDonateAction.sol, capital-tree/config/buyback-and-donate.example.json
---

# Buyback and Donate: avKAT

Use a [recurring buyback](buyback.md) to buy KAT with treasury USDC, pay a fee share of the purchased tokens to a fixed recipient and donate the rest to the avKAT staking vault. The donation benefits existing stakers; the `DAO.sol` contract receives no avKAT shares.

```mermaid
flowchart LR
    S[Stream: USDC] --> O[Open Fill: buy KAT] --> W{Weights}
    W --> F[Transfer fee]
    W --> D[Donate to avKAT]
```

## Choose the terms

Set the [Stream](../budgets/stream.md) rate and cap, the KAT demand for [Open Fill](../actions/open-fill.md), the vault, and the fee with its recipient. The cap limits the USDC offered per fill. The fee is in basis points: 500 means 5%. The recipe requires a fee above zero and below 10,000, and a nonzero recipient, so this flow always has a fee branch. Choose amounts in raw units: USDC uses six decimals and KAT uses eighteen.

## Where the proceeds go

A [Weight Splitter](../splitters/weight.md) divides the purchased KAT: the fee share goes to the recipient through [Transfer](../actions/transfer.md), fee first, and the rest goes to the vault. This recipe enables [`forwardSurplus`](../execution.md#inputs-and-outputs), so KAT received above the demand is divided the same way. Pre-existing treasury KAT and unspent USDC stay in the treasury.

The vault must support [Vault Donate](../actions/vault-donate.md). If the swap, the fee payment or the donation fails, the whole run rolls back. A paused vault or a fee recipient that cannot receive KAT therefore blocks this flow.

## Configure and operate

Use [`Recipes.buybackAndDonate`](https://github.com/aragon/capital-tree/blob/47eb5ef56e8f83822d832e23da49dc76b103d37c/script/Recipes.sol) and the [configuration example](https://github.com/aragon/capital-tree/blob/47eb5ef56e8f83822d832e23da49dc76b103d37c/config/buyback-and-donate.example.json). Review the complete configuration, replace placeholder addresses and choose your auction terms; the example amounts are illustrative.

Follow [Setup and permissions](../setup.md#the-install-proposal) to install the flow. Revenue goes to the `DAO.sol` contract; [sync the stream](../budgets/stream.md#operate-the-stream) after funding it. The registry must include `VaultDonateAction@1` before preparing this recipe.

Deployment and fork reproduction stay in the [repository runbook](https://github.com/aragon/capital-tree/blob/47eb5ef56e8f83822d832e23da49dc76b103d37c/docs/avkat-buyback.md#reproduce).

**Component source:** [StreamBudget.sol](https://github.com/aragon/capital-tree/blob/47eb5ef56e8f83822d832e23da49dc76b103d37c/src/budgets/StreamBudget.sol) · [OpenFillAction.sol](https://github.com/aragon/capital-tree/blob/47eb5ef56e8f83822d832e23da49dc76b103d37c/src/actions/OpenFillAction.sol) · [WeightSplitter.sol](https://github.com/aragon/capital-tree/blob/47eb5ef56e8f83822d832e23da49dc76b103d37c/src/splitters/WeightSplitter.sol) · [TransferAction.sol](https://github.com/aragon/capital-tree/blob/47eb5ef56e8f83822d832e23da49dc76b103d37c/src/actions/TransferAction.sol) · [VaultDonateAction.sol](https://github.com/aragon/capital-tree/blob/47eb5ef56e8f83822d832e23da49dc76b103d37c/src/actions/VaultDonateAction.sol).

[All examples](index.md).
