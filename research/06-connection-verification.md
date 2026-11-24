# 06 Connection verification

> Draft research note. Pre-launch, spec stage. The recommendation is proposed, not final. Addresses [issue 6](https://github.com/MurkPrivacy/protocol-spec/issues/6).

## In short

HyperEVM and Hyperliquid connect to Murk Privacy through door contracts that release funds when Elysium has settled a valid withdrawal. The protocol must be sure a deposit really happened before crediting it, and a door contract must be sure a release was really settled. This note compares ways to prove events, states what each one trusts, analyses the main failures, and proposes safety limits.

## Context

[10](../docs/10-connections.md) lists the mechanism as "to be specified per network". The security of a door is the weakest of three parts: how Elysium learns about the other network, how the other network learns about Elysium, and what happens when either side stops working. The history of cross-network bridges is mostly a history of failures in exactly these parts. Ronin lost funds in 2022 when attackers obtained a majority of its validator keys. Nomad lost funds the same year after an initialization mistake made unproven messages look valid. Neither was a cryptography break, so limits matter as much as proofs.

Elysium settles to HyperEVM, so for HyperEVM the settlement itself is the strongest available evidence. Hyperliquid is a separate environment with its own interface to HyperEVM, and its door depends on what that interface can prove. Monero has no contracts and is covered by [11](../docs/11-connection-monero.md).

## Direction 1: connected network to Murk Privacy (deposits)

### Option A. Door verifiers watch and report

Independent door verifiers run their own nodes for the connected network and report a deposit once it is deep enough. Simple and cheap. Trust: a threshold of verifiers is honest and its nodes are not fed false data. It is only as strong as the bonds behind the reports ([01](01-operator-bonds-and-faults.md)).

### Option B. Verify against settlement

For HyperEVM, a deposit into the door contract is part of the settled state that Elysium settles to. A proof of the deposit against that state needs no verifier trust beyond Elysium and HyperEVM themselves. What exactly can be proven, and how cheaply on Elysium, is to be specified and depends on the settlement design.

### Option C. Zero-knowledge light client

A proof of the source network's consensus is verified on Elysium, so no verifier is trusted for that step. Strongest assumptions, highest engineering and proving cost. An upgrade, not a launch dependency.

## Direction 2: Murk Privacy to the connected network (releases)

The door contract releases funds only for a withdrawal that Elysium has settled, and the message binds the recipient, amount, asset and a unique nonce. Replay protection through the nonce is the exact place Nomad-style mistakes happen, so the contract should be minimal, with no upgrade path that skips the delay below.

## Failure analysis

| Failure | What happens | Mitigation |
| --- | --- | --- |
| Dishonest verifier majority | Reports a false deposit | Bonds larger than the exposure, inflow caps, delays, monitoring |
| Reorg on the connected network | Deposit credited then reversed | Credit at a safe point only; fast path covered by liquidity providers |
| Elysium halts | Funds stuck in doors | Escape path, below |
| Contract bug | Funds drained | Audits, staged rollout, hard caps, no instant upgrades |
| Wrong settlement fact used | A release is approved for unsettled state | Door checks one explicit settled root |

## Safety limits (proposed)

- A per-period outflow cap per asset on each door, enforced in the contract, so a compromise loses at most one period's cap.
- A delay on large releases during which a guardian set can pause. The guardian can only pause, never release, and its power expires.
- Caps that start low and rise only as the audit history supports it.

## Halt and escape

If Elysium stops settling for a long time, the door should let users exit without it. Rollup designs with forced exits, and validium designs with a freeze plus escape hatch, show the pattern. Here the protocol would checkpoint the shielded state root to the door, and a user could prove ownership of a note against the last checkpoint and burn its nullifier on the door. This depends on users being able to rebuild their Merkle path, which is a data availability requirement, tied to [note 02](02-ordering-and-finality.md). The timeout length is to be specified.

## Liquidity network rules

The provider fronts funds on the destination, bound to the user's proof so the destination and amount cannot change. Relayer and intent systems, and the cross-chain intents standard ERC-7683, show the pattern: fill first, repay after the settled message. Open design points are provider collateral against a fill that is never repaid, whether the fee is set by auction or by schedule, and a cap on how much unrepaid exposure one provider can hold.

## Recommendation (proposed, not final)

Launch the HyperEVM door with option B if settlement proofs prove practical, and with option A, limits above and safe-point data only, if not. Open the Hyperliquid door after it, with HYPE first. Treat zero-knowledge light clients as an upgrade path. Add further assets only after their issuer controls (freezes, allow lists) are mapped, since those controls can stop a release the contract believes is valid. First assets: HYPE, then major stablecoins, whose issuers can freeze balances, which is a risk to document.

## Open questions

- Which settled fact each door checks, and the delay this adds for users without the liquidity network.
- Guardian composition and expiry.
- Checkpoint frequency for the escape path and its data availability cost.
- Provider collateral sizing.
- How a reorg deeper than the confirmation rule is handled after funds were credited.

## References

Public post-mortems of the 2022 Ronin and Nomad incidents. Elysium and Kinetiq documentation. Hyperliquid documentation. ERC-7683.
