# Murk Privacy Protocol Spec

Specification for Murk Privacy, the privacy layer of Elysium, the Kinetiq L2 for the Hyperliquid ecosystem: a protocol where accounts, payments, swaps, assets and apps are private by default, connected to HyperEVM, Hyperliquid and Monero. Fees are paid in HYPE.

> **Version 0.2.0 (draft).**
>
> **STATUS: pre-launch, spec stage.** Every document here is a draft and may change without notice. Nothing described is deployed or audited. Parameters, mechanisms and names are proposals until marked otherwise. Where a point is undecided, the document says so under "Open questions".

![Layered diagram of Murk Privacy, the privacy layer of Elysium: Elysium and HyperEVM settlement at the base, a private-by-default layer, product pillars, and connections to HyperEVM, Hyperliquid and Monero](diagrams/hub.svg)

## What this repository is

The written design of Murk Privacy: what the system is for, how its parts fit, which assumptions it makes, and what is still undecided. It is meant to be read by users who want to know what they would be trusting, by integrators, and by reviewers who want to find mistakes early.

Each document starts with a plain "In short" block, then explains the topic, then gives "Technical details", then lists "Open questions".

## Table of contents

| Doc | Topic |
| --- | --- |
| [00 Overview](docs/00-overview.md) | The problem, the idea, and the whole system on one page |
| [01 Architecture](docs/01-architecture.md) | Elysium, settlement, account chains, shielded state, connections |
| [02 Settlement and verification](docs/02-settlement-and-verification.md) | Roles around the protocol, bonds, settlement path |
| [03 Accounts and private transfers](docs/03-accounts-and-private-transfers.md) | Notes, commitments, nullifiers, proofs, stealth addresses, account chains |
| [04 Private payments](docs/04-private-payments.md) | Transfers, payment links, batch payouts, checkout |
| [05 Private swaps](docs/05-private-swaps.md) | Hidden order flow and front-running resistance |
| [06 Private assets](docs/06-private-assets.md) | Issuance and transfer rules enforced by proofs |
| [07 Private apps](docs/07-private-apps.md) | Private contract model and SDK preview |
| [08 Proofs and view keys](docs/08-proofs-and-view-keys.md) | Key hierarchy, view keys, credentials and selective disclosure |
| [09 Security and trust](docs/09-security-and-trust.md) | Trust assumptions and risks, stated plainly |
| [10 Connections](docs/10-connections.md) | HyperEVM and Hyperliquid doors, plus the liquidity network |
| [11 Monero connection](docs/11-connection-monero.md) | Trustless XMR and HYPE atomic swaps, timelock parameters |
| [12 Fees](docs/12-fees.md) | What you pay for, in HYPE |
| [13 Roadmap](docs/13-roadmap.md) | Phases, without dates |
| [14 Threat model](docs/14-threat-model.md) | Adversaries, what each can learn or do, mitigations, out of scope |
| [Glossary](docs/glossary.md) | Terms used in the spec |
| [FAQ](docs/faq.md) | Common questions |

Open design questions are worked through in the [research notes](research/README.md): operator bonds and faults, ordering and finality, the proof system, connection verification, fees, and association sets.

Suggested reading order: Overview, Architecture, then the pillar you care about, then Security and trust and the Threat model.

### Where to start

| If you are | Start with | Then |
| --- | --- | --- |
| New to Murk Privacy | [00 Overview](docs/00-overview.md) and the [FAQ](docs/faq.md) | [Glossary](docs/glossary.md) for unfamiliar terms |
| A user who wants to know what you would be trusting | [09 Security and trust](docs/09-security-and-trust.md) | [14 Threat model](docs/14-threat-model.md) |
| A wallet or app builder | [03 Accounts and private transfers](docs/03-accounts-and-private-transfers.md) | [04 Private payments](docs/04-private-payments.md), [07 Private apps](docs/07-private-apps.md) |
| Looking at HyperEVM, Hyperliquid or Monero connections | [10 Connections](docs/10-connections.md) | [11 Monero connection](docs/11-connection-monero.md) |
| An operator, such as a liquidity provider | [02 Settlement and verification](docs/02-settlement-and-verification.md) | [Research note 01](research/01-operator-bonds-and-faults.md) |
| A reviewer looking for mistakes | [01 Architecture](docs/01-architecture.md) | [Research notes](research/README.md) and [open MIPs](https://github.com/MurkPrivacy/mips) |

The Monero swap timelock calculator and state machine live in [xmr-swap-model](https://github.com/MurkPrivacy/xmr-swap-model). A reference model of the HyperEVM, Hyperliquid and Elysium connections, with routes and a relayer fast path, lives in [elysium-connections-model](https://github.com/MurkPrivacy/elysium-connections-model).

Concrete changes to the design are proposed in the [MIPs repository](https://github.com/MurkPrivacy/mips): [MIP-2](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0002.md) on scoped view keys, [MIP-4](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0004.md) on shielded fee payment and [MIP-6](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0006.md) on association sets are examples. All are Drafts.

See the [changelog](CHANGELOG.md) for release history.

## Diagrams

- [diagrams/hub.svg](diagrams/hub.svg): Murk Privacy in layers: Elysium settlement, private by default, pillars and connections
- [diagrams/network-topology.svg](diagrams/network-topology.svg): account chains, proof verification on Elysium and connections
- [diagrams/xmr-swap-sequence.svg](diagrams/xmr-swap-sequence.svg): Monero swap, happy path

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Security reports go through [SECURITY.md](SECURITY.md). Participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).

## Links

- Website: https://murkprivacy.xyz
- X: https://x.com/MurkPrivacyHL
- GitHub: https://github.com/MurkPrivacy
- Brand kit: https://github.com/MurkPrivacy/brand-kit

## License

Documentation in this repository is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE). The Murk Privacy name and logo are covered separately in the brand kit.
