# 02 Ordering and finality

> Draft research note. Pre-launch, spec stage. The recommendation is proposed, not final. Addresses [issue 2](https://github.com/MurkPrivacy/protocol-spec/issues/2).

## In short

Murk Privacy wants fast, deterministic finality and parallel settlement for unrelated accounts. It does not run its own consensus. Elysium orders transactions and settles to HyperEVM, so finality is Elysium finality. This note covers what that leaves for the protocol to decide: how updates are batched, how shared shielded state is applied in order, and how swaps avoid leaking order flow.

## Context

[01](../docs/01-architecture.md) describes account chains: each account has its own hash-linked sequence of updates, and contracts on Elysium verify the proofs. Four requirements follow from the spec.

1. Deterministic finality. A settled update is final, not probabilistic.
2. Payment-scale throughput without promising figures.
3. Doors and light clients must be able to check settlement cheaply ([06](06-connection-verification.md)).
4. Ordering of shared-state operations such as swaps must not leak order flow.

## A hidden constraint: shared shielded state

Account chains order one account's own updates. They do not remove shared state. In a note-based design every transfer does two things to global structures.

- It inserts nullifiers into one spent set. Two transfers spending different notes touch different nullifiers, so they do not conflict, but both must be checked against the same set.
- It appends commitments to one Merkle tree. Appends are order dependent: the position of a commitment and the resulting root depend on the order of all appends before it.

So proof verification can run in parallel off chain, but state application needs one agreed order. Splitting the tree per account would remove the conflict and also shrink the anonymity set to the account, which defeats the purpose. On Elysium the agreed order is the transaction order that Elysium produces.

## Options

### A. Apply each update as its own transaction

Every update is a transaction to the verifier contract. Simple and fully compatible with Elysium ordering. Cost: each proof is verified separately in HYPE gas, and contention on the tree root serializes updates inside a block.

### B. Batch updates, verify one aggregate proof

A batcher collects proofs, aggregates them and submits one transaction that appends all commitments and nullifiers in a canonical order. Lower gas per update, and the order inside the batch is deterministic. Cost: a batcher role, more latency while a batch fills, and a fallback for when the batcher is offline.

### C. Account-local fast path

Actions that touch only the owner's own account data do not need the shared tree. They could settle without cross-account ordering, as consistent broadcast does for owned objects in some other systems. Shielded transfers append to the shared tree, so this only applies to account-local actions, to be specified.

## Tradeoffs

| Property | A. Per update | B. Batched | C. Fast path |
| --- | --- | --- | --- |
| Finality | Elysium finality | Elysium finality after the batch | Elysium finality |
| Gas per update | Highest | Lowest | Low |
| Extra roles | None | Batcher | None |
| Fit for shared tree | Direct | Canonical order in batch | Does not apply |

## Shared-state ordering without leaking order flow

Private swaps ([05](../docs/05-private-swaps.md)) need an order that no operator can exploit. Two proven patterns.

- Encrypted submission with decryption after ordering is committed, so ordering cannot depend on content.
- Batch execution. Penumbra aggregates swap flow per block under encryption and decrypts only the batch total, so there is no per-trade ordering to exploit. This is the closest existing match to the goals here.

Both need a key arrangement, and whether Elysium can host it or the protocol must add one is open.

## Settlement checks

Settlement should leave a record that a door contract or a light client can check cheaply. The shape of that record belongs to Elysium and HyperEVM. The protocol only relies on it and should state exactly which fact it uses, for example that a state root is settled on HyperEVM.

## Recommendation (proposed, not final)

Start with option A, because it needs nothing beyond Elysium ordering. Keep the update format batch friendly so option B can be added when gas cost makes it worthwhile. Apply each batch in a canonical order. Use batch execution for swaps.

## Open questions

- Which account-local actions can use a no-ordering fast path.
- Who stores encrypted note payloads long term: Elysium, or storage nodes ([02](../docs/02-settlement-and-verification.md)).
- How a swap batch behaves if Elysium ordering changes while it is in flight.
- Maximum acceptable settlement latency for the first release, to be set by measurement, not by this note.

## References

Elysium and Kinetiq documentation. Baudet et al., FastPay. Penumbra protocol documentation (flow encryption and batch swaps).
