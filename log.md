# Change log

## 2026-12-16

- Reworked the VE guide around running a gauge vote and the Distributor examples around verifying payouts.

- Compared Capital Tree and Capital Distributor, put setup first in the VE and Distributor references and illustrated voting power and exit fees.

## 2026-12-15

- Edited the VE Governance and Capital Distributor guides and references for clarity.
- Updated the VE Governance and Capital Distributor source snapshots and documented Merkle claims that create VE positions.

## 2026-11-30

- Corrected the Capital Tree pages against the source: added the fee branch to the avKAT example, the Open Fill checkpoint grant and the minimum OSx versions to setup, the full voter check to the compose guide, and token-behavior, solver-custody and event caveats.

## 2026-11-19

- Added Capital Tree concepts, execution, component interfaces, setup and recipe composition guidance from source snapshot `47eb5ef`, with recurring-buyback and distribution examples.
- Consolidated solver integration into one guide covering GenericFillSolver, offer queries, node-data encoding and submission with viem; linked component definitions and pinned source files. Capital Tree repository consolidation remains separate.

## 2026-10-29

- Added source-pinned VE Governance concepts and a holder/integration walkthrough for the v1.4 component set, including persistent gauge accounting and withdrawal tickets.
- Added source-pinned Capital Distributor concepts and a Merkle campaign walkthrough, including treasury funding, conditional execution, cumulative claims, and fees; connected both components through the navigation and allocation workflow.

- Consolidated VE version and upgrade guidance and Merkle tooling. Removed repeated permission tables and proof recipes.

## 2026-10-16

- Extended the approved voice pilot across the repository's authored prose; preserved source-derived ABI content, technical examples, and operating rules. Independent fidelity and voice reviews are complete; human review of the draft PR is pending.
- Applied a targeted voice pilot to the root index, ratio reference, and PluginSetupProcessor concept; approved by the user before the wider prose pass.
- Reworked the existing-token importing guide around compatibility, wrapping trade-offs, and the community's token choice; added an independent installation example and a continuous path through delegation and snapshot readiness. An adversarial section-by-section review refined the delegation assumptions, both token paths, and the handoff to the proposal guide.
- Removed the earlier plugin documentation rewrite from this branch, including the staged-governance walkthrough. Retained distinct audit corrections and made the reviewed importing guide's dependency instructions independent of that rewrite.

## 2026-09-08

- Clarified proposal snapshots, excluded voting power, permission boundaries, and installation encoding after the plugin content audit.
