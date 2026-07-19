# OrderEscrow — B2B purchase-order escrow with dynamic discounting

A small, self-contained dApp on **Arc Testnet** (Circle's stablecoin-native L1).
A buyer locks the purchase-order amount in USDC at order time; the supplier
ships against secured funds; the buyer releases on delivery. If the buyer
confirms **before the early-pay window closes**, the supplier is paid
`amount − discount` immediately and the discount flows back to the buyer —
dynamic discounting, a real supply-chain-finance mechanism, priced on-chain.

Background: I work in manufacturing BI (ERP + SQL + Power BI). This is the
payment problem I see between buyers and suppliers every week, reduced to
~250 lines of Solidity.

## Lifecycle

```
                 markShipped (supplier)
   FUNDED ─────────────────────────────▶ SHIPPED
     │  │                                   │
     │  │        confirmAndRelease (buyer)  │
     │  └───────────────┬───────────────────┘
     │                  ▼
     │              SETTLED   (early confirm ⇒ supplier gets amount − discount,
     │                         discount rebated to buyer)
     │
     ├── reclaimExpired (buyer, after shipDeadline) ──▶ RECLAIMED
     └── cancelOrder    (supplier, before shipping) ──▶ CANCELLED
```

## Deployed

| | |
|---|---|
| Network | Arc Testnet — chain ID `5042002`, gas & settlement in USDC |
| Contract | [`0xE38eafBC30eFBE7C0b67341ce1ce8E4d2699434a`](https://testnet.arcscan.app/address/0xE38eafBC30eFBE7C0b67341ce1ce8E4d2699434a) |
| Settlement token | Official USDC ERC-20 interface `0x3600000000000000000000000000000000000000` (6 decimals) |
| RPC | `https://rpc.testnet.arc.network` |
| Faucet | https://faucet.circle.com |

## Repo

- `OrderEscrow.sol` — the contract. No owner, no admin keys, no upgradeability:
  escrowed funds can only move along the four defined paths. Custom errors,
  NatSpec, checks-effects-interactions, reentrancy guard. Deliberately no
  payable functions — Arc's *native* gas USDC uses 18 decimals while the ERC-20
  interface uses 6, so all value movement goes through the ERC-20 interface
  only, per Circle's docs.
- `index.html` — zero-build frontend (ethers v6 via CDN). Connects a wallet,
  auto-adds/switches to Arc Testnet, handles the approve → create flow, and
  renders both ledgers (as buyer / as supplier) with contextual actions.

## Run it

1. Deploy `OrderEscrow.sol` (Remix works fine), constructor arg =
   `0x3600000000000000000000000000000000000000`.
2. Paste the deployed address into `CONFIG.CONTRACT_ADDRESS` in `index.html`.
3. Open `index.html` locally, or host it anywhere static (this instance runs
   on Cloudflare Pages).

## Status & caveats

Testnet project, unaudited. Do not use with real funds without an audit.
Ideas queued for v2: partial shipments, Foundry test suite, ERC-8183 alignment.

MIT
