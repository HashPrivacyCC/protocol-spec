# Glossary

> Draft. Pre-launch, spec stage.

## In short

Plain definitions of terms used in the spec, in alphabetical order.

## Terms

**Account chain.** The ordered sequence of updates belonging to one account. Separate accounts have separate chains, so unrelated updates settle in parallel. See [01](01-architecture.md).

**Adaptor secret.** A hidden value that is revealed when one party completes a claim. In a Monero swap, revealing it on the HYPE side lets the other party take the XMR.

**Anonymity set.** The group of users among whom you are hidden. Larger is better.

**Asset identifier.** The value inside a note that says which asset it holds. Each external asset maps to one asset identifier on Murk Privacy. See [03](03-accounts-and-private-transfers.md) and [10](10-connections.md).

**Association root.** The Merkle root of an association set. The network accepts a root for a bounded window. Proposed, not decided.

**Association set.** A public list of deposits that a publisher vouches for, committed to as a Merkle root. A withdrawal may prove its deposit is in a set without revealing which one. Optional, proposed in [MIP-6](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0006.md). See [research note 08](../research/08-association-sets.md).

**Atomic swap.** An exchange of two assets where either both transfers complete or neither party can lose funds to the other, without a trusted third party.

**Batch payout.** One update that pays many recipients, for example payroll or a supplier run. Recipients do not see each other. See [04](04-private-payments.md).

**Bond.** HYPE that an operator, such as a liquidity provider, puts at risk so that a provable fault costs money. See [02](02-settlement-and-verification.md).

**Commitment.** A public fingerprint of a note that hides its contents.

**Connection.** A door between Murk Privacy and another network: HyperEVM, Hyperliquid or Monero. See [10](10-connections.md).

**Connection contract.** A door contract on HyperEVM or Hyperliquid that holds funds for a connection and releases them when Elysium has settled a matching withdrawal. See [10](10-connections.md).

**Connection verifier.** A role that checks events on connected networks and reports them to the door contracts. See [02](02-settlement-and-verification.md).

**Corridor.** In the proposal for HYPE and Monero swaps, one network that can host the HYPE side, read as a direct swap route: Elysium or HyperEVM. A corridor holds the whole swap on its own network and never routes through another one. Proposed, not decided. See [11](11-connection-monero.md).

**Counterparty.** The other party in a swap.

**Credential.** A signed statement from an issuer about an account, used privately inside proofs to show one fact. See [08](08-proofs-and-view-keys.md).

**Data availability.** The guarantee that the data recipients need, such as encrypted note payloads, can be retrieved. To be specified.

**Deposit label.** A value derived from a deposit's commitment that identifies the deposit inside an association set without revealing its owner. Proposed in [MIP-6](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0006.md).

**Disclosure level.** How much a shared proof or view key reveals, from a single payment proof up to a range of incoming and outgoing history. See [08](08-proofs-and-view-keys.md).

**DLEQ proof.** A discrete-logarithm equality proof. Shows two public points on different curves come from the same secret scalar.

**Elysium.** The Kinetiq L2 for the Hyperliquid ecosystem. It is the home of Murk Privacy, settles to HyperEVM and uses HYPE for gas. See [01](01-architecture.md).

**Epoch.** A fixed span of Murk Privacy time used to scope view keys. Length to be specified. See [08](08-proofs-and-view-keys.md).

**Fee unit.** In the shielded fee payment proposal, the amount of HYPE published for each epoch, which a shape class weight multiplies to give an update's fee. Values are to be specified. See [12](12-fees.md).

**Finality.** The point at which an update can no longer be reversed. Murk Privacy targets fast, deterministic finality.

**Griefing.** Behavior that costs another party time or locked funds without the attacker gaining the funds.

**Murk Privacy.** The privacy layer of Elysium described in this spec: a protocol whose contracts on Elysium verify proofs, so accounts, payments, swaps, assets and apps are private by default.

