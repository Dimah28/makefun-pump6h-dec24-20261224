# makefun-pump6h-dec24-20261224

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b/Dimah28/makefun-pump6h-dec24-20261224/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b/Dimah28/makefun-pump6h-dec24-20261224/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b)

Entry for the [Pump.fun 6H Paper Sprint (Dec 24 Alpha): Free Entry, Top 10 Paid](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b) bounty on make.fun ($2 USDC, top 10 by Net PnL, free entry, paper money only).

## Strategy — Stampede Completer Hunter

`main.py` (Python standard library only) trades paper money on the
pump.fun replay. Most coins spike early and bleed back; the money is
in rare bonding-curve completers (~14.7× create price). The bot
watches each coin for 60 slots and enters only a proven stampede —
≥50 trades, ≥70 distinct buyers, ≥30 SOL net buying in the trailing
60 slots, price ≥2.5× create and within 30% of its window high,
creator not sold — at 0.5 SOL (the harness caps orders at 1% of real
reserves), max 4 positions. While the stampede still qualifies ≥45
slots later with price at or above the last buy, it pyramids another
capped tranche (up to 3 buys per coin; the cap grows with reserves).
Positions are held for completion with no take-profit or stop-loss;
the only exit is 14,400 slots without a trade. Small 0.01 SOL probe
round trips pace to 25 coins over 6 hours so the 20-distinct-mint
minimum bar clears inside the final window.

Dev window grade (kit grade-local, process driver): net PnL
+1.358 SOL, 53 fills over 27 coins, guardrails met, max drawdown
~3%, vs -0.019 SOL for the house equal-weight baseline.
Pyramid-to-5 and elite-cap-6 variants scored identically on the dev
window, so the proven caps stay unchanged.

Deterministic: integer lamport math only, no clock, no randomness,
no network — the two graded runs produce byte-identical action logs.

## Run

```sh
python3 main.py  # speaks agent-fun/replay/v2 on stdin/stdout
```

## License

MIT — see [LICENSE](LICENSE).
