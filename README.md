# StellarEscrow

> Trustless, milestone-based escrow & freelance payment platform built on Stellar/Soroban.

---

## The Problem

Freelancers and clients doing cross-border work face a broken payment system:

- **Traditional escrow services** (Escrow.com) hold funds for weeks, require invasive verification, and have near-zero complaint resolution rates
- **Centralized platforms** (Upwork, Fiverr) extract 10–20% in combined fees, lock your reputation to their ecosystem, and run dispute resolution that consistently favors one side
- **Blockchain alternatives** mostly failed — Ethereum gas fees ($5–50 per transaction) made small freelance payments impractical, and poor UX killed adoption before it started

There is **no escrow service on Stellar** — a network purpose-built for fast, cheap, cross-border payments.

## The Solution

StellarEscrow uses Soroban smart contracts to enable trustless, milestone-based payments between freelancers and clients anywhere in the world.

**How it works:**

1. **Client creates an escrow** — defines milestones with amounts, sets a deadline, designates an arbiter
2. **Funds are locked on-chain** — the smart contract holds the tokens; neither party can walk away unfairly
3. **Freelancer delivers work** — client reviews and approves milestones one by one
4. **Funds release automatically** — approved milestone payments reach the freelancer in ~5 seconds
5. **Disputes go to a neutral arbiter** — not a platform employee with quotas to meet

Everything is transparent, verifiable, and on-chain.

### Why Stellar?

| | Traditional Escrow | Upwork/Fiverr | Ethereum dApps | **StellarEscrow** |
|---|---|---|---|---|
| **Fees** | 1–3.25% + wire fees | 10–20% combined | 1–3% + $5–50 gas | **1–3%** |
| **Settlement** | Days to weeks | 5–14 days | Minutes (expensive) | **~5 seconds** |
| **Transaction cost** | $25–50 wire fee | Built into platform fee | $5–50 gas | **~$0.00001** |
| **Transparency** | Opaque process | Platform-controlled | On-chain | **Fully on-chain** |
| **Reputation** | None | Locked to platform | Varies | **Portable, on-chain** |
| **Dispute resolution** | Slow, bureaucratic | Biased toward buyers | Varies | **Neutral arbiter** |

Stellar gives us sub-cent transaction fees, 5-second finality, and a network designed for cross-border value transfer — exactly what freelance escrow needs.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Smart Contracts** | Rust, Soroban SDK |
| **Frontend** | Next.js 14 (App Router), TypeScript, TailwindCSS |
| **Wallet Integration** | StellarWalletsKit (Freighter, xBull, Albedo, LOBSTR) |
| **Backend** | Node.js, Express |
| **Database** | PostgreSQL |
| **Testing** | Soroban test framework, Vitest |
| **CI/CD** | GitHub Actions |
| **Deployment** | Vercel (frontend), Stellar Testnet → Mainnet |

## Project Structure

```
stellarescrow/
├── contracts/       # Soroban smart contracts (Rust)
├── frontend/        # Next.js web application
├── backend/         # Express API for off-chain data
├── docs/            # Architecture, guides, and security docs
├── scripts/         # Deployment and utility scripts
└── .github/         # CI/CD pipeline
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18+
- [Rust](https://rustup.rs/) and Cargo
- [Soroban CLI](https://soroban.stellar.org/docs/getting-started/setup)
- [Freighter Wallet](https://freighter.app/) browser extension

### Setup

```bash
git clone https://github.com/YOUR_USERNAME/stellarescrow.git
cd stellarescrow/frontend
npm install
cp .env.example .env.local
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Roadmap

- [x] Project architecture and scaffolding
- [ ] Wallet integration and XLM transactions
- [ ] Escrow smart contract (create, fund, release, dispute)
- [ ] Custom governance token (SCRW) and inter-contract calls
- [ ] User profiles, reputation system, and real user testing
- [ ] Production hardening, metrics, and mainnet preparation

## License

MIT — see [LICENSE](LICENSE)

---

Built on [Stellar](https://stellar.org) · Powered by [Soroban](https://soroban.stellar.org)
