# 12 Fees

> Draft. Pre-launch, spec stage. No fee values are set. This document describes what fees exist, not how large they are.

## In short

Fees on Murk Privacy are paid in HYPE, the gas asset of Elysium. There is no native token and no tokenomics. Fees pay for the work the protocol does: executing updates, verifying proofs, keeping data available and operating connections.

## Fee components

| Component | Pays for | Goes to |
| --- | --- | --- |
| Execution | Applying an update to state | Elysium, as gas |
| Proof verification | Checking the zero-knowledge proof in a contract | Elysium, as gas |
| Data availability | Keeping encrypted payloads available for recipients | Elysium or storage nodes, to be specified |
| Connection | Settling events and releasing funds on connected networks, including their own network costs | Door verifiers, and the connected network |
| Fast transfer | Fronting funds on a destination network | Liquidity provider |
| Swap | Matching and counterparty service for swaps ([05](05-private-swaps.md), [11](11-connection-monero.md)) | Matching participants, to be specified |

## How a user sees fees

One total, shown in HYPE before signing. The wallet breaks it down on request. The fee is bound to the user's proof so nobody can raise it afterwards.

## Fee market

How fees are priced, whether they vary with load, and how users pay without linking their account to a public fee payer are to be specified.

```mermaid
flowchart LR
    U["User update"] --> F["Fee in HYPE"]
    F --> V["Elysium gas"]
    F --> L["Liquidity providers (fast transfers)"]
    F --> C["Connected network costs"]
```

### Shielded fee payment (proposed)

[MIP-4](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0004.md) proposes that each update pays its fee in HYPE from the sender's shielded balance, inside the same proof, with the fee set by the update's shape class and the current epoch. There would be no public fee payer and no tip. This is a Draft proposal, not part of the design yet. The options it chose between are in [research note 07](../research/07-fees-and-fee-privacy.md).

## No token

Operators are paid from fees, in HYPE. No new token is needed to use or build on Murk Privacy.

## Technical details

- **Fee binding.** The fee field is part of the proof's public inputs ([03](03-accounts-and-private-transfers.md)).
- **Fee privacy.** Fees should not reveal amounts or parties. Paying from a private account is the default design.
- **Rewards.** Operator rewards come from collected fees ([02](02-settlement-and-verification.md)).

## Open questions

- Pricing model for each component.
- Private fee payment without a public payer, as proposed in [MIP-4](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0004.md).
- Subsidies or sponsored fees for apps and merchants.
- How data availability costs are measured and charged.
