# FAQ

> Draft. Pre-launch, spec stage. Answers describe the current design and may change.

## In short

Short answers to common questions. Each links to the document that explains it fully.

## Questions

**Is Murk Privacy live?**
No. It is pre-launch and at the spec stage. Nothing is deployed or audited. See [Roadmap](13-roadmap.md).

**What does it do in one sentence?**
It is the privacy layer of Elysium, the Kinetiq L2 for the Hyperliquid ecosystem: accounts, payments, swaps, assets and apps are private by default, settle in moments, and connect to HyperEVM, Hyperliquid and Monero. See [Overview](00-overview.md).

**What is Elysium?**
Elysium is the Kinetiq L2 for the Hyperliquid ecosystem. It settles to HyperEVM and uses HYPE for gas. Murk Privacy is a protocol whose contracts on Elysium verify proofs. It has no validator set of its own. See [Architecture](01-architecture.md).

**Is Murk Privacy a bridge?**
No. It is a protocol with its own accounts and private execution on Elysium. Its connections to other networks are door contracts and swaps, but the protocol itself is not a bridge. See [Connections](10-connections.md).

**Who secures it?**
Elysium orders and settles updates, and settles to HyperEVM, and the proof system protects contents. You rely on Elysium and on audited contracts. See [Settlement and verification](02-settlement-and-verification.md) and [Security and trust](09-security-and-trust.md).

**Is it anonymous?**
It is designed to be private, not magically anonymous. Privacy depends on how many people use it and on how you behave. See [Security and trust](09-security-and-trust.md).

**What do I pay fees in?**
HYPE, for everything. See [Fees](12-fees.md).

**Is there a token?**
No. Murk Privacy has no native token and no tokenomics. Fees are paid in HYPE.

**Which assets are supported?**
HYPE first, through the HyperEVM and Hyperliquid doors. Other assets are to be specified. See [Connections](10-connections.md).

**How fast are transfers?**
The design target is fast deterministic finality, so private payments settle in moments. No figures are promised. Moving in and out depends on the connected network, and the liquidity network speeds up exits. See [01](01-architecture.md) and [10](10-connections.md).

**Can a liquidity provider steal my funds?**
By design, no. A provider can refuse or be slow, but the recipient and amount are bound to your proof. This is a design claim, not an audited fact. See [10](10-connections.md).

**Do I trust a custodian for Monero swaps?**
No. The swap uses adaptor signatures and timeouts. You do need to stay reachable within the deadlines. See [11](11-connection-monero.md).

**Does a Monero swap ever pass through another network?**
Not in the proposed design. A swap is a direct corridor on one network, in the proposed order Elysium, HyperEVM. There is no bridging step inside a swap, and its deadlines are never added up over two networks. This is a proposal, not a decision, and no corridor has a date. See [11](11-connection-monero.md) and [MIP-5](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0005.md).

**What happens if I go offline during a swap?**
Depending on when, you may need to come back to refund or sweep. Funds are not meant to be stolen, but they can be frozen for a time. The failure matrix lists each case. See [11](11-connection-monero.md).

**Can I prove my history to an accountant?**
Yes, with a view key. You choose the scope and can revoke it. Revocation stops future visibility, and data already viewed cannot be unseen. You can also prove single facts with credentials. See [08](08-proofs-and-view-keys.md).

**Can I show my funds did not come from a bad source without revealing my history?**
Possibly, in future. [MIP-6](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0006.md) proposes optional association sets: a withdrawal could prove its deposit is on a public list someone vouches for, without saying which entry. It is a Draft proposal, not part of the design. See [research note 08](../research/08-association-sets.md).

**If association sets are adopted, can I still withdraw without a proof?**
Yes, in the proposal. A withdrawal without an association proof stays valid, so any valid note can still leave. Attaching a proof is the user's choice, and a proof reveals which set was chosen. This is a Draft proposal, not part of the design. See [MIP-6](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0006.md) and [research note 08](../research/08-association-sets.md).

**How are changes to the design decided?**
Changes are proposed as MIPs, short documents in a public repository that describe one change and record the objections. A Draft MIP is a proposal and not a decision. See the [mips repository](https://github.com/MurkPrivacy/mips).

**Who can see what?**
It depends on who is watching. An observer of public networks sees deposits and withdrawals at the edges, not transfers inside Murk Privacy. Elysium sees when updates arrive, not their contents. The threat model lists each case, including the ones where the guarantee breaks. See [Threat model](14-threat-model.md).

**What if Elysium fails?**
Privacy of contents does not depend on Elysium, but safety and liveness do. A failure could reorder or censor updates, delay settlement or halt. The design limits the damage on the doors with caps, delays and monitoring, and recovery after such a fault is still to be specified. See [Threat model](14-threat-model.md) and [Security and trust](09-security-and-trust.md).

**Can anyone see who paid the fee on a private transfer?**
Not in the proposed design. The fee would be paid from the sender's shielded balance inside the same proof, so there is no public fee payer, and the fee would reveal only a coarse shape class. This is a Draft proposal, not a decision. See [12](12-fees.md) and [MIP-4](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0004.md).

**What is a view key, and can it spend?**
A view key is a read-only key that lets a chosen person see a scoped part of your history. It cannot spend, move or change anything. You can stop using one by rotating the keys it was derived from. See [08](08-proofs-and-view-keys.md) and [MIP-2](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0002.md).

**What is an anonymity set?**
The group of accounts or deposits you could plausibly be among. The larger it is, the less an observer learns from any single action. Early on it is small, which is one of the risks listed in [09](09-security-and-trust.md).

**How is this different from a mixer?**
A mixer is a tool you opt into, and it mixes only the deposits that other people put into it. Here privacy is a property of the protocol, so every account is shielded by default and the anonymity set is everyone using it. Scoped disclosure through view keys is built in, which a mixer does not offer. See [03](03-accounts-and-private-transfers.md) and [08](08-proofs-and-view-keys.md).

**What is a shape class?**
A coarse bucket for the size and kind of a transaction. Padding a transaction up to its class means an observer learns only the class and not the exact size. See [14](14-threat-model.md) and [MIP-4](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0004.md).

**Is this for hiding illegal activity?**
No. The goal is ordinary financial privacy with the option of scoped disclosure. Private, not shady.

**Can I build on it?**
Private apps and an SDK are planned. The SDK shown in the spec is a preview and may change. See [07](07-private-apps.md).

**What are the main risks?**
Unaudited software, a small early anonymity set, door operator collusion, or Elysium downtime, proof system bugs, liquidity provider and swap liveness, and metadata leaks from careless use. See [09](09-security-and-trust.md).

**How can I help?**
Read the spec and open an issue. See the repository [CONTRIBUTING](../CONTRIBUTING.md). Report vulnerabilities privately through [SECURITY](../SECURITY.md).

## Technical details

For definitions of terms used here, see the [glossary](glossary.md).

## Open questions

- Which questions users ask most once the testnet exists, so this page can answer them.
- Whether the threat model in [14](14-threat-model.md) needs a shorter version for readers who are not technical.
