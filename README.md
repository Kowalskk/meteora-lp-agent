<div align="center">

# 🦀 Meteora LP Agent

**Autonomous liquidity management for Meteora DLMM pools on Solana**

System design and prototype for an intelligent LP agent that learns optimal
bin placement through contextual bandits (LinUCB).

![Status](https://img.shields.io/badge/Status-Prototype-yellow?style=flat-square)
![Solana](https://img.shields.io/badge/Solana-9945FF?style=flat-square&logo=solana&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

</div>

---

## Why this should exist

Managing DLMM positions on Meteora manually is a full-time job. Bins go out of range,
fees pile up or disappear, and rebalancing decisions depend on volatility, volume, and
pool depth — all changing in real time.

I want an agent that watches, learns, and acts. This repo is the architecture and
prototype for that agent.

---

## System design

See [`docs/system-design.md`](docs/system-design.md) for the full architecture.

**Core loop:**
```
Monitor pool state (Helius RPC)
    → Extract features (volatility, volume, spread, bin utilization)
    → LinUCB selects action (rebalance, hold, tighten, widen)
    → Execute via Meteora SDK + Jito bundles
    → Observe reward (fees earned vs IL)
    → Update model
```

**Intelligence layer:**
- Contextual bandit (LinUCB) for position management decisions
- Social signal integration: Discord + Twitter sentiment for regime detection
- Helius webhooks for real-time pool event monitoring

---

## What's in this repo

```
docs/
  system-design.md    ← Full architecture doc
  strategy.md         ← LP strategy and LinUCB formulation
  tech-decisions.md   ← Why Meteora, why LinUCB, why Jito
prototype/
  poc_monitor.py      ← Pool state monitoring POC
  poc_linucb.py       ← Bandit learning prototype
roadmap.md            ← Development phases
```

---

## Roadmap

- [x] System design and architecture
- [x] Strategy formulation (LinUCB for LP)
- [x] Pool monitoring prototype
- [ ] Meteora SDK integration
- [ ] Jito bundle execution
- [ ] Backtesting framework
- [ ] Live deployment on devnet
- [ ] Production on mainnet

---

## Built with

Designed and prototyped using Claude + Cursor + Antigravity.
No CS degree needed. Just obsession with the problem.

---

## License

MIT
