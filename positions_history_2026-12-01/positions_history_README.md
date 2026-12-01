# positions_history — read this before using it to judge the system

File: `positions_history.jsonl` — 87 rows, account-wide closed positions from OKX
`GET /api/v5/account/positions-history`, pulled 2026-12-01 ~15:36 CST.
Range: first close 2026-11-27 18:04 UTC (2026-11-28 02:04 CST) → last close
2026-12-01 06:56 UTC (14:56 CST). 19 symbols. No uid / key fields present,
nothing to strip.

## Do NOT use the raw total as the system result

Raw sum of `realizedPnl` over all 87 rows = **-1042.54 USDT**. That is
account-wide: it mixes the auto system with the user's own manual trading.
Using it to answer "does the 15m system make money / should stocks move to
1h" would be wrong by ~45x.

## The split (reconciled exactly, 2026-12-01)

- **Manual block — 38 rows, -1020.60 USDT.** All SOXL except one SOL row, Nov 29 23:01 –
  Nov 30 00:16 CST onward through Nov 30, identified by the git record
  `manual_trades_2026-11-29.md` (7 trades, +19.99) plus the 50x trades:
  - 34 rows at lever 50x: realized **-1019.83**, including the two
    liquidations (type=3): 2026-11-30 05:00 CST long 50x, -320.16
    (liqPenalty -101.22); 09:00 CST long 50x, -399.12 (liqPenalty -125.55).
    Penalties total -226.77; the two liquidations total -719.28.
  - 4 further manual rows at 20x/30x/8x, realized -0.75 in total:
    SOXL long 30x -0.58, SOL long 8x -0.16, SOXL short 20x -4.30,
    SOXL short 20x +4.29.
  - Cross-check: Nov-30 manual rows = 32×50x (-1025.92) + 1×20x (+4.29)
    = 33 trades, -1021.63 — matches the recorded Nov-30 manual total
    (-1021.64) to rounding.
- **System estimate — 49 rows, -21.94 USDT, 21 wins / 28 losses.**
  File: `positions_history_system_est.jsonl` (same schema, same time order).
  This is the raw file minus the 38 manual rows above. It is the correct
  base for judging the system / the 15m-vs-1h question. Residual caveat:
  attribution is by lever + the manual git record, not by a join against
  `trade_journal.jsonl`; if a row is disputed, join on instId + side +
  close time against the journal before trusting it.

## Per-symbol system-estimate realized PnL (49 rows)

LINK +25.75, TRUMP +14.26, BCH +7.77, QCOM +4.12, WLD +1.18,
TQQQ +1.14, SOXL +0.81, ETH -0.02, HYPE -0.59, XRP -1.53, BTC -1.75,
SOL -2.41, MSTR -5.15, LTC -8.47, NEAR -8.92, ENA -9.00, DOGE -9.07,
UNI -9.88, ZEC -20.20. (Sums to -21.94; ZEC's -20.20 is the largest
single-system drag.)

## What to upload

Upload all three files to PA_MUSE_DATA together: the raw
`positions_history.jsonl` (audit trail), this README, and
`positions_history_system_est.jsonl` (what Claude should actually analyse
for the system question).
