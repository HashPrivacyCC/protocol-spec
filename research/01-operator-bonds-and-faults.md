# 01 Operator bonds and faults

> Draft research note. Pre-launch, spec stage. The recommendation is proposed, not final. Addresses [issue 1](https://github.com/MurkPrivacy/protocol-spec/issues/1).

## In short

Murk Privacy has no validator set of its own, so there is no protocol-wide stake. The open question is whether the operators who offer a service on top of it, such as liquidity providers and door verifiers, should post a bond, where that bond sits and what can take it. This note compares three designs: no bond, a HYPE bond in a dedicated contract on Elysium, and a shared insurance pool. It proposes a per-role bond contract that is optional at first.

## Context

[02](../docs/02-settlement-and-verification.md) lists the roles around the protocol and the faults that could cost an operator its bond: an invalid door report, a failed fast transfer and equivocation. Two facts shape the choice.

- The protocol itself is secured by Elysium settlement and by the proof system. A bond cannot fix a proof system bug, so it is not a substitute for audits.
- Fast transfers ([10](../docs/10-connections.md)) put an operator's own funds at risk, and door reports feed the release of funds. A bond is the natural deterrent for both, sized below what the role could steal or lose for users.

## Options

### A. No bond

Operators are trusted by reputation and by the fallback path. A liquidity provider that misbehaves only loses its own fronted funds, and the standard path always works.

- Simplest, and no capital is locked.
- Does not cover door verifiers, whose false report could release funds. It is only acceptable for a role with no power to release anything.

### B. HYPE bond in a dedicated contract on Elysium

Each role has a bond contract on Elysium that accepts HYPE deposits. Evidence of a fault is submitted to the same contract and can be submitted by anyone.

- One contract and one set of rules, with no dependency on another protocol's operators or slashing policy.
- Gas and bonds use the same asset, so operators hold one asset.
- Capital is locked for the full duration of the role, which raises the cost of being an operator.

### C. Shared insurance pool

Operators pay into a pool that compensates users after a proven fault, instead of each posting its own bond.

- Lower capital per operator.
- Needs a rule for who can claim and how fast. That rule creates a trusted party, so its shape matters.

## Tradeoffs

| Property | A. No bond | B. Dedicated bond | C. Shared pool |
| --- | --- | --- | --- |
| Capital cost to operator | None | Highest | Lower |
| Covers door reports | No | Yes | Yes |
| Dependencies | None | One contract | Pool contract and claim rules |
| Complexity | Lowest | Low | Medium |

## Faults: proposed split

Only faults that anyone can verify from signed data should cost a bond.

- **Invalid door report.** Signing a message that contradicts the source network, for example a deposit that did not happen. Objective if the contract can check the claim against a source network proof. See [06](06-connection-verification.md).
- **Equivocation.** Two conflicting signed statements for the same event. Objective, evidence is two signatures.
- **Failed fast transfer.** Objective when the destination transfer and the standard path can both be checked on chain.
- **Downtime.** Not objective in the same way. Proposed: lose the right to serve, no bond loss.

Evidence should be submittable by anyone, with a bounty paid from the penalty.

## Recommendation (proposed, not final)

Start with option B for roles that can influence a release of funds, and allow option A for roles that cannot. Size each bond from what that role can affect, not from a protocol-wide number. Keep the bond contract an interface so a shared pool can be added later.

## Open questions

- Minimum bond per role and the cap on any one operator.
- Whether a penalty can be disputed, by whom, and for how long.
- What share of a penalty is burned, paid to the reporter, or returned to affected users.
- How an operator exits when Elysium is halted.

## References

Elysium and Kinetiq documentation. Optimism and Arbitrum documentation on bonds in fault proof systems. Cosmos SDK slashing module documentation.
