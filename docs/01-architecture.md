# 01 Architecture

> Draft. Pre-launch, spec stage. All of this is a design target, not a description of running software.

## In short

Murk Privacy is a protocol on Elysium. Each account keeps its own chain of state updates, so unrelated payments settle in parallel. Account contents are encrypted commitments. Contracts on Elysium verify zero-knowledge proofs that every update is valid, and never see amounts or parties. Elysium settles to HyperEVM, and other networks connect through doors that Elysium settles.

## Components

```mermaid
flowchart TD
    W["Wallet / app<br/>(builds proofs locally)"] --> A["Account chains<br/>(encrypted commitments)"]
    A --> C["Murk Privacy contracts on Elysium<br/>(verify proofs, check nullifiers)"]
    C --> S["Shielded state<br/>(commitments + nullifiers)"]
    C --> E["Elysium<br/>(orders and settles to HyperEVM)"]
    C --> D["Connections<br/>HyperEVM, Hyperliquid, Monero"]
```

### Built on Elysium

Elysium is the Kinetiq L2 for the Hyperliquid ecosystem. It orders transactions, settles to HyperEVM and uses HYPE for gas. Murk Privacy does not run its own validator set, its own consensus or its own staking. It inherits ordering and settlement from Elysium. Details in [02](02-settlement-and-verification.md).

### Settlement and finality

An update is final once Elysium has settled it to HyperEVM. Settlement is designed to be fast and deterministic, which means a settled update is final and not probabilistic. The settlement scheme belongs to Elysium. The aim is private payments that settle in moments. No figures are promised.

### Account chains

Each account has its own sequence of state updates, linked in order. Updates from unrelated accounts do not wait for each other, so they can settle in parallel. Only updates that touch shared state, such as a swap between two accounts, need ordering between chains. The content of every update is an encrypted commitment, validated with a zero-knowledge proof.

### Shielded state

Value is held as private notes. The contracts store commitments and spent nullifiers, never the notes themselves. See [03](03-accounts-and-private-transfers.md).

### Proof verification by contracts

A user's wallet produces the proof. A Murk Privacy contract on Elysium verifies it. A valid proof means: the sender owns the inputs, the totals balance, nothing is spent twice. The contracts learn nothing about amounts or parties beyond what the proof makes public.

### Data availability

Where encrypted note payloads and account updates are stored, and who must keep them available, is to be specified. See open questions.

### Connections

HyperEVM and Hyperliquid connect through private doors that Elysium settles, plus a liquidity network for fast transfers. Monero connects through native atomic swaps. See [10](10-connections.md) and [11](11-connection-monero.md).

## How a private payment moves

```mermaid
sequenceDiagram
    participant S as Sender wallet
    participant C as Contracts on Elysium
    participant R as Receiver wallet
    S->>S: Build update and proof locally
    S->>C: Submit encrypted update and proof
    C->>C: Verify proof, check nullifiers
    C-->>S: Accepted, settled by Elysium
    R->>C: Scan for new payloads
    R->>R: Decrypt notes meant for me
```

## Technical details

- **Finality.** An update is final when Elysium has settled it to HyperEVM. Murk Privacy adds no finality rule of its own.
- **Ordering.** Per-account order is a hash-linked sequence. Cross-account order is set by Elysium ordering. The exact data structure is to be specified.
- **State growth.** Commitments append to a tree and nullifiers to a set. Pruning and archival roles are to be specified.
- **Client work.** Proof generation happens on the user's device. Proof size and cost depend on the proof system, which is to be specified.

## Open questions

- Which verifier contract design keeps proof checking cheap in HYPE gas.
- Data availability design: Elysium data, dedicated storage nodes, or another scheme.
- How cross-account operations such as swaps are ordered without leaking order flow.
- How light clients check that an update has settled.
- Upgrade process for the contracts.
