# 10 Connections

> Draft. Pre-launch, spec stage. Connections are designs. Nothing is deployed.

## In short

Murk Privacy lives on Elysium. HyperEVM and Hyperliquid connect to it through private doors that Elysium settles, plus a liquidity network for fast transfers. Monero connects through native atomic swaps. Murk Privacy is not itself a bridge. These connections are its doors.

## The doors

| Network | Asset | Mechanism | Order |
| --- | --- | --- | --- |
| Elysium | HYPE and stablecoins | Home network, no door needed | Early |
| HyperEVM | HYPE first, more assets to be specified | Door contract settled by Elysium, plus liquidity network | Early |
| Hyperliquid | HYPE first, more assets to be specified | Door settled by Elysium, plus liquidity network | Early |
| Monero | XMR and HYPE | Atomic swap, see [11](11-connection-monero.md) | Later |

## Coming in

```mermaid
sequenceDiagram
    participant U as User
    participant X as Door contract
    participant E as Elysium
    participant A as Private account
    U->>X: Deposit (public, as today)
    E->>X: Settle the deposit
    E->>A: Credit a private note
```

## Going out

```mermaid
sequenceDiagram
    participant A as Private account
    participant E as Elysium
    participant X as Door contract
    participant U as Destination address
    A->>E: Update with proof, destination bound to the proof
    E->>E: Verify, settle
    E->>X: Settled withdrawal
    X->>U: Funds released
```

Only the first and last steps touch public networks. Between them the movement is private.

## Fast transfers: the liquidity network

Waiting for a standard withdrawal can be slow. A liquidity network of independent providers fronts funds on the destination network immediately and is repaid after the settled message arrives. The recipient and amount are bound to the user's proof, so a provider can refuse or be slow but cannot redirect funds. The slower standard path is always the fallback. Providers earn a fee ([12](12-fees.md)).

## HyperEVM

HyperEVM is where Elysium settles, and it is also a door. HYPE first. More assets are planned later, and arrive as private assets ([06](06-private-assets.md)). Which assets and in what order is to be specified.

## Hyperliquid

Hyperliquid connects like HyperEVM, through a door that Elysium settles. HYPE first. Extra assets need asset-specific rules, so they follow once private assets exist.

## Technical details

- **Verification.** Door contracts release funds only for withdrawals that Elysium has settled. How events on the connected side are proven (light clients, attestations, or other) is to be specified per network.
- **Contract limits.** Per-period limits on door contracts reduce the impact of a bug ([09](09-security-and-trust.md)).
- **Binding.** The destination and fee of every exit are bound to the proof.
- **Assets.** Each external asset maps to an asset identifier on Murk Privacy ([03](03-accounts-and-private-transfers.md)).

## Reference model

The canonical path, the HyperCore spot transfer leg, shield-on-arrival routes and the relayer fast path are modeled in [elysium-connections-model](https://github.com/MurkPrivacy/elysium-connections-model), a research model with tests. It is not a working bridge, and every delay, fee and limit in it is a placeholder.

## Open questions

- Event proofs per connected network.
- Limits, delays and monitoring on door contracts.
- Liquidity network rules: collateral, selection, fee setting.
- Which assets beyond HYPE and in what order.
- What happens to funds held in door contracts if Elysium halts for a long time.
