# 🔮 Madame Satoshi's Bitcoin Fortune Telling

A web-based vintage fortune-telling automaton that delivers Bitcoin-themed Tarot readings over the Lightning Network.

**Live:** [madamesatoshi.com](https://madamesatoshi.com)

---

## Overview

Madame Satoshi's is an interactive frontend for a provably fair Bitcoin Tarot game. Players pay 21 sats via Lightning to receive a three-card Major Arcana reading. Each draw contributes to a shared jackpot pool, with real winning combinations paying out automatically to the player's on-site balance — withdrawable at any time via LNURL.

This repository contains the **frontend only** (`index.html`, `script.js`, `style.css`, card assets). All game logic, payments, and session management are handled by the [madame-satoshi-backend](https://github.com/artdesignbySF/madame-satoshi-backend).

---

## How It Works

1. **Visit** — A unique session is assigned automatically. Your balance persists across visits.
2. **Deposit** — Fund your balance with any amount via Lightning invoice.
3. **Draw** — Spend 21 sats from your balance to draw three cards.
4. **Win** — Certain card combinations pay out from the shared jackpot pool.
5. **Withdraw** — Claim your balance anytime via LNURL to any Lightning wallet.

---

## Win Combinations

All draws use provably fair, Bitcoin block-seeded randomness from a pool of 22 Major Arcana cards (9,240 possible permutations).

| Tier | Combination | Odds | Payout |
|------|-------------|------|--------|
| 🏆 Jackpot | Sun + World + Magician (any order) | 6 / 9,240 | 100% of pool |
| ✨ Major Win | Any three matching Major Arcana | 66 / 9,240 | 35% of pool |
| 💫 Minor Win | Any two matching Major Arcana | 54 / 9,240 | 15% of pool |

---

## Provably Fair

Each draw is seeded using the latest Bitcoin block hash fetched from a local Mempool instance. The seed, block height, block hash, and timestamp are returned with every draw result and can be independently verified at [mempool.space](https://mempool.space).

---

## Tech Stack

- **Frontend:** Vanilla HTML, CSS, JavaScript
- **Backend:** Node.js + Express — see [madame-satoshi-backend](https://github.com/artdesignbySF/madame-satoshi-backend)
- **Payments:** LNbits (self-hosted) via Lightning Network
- **Tunneling:** Cloudflare Tunnel (no exposed IP)
- **Infrastructure:** Self-hosted on Pop!_OS, Bitcoin full node + LND

---

## Card Artwork

22 custom AI-generated Major Arcana cards with Bitcoin and Lightning Network themes. Each card reimagines classical Tarot symbolism through the lens of Bitcoin culture, sovereignty, and decentralized finance.

A full description of each card's concept and symbolism is available in the [backend repository](https://github.com/artdesignbySF/madame-satoshi-backend).

---

## Related Repositories

| Repo | Description |
|------|-------------|
| [madame-satoshi-backend](https://github.com/artdesignbySF/madame-satoshi-backend) | Unified backend serving both this site and the Telegram bot |
| [BTC-tarot-telegram-bot](https://github.com/artdesignbySF/BTC-tarot-telegram-bot) | Telegram interface for the same game |

---

## Self-Hosting

This frontend is served as static files by the backend. To self-host the full stack, see the setup guide in [madame-satoshi-backend](https://github.com/artdesignbySF/madame-satoshi-backend).

---

*Built with ⚡ and 🔮 — No banks. No servers. Just sats and fate.*
