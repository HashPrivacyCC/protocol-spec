# Research notes

> Draft. Pre-launch, spec stage. These notes are working research, not decisions. Every recommendation is "proposed, not final".

## In short

The spec leaves several design questions open and tracks them as research issues. This directory holds one note per question. Each note states the context, compares real prior art, weighs the tradeoffs, and ends with a proposed direction and the questions that remain. The notes feed the spec documents and, where a change is concrete enough, a [MIP](https://github.com/MurkPrivacy/mips).

## Index

| Note | Question | Issue | Related spec |
| --- | --- | --- | --- |
| [01 Operator bonds and faults](01-operator-bonds-and-faults.md) | Whether operators post a HYPE bond, and which faults cost it | [#1](https://github.com/MurkPrivacy/protocol-spec/issues/1) | [02](../docs/02-settlement-and-verification.md), [09](../docs/09-security-and-trust.md) |
| [02 Ordering and finality](02-ordering-and-finality.md) | How Elysium ordering and settlement fit account chains and shielded state | [#2](https://github.com/MurkPrivacy/protocol-spec/issues/2) | [01](../docs/01-architecture.md) |
| [03 Proof system](03-proof-system.md) | Proof system, setup model, prover cost on consumer devices | [#3](https://github.com/MurkPrivacy/protocol-spec/issues/3) | [03](../docs/03-accounts-and-private-transfers.md), [08](../docs/08-proofs-and-view-keys.md) |
| [06 Connection verification](06-connection-verification.md) | How doors verify events on HyperEVM and Hyperliquid | [#6](https://github.com/MurkPrivacy/protocol-spec/issues/6) | [10](../docs/10-connections.md) |
| [07 Fees and fee privacy](07-fees-and-fee-privacy.md) | HYPE fee model and paying fees without a public payer | [#7](https://github.com/MurkPrivacy/protocol-spec/issues/7) | [12](../docs/12-fees.md) |
| [08 Association sets](08-association-sets.md) | How a withdrawal shows its deposit is in a vouched-for set without revealing which one | [MIP-6](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0006.md) | [03](../docs/03-accounts-and-private-transfers.md), [08](../docs/08-proofs-and-view-keys.md) |

Numbers 04 and 05 are unused. They were never assigned to a research note.

Note 07 is the background for [MIP-4, shielded fee payment](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0004.md) and note 08 for [MIP-6, optional association sets](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0006.md). The other notes have no MIP yet.

## How to read a note

Each note has the same shape:

1. **Context.** What the spec says today and why the question matters.
2. **Options.** Candidate designs, with the real systems they come from.
3. **Tradeoffs.** What each option costs and what it buys.
4. **Recommendation.** A proposed direction. It is a starting point for argument.
5. **Open questions.** What the note does not settle.

## Ground rules

- Figures quoted from other projects are approximate and attributed to the project they come from. They are not Murk Privacy benchmarks. Murk Privacy has none yet.
- Prior art is described from public documentation. If a description is wrong, open an issue.
- A note that leads to a concrete change links the MIP that carries it, and the MIP links back to the note. Today that is note 07 and MIP-4, and note 08 and MIP-6.
- A note never changes the spec by itself. Spec changes go through a pull request that updates every affected document, see [CONTRIBUTING.md](../CONTRIBUTING.md).
