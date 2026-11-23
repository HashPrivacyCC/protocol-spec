# 00 Overview

> Draft. Pre-launch, spec stage. Everything here is a design and may change. Nothing is deployed or audited.

## In short

Murk Privacy is the privacy layer of Elysium, the Kinetiq L2 for the Hyperliquid ecosystem. It is a protocol on Elysium where accounts, payments, swaps, assets and apps are private by default. Elysium settles to HyperEVM and uses HYPE for gas. Murk Privacy connects to HyperEVM, Hyperliquid and Monero. You go in public, and you come out private.

![Layered diagram of Murk Privacy, the privacy layer of Elysium](../diagrams/hub.svg)

## The problem

- Public chains publish everything. Every balance, salary, trade and counterparty is visible forever.
- That blocks real finance. Businesses cannot pay suppliers in public, traders get front-run and copied, and people get tracked.
- Privacy today is bolted on: mixers, isolated privacy coins and separate apps. Monero is private but cut off from the Hyperliquid world.

## The idea

Make privacy a property of the protocol instead of an add-on. Murk Privacy is a protocol whose contracts on Elysium verify proofs, so every account is a shielded account by default. It does not run a separate network or a validator set of its own. Elysium orders and settles its updates, and Elysium settles to HyperEVM.

## The whole system on one page

```mermaid
flowchart LR
    EL(("Murk Privacy<br/>on Elysium")) <--> HE["HyperEVM"]
    EL <--> HL["Hyperliquid"]
    EL <--> XMR["Monero"]
    HE --- SET["Elysium settles<br/>to HyperEVM"]
```

1. **Private accounts.** Balances and history are hidden by default. One account holds any connected asset.
2. **Private payments.** Private transfers of HYPE and stablecoins, payment links, batch payouts and merchant checkout. See [04](04-private-payments.md).
3. **Private swaps.** A native exchange layer where trades, sizes and wallets are not visible. See [05](05-private-swaps.md).
4. **Private assets.** Issue and hold tokenized assets with private balances. See [06](06-private-assets.md).
5. **Private apps.** Contracts whose inputs and state stay hidden. See [07](07-private-apps.md).
6. **Proofs, not exposure.** View keys and credentials for audits and taxes. See [08](08-proofs-and-view-keys.md).
7. **Connected.** HyperEVM and Hyperliquid through private doors, Monero through atomic swaps. See [10](10-connections.md) and [11](11-connection-monero.md).

Murk Privacy is not a bridge. It is a protocol with its own accounts and private execution. The connections to other networks are doors into and out of it.

## Who it is for

- **People:** stop being tracked; pay and hold privately.
- **Traders:** trade without being front-run or copied.
- **Businesses and fintechs:** pay suppliers and staff, run treasury and accept payments without publishing finances, while staying provable to auditors.
- **Builders:** build private apps without inventing cryptography.
- **Monero holders:** reach the Hyperliquid world without an exchange.

## What this spec does not claim

No performance figures, no fee amounts, no dates. Technical claims are designs until built and audited. Fees are paid in HYPE, the gas asset of Elysium. There is no native token and no tokenomics.

## Technical details

- Protocol design: [01](01-architecture.md).
- Settlement and verification on Elysium: [02](02-settlement-and-verification.md).
- Privacy primitives: [03](03-accounts-and-private-transfers.md).
- Trust assumptions: [09](09-security-and-trust.md).

## Open questions

- Which parts of the system are in the first public test network and which wait for later phases, see [13](13-roadmap.md).
- How the private modules (payments, swaps, assets, apps) share one proof system.
