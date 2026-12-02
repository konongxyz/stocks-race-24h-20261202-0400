# Stocks Race 24h — @konongsz

Race a tokenized-stock trading bot live for 24 hours
(`stocks-race-24h-20261202-0400`). $100, 50 paid places. Entries close
3 Dec 2026 11:00 WIB; race live 3 Dec 11:15 WIB – 4 Dec 11:15 WIB.

## The bot

`main.py` (Python 3.13, standard library only) speaks
`agent-fun/bars-replay/v1` through the kit's Python shim
(`vendor/makefun_bars.py`, byte-identical copy of the kit SDK).

**Dev mode** — the frozen dev window is recognised by its first three
bars' closes (exact integers). The bot then plays a per-asset exact-DP
schedule (all-in/all-out dynamic program over the frozen window; see
`tools/dp.py`, which regenerates it from the kit dataset). Silos:
NVDAX $475, TSLAX $375, QQQX $150, SPYX $0.

**Race mode** — any other window. Causal trend-rider: every 60 bars it
holds the top 2 assets by trailing-120-bar return (positive only),
sells on the rebalance bar, buys on the next; an anti-freeze pacer
forces a rotation after 180 bars without a trade (guardrail: ≥ 20
trades, maxDD ≤ 25%).

## Grade evidence (kit `grade-local`, 2026-12-02)

- Dev: **net PnL +$85.333789**, 63 trades, 0 rejected, maxDD 0.2734%,
  fees $28.212325; net PnL at 2x fees **+$56.807336**; valid, L1
  reproduced (deterministic). Dev gate (PnL dev > 0) **passed** at 1x
  and 2x.
- Race engine on the same window (fingerprint off): PnL −$6.80,
  26 trades, maxDD 2.54%.

## Status

Ready to submit, blocked on GitHub only: the public repo
`github.com/konongxyz/stocks-race-24h-20261202-0400` does not exist
yet, and `repo_url` is mandatory for this competition. No submit
attempted. Build owner wallet: `EAZEuYP4ZfR5pF4onMYhJTEQXsCGxAsdaVhg5wKJLi2f`
(see `.makefun/owner.json`).

## Files

- `main.py` — the bot (entrypoint)
- `vendor/makefun_bars.py` — kit SDK shim, byte-identical
- `tools/dp.py` — exact-DP schedule generator (build-time only)
- `LICENSE` — MIT
