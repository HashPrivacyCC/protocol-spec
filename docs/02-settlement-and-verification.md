# 02 Settlement and verification

> Draft. Pre-launch, spec stage. Roles and penalties below are design proposals. Nothing is decided.

## In short

Murk Privacy does not have its own validators. Its contracts on Elysium verify proofs, and Elysium orders the updates and settles them to HyperEVM. Security comes from Elysium settlement and from the proof system. Operators who offer a service, such as fronting funds, put a bond at risk in HYPE. No new token is involved.

## Why no validator set of its own

A separate validator set would need its own stake, its own consensus and its own trust assumptions. Building on Elysium keeps the security story short: a valid proof is accepted by a contract, and Elysium settles the result. Fees are paid in HYPE, the gas asset of Elysium, so users do not need a second asset.

## Roles

| Role | Job | Status |
| --- | --- | --- |
| Elysium | Order transactions, run the Murk Privacy contracts, settle to HyperEVM | Provided by Elysium |
| Door verifier | Check events on a connected network and report them to the door contracts | To be specified |
| Storage node | Keep data available for wallets to scan and recover notes | To be specified |
| Liquidity provider | Front funds on destination networks for fast transfers, repaid later | Design |
| Publisher | Publish an association set root, see [03](03-accounts-and-private-transfers.md) | Proposed, see MIP-6 |

Liquidity providers and publishers are independent actors, see [10](10-connections.md).

## Bonds and penalties (design)

Operators who offer a service can post a bond in HYPE, which can be reduced for provable faults:

- **Invalid door report.** Reporting an event that does not match the source network.
- **Failed fast transfer.** A liquidity provider that fronts funds and then does not claim repayment honestly.
- **Equivocation.** Signing two conflicting statements where a role requires one.

Penalties never reveal user data, because operators never hold it. Whether bonds are needed at all for each role is an open question.

## Settlement path

```mermaid
flowchart LR
    A["Wallet submits update and proof"] --> B["Contract verifies"]
    B --> C["Elysium orders"]
    C --> D["Elysium settles to HyperEVM"]
    D --> E["Final"]
```

If the proof is invalid, the contract rejects the update and nothing changes.

## Technical details

- **Verification.** The proof verifier is a contract on Elysium. Its gas cost is paid in HYPE ([12](12-fees.md)).
- **Keys.** Operators use separate keys for signing and for withdrawing a bond.
- **Rewards.** Operators are paid from fees for their service ([12](12-fees.md)). No token is issued.
- **Accountability.** Signed operator messages must be verifiable by anyone, so evidence of a fault can be submitted by third parties.

## Open questions

- Which roles need a bond, and the form and size of each bond.
- Exact penalty amounts and the process for disputing a penalty.
- Whether door verifiers are separate from liquidity providers.
- How Murk Privacy contracts are upgraded and who can pause them.
- What happens to funds in the doors if Elysium halts for a long time.