**MIP.** A Murk Improvement Proposal, a short design document that proposes one change and records the objections. MIPs are proposals until they are Final. See the [mips repository](https://github.com/MurkPrivacy/mips).

**HYPE holder.** In a Monero swap, the party who locks HYPE on Elysium and wants XMR. See [11](11-connection-monero.md).

**HyperEVM.** The EVM environment of the Hyperliquid ecosystem. Elysium settles to it, and it is also a door into Murk Privacy. See [10](10-connections.md).

**Hyperliquid.** A network that connects to Murk Privacy through private doors that Elysium settles. HYPE first. See [10](10-connections.md).

**Issuer.** The party that signs a credential about an account. See [08](08-proofs-and-view-keys.md).

**Joint address.** The Monero address in a swap, controlled by a key split between two parties.

**Leaf.** An entry at the bottom of a Merkle tree. In the note tree, each leaf is a note commitment. See [03](03-accounts-and-private-transfers.md).

**Liquidity network.** A set of independent liquidity providers that front funds on destination networks for fast transfers.

**Liquidity provider.** An independent actor that fronts funds on a destination network and is repaid later.

**Memo.** A short private message attached to a payment, encrypted to the receiver only. See [04](04-private-payments.md).

**Merkle tree.** A tree of hashes that lets the network prove a commitment is included while storing only a short root.

**Metadata.** Information about a transaction other than its contents, such as timing, size and the network address it was sent from. Metadata can leak even when contents are hidden. See [14](14-threat-model.md).

**Monero.** A privacy-focused network with no smart contracts. It connects to Murk Privacy through atomic swaps instead of a connection contract. See [11](11-connection-monero.md).

**Note.** A private unit of value held by an account.

**Nullifier.** A one-time value published when a note is spent. Prevents double spends without revealing which note was spent.

**Nullifier key.** The secret used to compute nullifiers for an account's notes. Not derivable from a view key.

**Payment link.** A link that carries a payment request (asset, amount, memo). Whoever opens it pays to a fresh stealth address, so no account address is exposed in advance. See [04](04-private-payments.md).

**Private account.** An account whose balances and history are hidden by default.

**Prover.** The party that produces a zero-knowledge proof. Usually the user's wallet.

**Publisher.** In the association set proposal, a party that maintains an association set and submits its root. A set is a statement about the publisher's list, not about the funds. See [research note 08](../research/08-association-sets.md).

**Receiving key.** A long-lived public key a receiver publishes so senders can derive stealth addresses. See [03](03-accounts-and-private-transfers.md).

**Revocation.** Ending the usefulness of a view key or credential for future use. It cannot undo what was already seen.

**Shape class.** A coarse category of update, by its size and structure. In the proposed direction for private fees, the fee depends only on the shape class and the epoch, so the fee field reveals the shape class and nothing else. Proposed, not decided. See [research note 07](../research/07-fees-and-fee-privacy.md).

**Shielded.** Held privately on Murk Privacy. A shielded account and a private account are the same thing.

**Shielded state.** The set of commitments and nullifiers the contracts on Elysium maintain.

**Slashing.** Reducing a bond after a provable fault.

**Spending key.** The secret that authorizes spending notes. Never shared.

**Stealth address.** A one-time address derived for each payment so that payments to the same person are unlinkable.

**Storage node.** A role that keeps data available so wallets can scan for and recover notes. See [02](02-settlement-and-verification.md).

**Swap contract.** The contract on Murk Privacy that holds the HYPE side of a Monero swap. See [11](11-connection-monero.md).

**T0, T1.** The two swap deadlines, measured from the HYPE lock. `T0` is the deadline to signal ready, `T1` the deadline to claim. See [11](11-connection-monero.md).

**Trusted setup.** A one-time ceremony required by some proof systems. Whether Murk Privacy needs one is to be specified.

**Verifier.** The party that checks a proof or credential presentation, such as a bank, auditor or app.

**View key.** A read-only key, derived from the master secret, that lets a chosen person see a scoped part of your history. It cannot spend. See [08](08-proofs-and-view-keys.md).

**Watchtower.** An optional service that acts for an offline user, such as submitting a refund, without learning secrets. To be specified.

**XMR holder.** In a Monero swap, the party who locks XMR and wants HYPE on Elysium. See [11](11-connection-monero.md).

**Zero-knowledge proof.** A proof that a statement is true without revealing why or the underlying data.

## Technical details

Where a term has a precise draft definition, such as note, commitment and nullifier, see [03](03-accounts-and-private-transfers.md).

## Open questions

- Whether the spec should adopt standard external terminology for liquidity provider roles.
- Names for the two roles in a Monero swap that read well in wallets.
