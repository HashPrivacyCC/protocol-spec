# 13 Roadmap

> Draft. Pre-launch, spec stage. Phases are ordered, not dated. Scope can move between phases.

## In short

Murk Privacy is at phase 0. The work moves from spec, to private accounts and payments on Elysium, to swaps and doors, to audits, to mainnet, and then to the later connections and modules. No dates are given because dates would be guesses.

## Phases

```mermaid
flowchart LR
    P0["0 Spec, website, community"] --> P1["1 Accounts and payments"]
    P1 --> P2["2 Swaps and doors"]
    P2 --> P3["3 Audits"]
    P3 --> P4["4 Mainnet"]
    P4 --> P5["5 More doors, more assets"]
```

| Phase | Contents |
| --- | --- |
| 0. Spec, website, community | This specification, the website and open discussion. Now. |
| 1. Private accounts and payments | Shielded accounts and private transfers, live on Elysium. |
| 2. Private swaps and doors | Private swaps, the HyperEVM and Hyperliquid doors, SDK preview. |
| 3. Audits | Independent review of the proof system and the contracts. |
| 4. Mainnet | Accounts, payments, swaps, and the HyperEVM and Hyperliquid doors. |
| 5. More doors, more assets | Monero swaps, private assets and private apps. |

## Reading the roadmap honestly

Phases do not start until the previous one is in good shape. Audits come before mainnet. Early mainnet will have limits, and the anonymity set will be small at first ([09](09-security-and-trust.md)).

Design changes that are proposed along the way are tracked as [MIPs](https://github.com/MurkPrivacy/mips). A Draft MIP is not on the roadmap until it is accepted, and acceptance does not set a date.

## Technical details

Each phase maps to documents in this spec: accounts and payments ([03](03-accounts-and-private-transfers.md), [04](04-private-payments.md)), swaps ([05](05-private-swaps.md)), connections ([10](10-connections.md), [11](11-connection-monero.md)), assets and apps ([06](06-private-assets.md), [07](07-private-apps.md)).

## Open questions

- Exact scope of the first Elysium release and what makes a phase complete.
- How the Murk Privacy contracts are deployed and upgraded on Elysium.
- Whether any module moves earlier or later based on audit findings.
