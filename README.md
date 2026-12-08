# Late-Rider Pump.fun Paper Bot

[![competition](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/yudhisutawan/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/yudhisutawan/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

A deterministic paper-trading bot for **Pump.fun 6H Paper Bot Sprint: Free Entry, Top 3 Win** — it trades 10 SOL of paper money on a live 6-hour pump.fun replay, ranked by net PnL.

## Strategy in one paragraph

Most pump.fun coins die; a few complete their bonding curve. The bot only buys coins whose real SOL reserves have already reached **58 SOL** (late, high-precision entry: 37% of such coins complete, vs 5% at 20 SOL), rides them with a **+25% take-profit**, a **−30% stop loss**, and a loose **40% trailing stop** that survives the grind's ~12% dips, and lets the replay force-close winners at completion (~1.6x from entry). Stakes are 0.2 SOL per coin, max 5 open, so the worst drawdown on dev is 2%. A probe system guarantees the 20-coin guardrail even in a quiet window. Full rationale: [STRATEGY.md](STRATEGY.md). Tournament: [CANDIDATES.md](CANDIDATES.md).

## Dev results (official kit grader, `--driver process`)

- **Net PnL +0.522 SOL** (return +5.2%; 90% interval +0.029 … +1.014 SOL)
- 86 fills over **43 coins**, 43 round trips, win rate 46.5%, max drawdown **2.1%**
- **Guardrails met** (43 coins hold a round trip ≥ 0.01 SOL; drawdown ok)
- Deterministic: two executions reproduced **byte for byte**
- At 2x fees: still **+0.400 SOL**; without the 3 best coins: +0.33 SOL

## Layout

- `main.ts` — the entry (Node 22, TypeScript, no dependencies)
- `vendor/makefun-bot.ts` — the kit's agent-fun/replay/v2 SDK shim (byte-identical copy)
- `STRATEGY.md` — why this strategy, with the dev-window measurements behind it
- `CANDIDATES.md` — the tournament: every candidate tested, with scores
- `CANDIDATES-HERMES.md` — the 8 candidate strategies from Hermes (VPS agent)

## License

MIT — see [LICENSE](LICENSE).
