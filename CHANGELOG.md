# Changelog

All notable changes to this specification are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions describe the state of the draft, not a deployed protocol.

## [Unreleased]

### Added

- Link to [elysium-connections-model](https://github.com/MurkPrivacy/elysium-connections-model) from the README and from [10](docs/10-connections.md), a reference model of the HyperEVM, Hyperliquid and Elysium connections.
- "Where to start" table in the README that points each kind of reader to the right documents.
- Research notes in [research/](research/README.md), one per open research issue. Each compares prior art, states tradeoffs and gives a proposed direction that is not final:
  - [01 Stake and slashing](research/01-operator-bonds-and-faults.md): bonded, beacon-chain and restaked ETH, and which faults to slash. Addresses #1.
  - [02 Consensus and finality](research/02-ordering-and-finality.md): leader-based, pipelined and DAG-based BFT, and the shared shielded state. Addresses #2.
  - [03 Proof system](research/03-proof-system.md): Groth16, PLONK, Halo 2 and STARKs, setup model and a device measurement plan. Addresses #3.
  - [06 Connection verification](research/06-connection-verification.md): event proofs for Ethereum, Base and Robinhood Chain, safety limits and an escape path. Addresses #6.
  - [07 Fees and fee privacy](research/07-fees-and-fee-privacy.md): fee payment patterns and shielded fee payment. Addresses #7.
  - [08 Association sets](research/08-association-sets.md): optional, mandatory and multi-curator sets for shielded withdrawals. Background for MIP-6.
- Link to the research notes from the README.
- Glossary entries: Ethereum, Monero, Robinhood Chain and shape class.
- FAQ entries on direct corridors for Monero swaps and on how changes are proposed through MIPs.
- Glossary entries: corridor and MIP.
- Diagram in the threat model of where the device, validators, connected networks and an observer sit, and what each can see.
- FAQ entries on who can see what and on a dishonest validator majority, linking to the threat model.
- Glossary entries: asset identifier, batch payout, disclosure level, memo and payment link.
- Glossary entries: association set and association root.
- Proposed association sets section and open question in [03](docs/03-accounts-and-private-transfers.md), and an FAQ entry, both pointing to MIP-6.
- Proposed corridors section in [11](docs/11-connection-monero.md): direct ETH and XMR swaps per connected network, in the proposed order Robinhood Chain, Base, Ethereum, with no bridging step and no dates. Marked as a proposal, with the open question of how it fits the swap contract placement.
- Glossary entries: deposit label and publisher.
- FAQ entry on withdrawing without an association proof.
- Proposed shielded fee payment note in [12](docs/12-fees.md), pointing to MIP-4 and research note 07.
- Glossary entry: fee unit.
- Link from [08](docs/08-proofs-and-view-keys.md) to MIP-2 on scoped view keys.
- Research README ground rule that a note and the MIP it backs link to each other.
- Note in the network observer section of [14](docs/14-threat-model.md) on shape class padding, pointing to MIP-4.
- Open question in [14](docs/14-threat-model.md) on whether association sets add a threat model case.
- Note in [13](docs/13-roadmap.md) that Draft MIPs are not on the roadmap until accepted.
- FAQ entry on who can see the fee payer, pointing to MIP-4.
- README mention of association sets among the research topics, and a pointer to the MIPs repository.
- FAQ entry on view keys and glossary entry for metadata.
- Cross reference rule in the style guide.
- FAQ entries on the anonymity set, mixers and shape classes. Glossary entry for leaf.

### Changed

- Rebranded from Murk Privacy to Murk Privacy, the privacy layer of Elysium. Entries above keep the names that were current when they were written.
- The design now lives on Elysium, the Kinetiq L2 for the Hyperliquid ecosystem, which settles to HyperEVM and uses HYPE for gas. The own Layer 0, own validator set and ETH staking are removed. Ordering and settlement come from Elysium.
- Fees are paid in HYPE. There is no native token and no tokenomics.
- Connections are now HyperEVM, Hyperliquid and Monero. Robinhood Chain, Base and Ethereum are no longer connections, and the proposed swap corridors are Elysium and HyperEVM.
- Renamed [02](docs/02-settlement-and-verification.md), [research note 01](research/01-operator-bonds-and-faults.md) and [research note 02](research/02-ordering-and-finality.md) to match the new design. Rewrote the connections, fees, roadmap, security and threat model documents, the FAQ, the glossary and the diagrams.
- MIPs are now Murk Improvement Proposals. Numbering is unchanged.

## [0.2.0] - 2026-10-21

### Added

- Threat model ([14](docs/14-threat-model.md)): network observer, malicious validator minority, dishonest majority, connection contract bug, swap counterparty, device compromise, and what is out of scope.
- Key derivation tree, epoch and range scoping, disclosure levels, credential structure, presentation and credential revocation approach in [08](docs/08-proofs-and-view-keys.md). Closes #4.
- Timelock and refund parameter table for Monero swaps, online requirements, and griefing mitigations in [11](docs/11-connection-monero.md), with figures taken from the reference calculator at https://github.com/MurkPrivacy/xmr-swap-model. Closes #5.
- Glossary entries: connection contract, connection verifier, counterparty, epoch, ETH holder, XMR holder, griefing, issuer, nullifier key, receiving key, revocation, spending key, storage node, swap contract, validator set, verifier, watchtower.

### Changed

- Terminology aligned with the glossary: "bridge contract" is now "connection contract" throughout, and Murk Privacy itself is still described as not a bridge. Closes #8.
- Swap deadlines `T0` and `T1` are measured from the finalized ETH lock, and claims at or after `T1` are rejected.
- Security and trust, README index and swap docs link to the threat model and the parameters.

### Fixed

- Duplicated title text in the hub diagram.
- Swap sequence diagram label now matches the contract rules: refund is possible at any time after the lock.

## [0.1.0] - 2026-10-18

### Added

- Initial draft specification:
  - Overview and architecture of the network
  - Validators and staking
  - Private accounts and transfers, payments, swaps, assets and apps
  - Proofs and view keys
  - Security and trust
  - Connections to Ethereum, Base and Robinhood Chain, and the Monero connection with trustless atomic swaps
  - Fees in ETH
  - Roadmap
  - FAQ and glossary

### Changed

- Repositioned Murk Privacy as the privacy Layer 0: its own network with its own validators, with privacy built into the base layer.
