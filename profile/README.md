<div align="center">

<img src="https://raw.githubusercontent.com/nanuqfi/nanuqfi/main/assets/logo.png" alt="NanuqFi" width="80" />

# NanuqFi

### The Yield Routing Layer for DeFi

**Deposit USDC. Pick a risk level. Let AI route your capital to the best yield.**

[![Website](https://img.shields.io/badge/nanuqfi.com-000?style=for-the-badge&logo=vercel&logoColor=white)](https://nanuqfi.com)
[![Tests](https://img.shields.io/badge/824+_Tests-passing-00C853?style=for-the-badge)](#repositories)
[![Solana](https://img.shields.io/badge/Solana-Devnet-9945FF?style=for-the-badge&logo=solana&logoColor=white)](https://solana.com)

---

</div>

## What is NanuqFi?

NanuqFi is a **protocol-agnostic, AI-powered yield routing layer** for DeFi. Instead of manually moving funds between lending protocols, users deposit USDC, choose a risk level (Moderate or Aggressive), and our AI keeper continuously routes capital to the best risk-adjusted yield across multiple protocols.

<div align="center">

```
User deposits USDC → On-chain Allocator → AI Keeper scores protocols → Capital routes to best yield
                                               ↕
                                    Kamino  ·  Marginfi  ·  Lulo
```

</div>

## How It Works

| Layer | What It Does | Trust Model |
|-------|-------------|-------------|
| **On-chain Program** | 27 Anchor instructions — deposit, withdraw, rebalance, guardrails | Users trust the auditable program, not the operator |
| **AI Keeper** | Scores protocols every 10 min, Claude AI classifies market regimes | Proposes only — program enforces constraints |
| **Frontend** | Deposit/withdraw in one click, full AI transparency dashboard | Reads on-chain state directly |

## Why NanuqFi?

- **Automated** — No manual yield farming. AI monitors and rebalances 24/7
- **Transparent** — Every AI decision logged on-chain with full reasoning
- **Trustless** — On-chain guardrails enforce limits. Users trust the program, not us
- **Proven** — 2.5 years of backtested data: **16.1% CAGR**, **2.95 Sharpe**, **1.89% max drawdown**
- **Protocol-agnostic** — Add a new protocol by implementing one interface

## Repositories

| Repo | Purpose | Tests |
|------|---------|-------|
| [`nanuqfi`](https://github.com/nanuqfi/nanuqfi) | **Core monorepo** — SDK packages + Anchor allocator program | 337 |
| [`nanuqfi-keeper`](https://github.com/nanuqfi/nanuqfi-keeper) | **AI Keeper** — algorithm engine + Claude AI reasoning + Telegram alerts | 322 |
| [`nanuqfi-app`](https://github.com/nanuqfi/nanuqfi-app) | **Frontend** — marketing + dashboard + vault management + E2E tests | 165 |

## Tech Stack

<div align="center">

![Solana](https://img.shields.io/badge/Solana-9945FF?style=flat-square&logo=solana&logoColor=white)
![Anchor](https://img.shields.io/badge/Anchor_0.30-dea584?style=flat-square)
![Rust](https://img.shields.io/badge/Rust-000?style=flat-square&logo=rust&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_16-000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind_4-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Claude AI](https://img.shields.io/badge/Claude_AI-D4A574?style=flat-square&logo=anthropic&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

## Live

| | URL |
|---|---|
| **App** | [nanuqfi.com](https://nanuqfi.com) |
| **Strategy** | [nanuqfi.com/strategy](https://nanuqfi.com/strategy) |
| **Keeper API** | [keeper.nanuqfi.com](https://keeper.nanuqfi.com/v1/status) |
| **Program** | [`2QtJ5k...5z5P`](https://solscan.io/account/2QtJ5kmxLuW2jYCFpJMtzZ7PCnKdoMwkeueYoDUi5z5P?cluster=devnet) on Solana devnet |

---

<div align="center">

**Built for the [Ranger Build-A-Bear Hackathon](https://www.ranger.finance/) 2026**

*Route capital. Not trust.*

</div>
