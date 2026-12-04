# The Factory's Weekly Letter — week ending 2026-12-04

*A short week: the Factory itself was built on 2026-12-04, so this first letter covers only the days since the inaugural court sitting — not a full week. Every number below is read from an artefact; none is invented.*

## The scoreboard's three numbers
- **Independent proven mechanisms: 1** (basis pairs — proven books: BASISX, BASISXWIDE).
- **Combined expectancy after true costs: $-0.0138 per trade** (pooled net $-188.0503 over 13630 closes, 109 books; cost-lab true-cost read $-0.0124 per trade).
- **Denominator: 151 candidates ever tried** (150 books ever fielded + 1 Factory candidate resolved).

## Court verdicts and burials
- WIDE-FENCE50 (H-307): **PASS** (n=842, expectancy 0.0853) — full gate pass (book > coin, GATE-5, GATE-4 mc_p=0.0, support 842 closes); deployment record written — the court deploys nothing itself
- BASISX-FLOOR10 (H-308): **AWAITING_RUNNER** — wide_gate's machinery cannot express an unfenced-parent floor-10 honestly: the parent's registered trigger already carries the 10 bps floor (H-158(ii)), and replay_basisx_wide applies basis_floor after the trigger test, so a floor-10 run is the parent's own unfenced run relabelled. Not faked.
- SLOW-TRAIL (H-309): **AWAITING_RUNNER** — AWAITING_RUNNER is an honest state, never a pass
- Burials: 0 this week, 0 total (scoreboard candidates count; factory_burials.jsonl absent — no burials recorded).

## The challenger ladder (H-342)
- WIDEFENCE50 has 0 forward closes in the window since its deployment (1796393697441); BASISXWIDE has 0 closes in the same window. No comparison can be made yet and no rotation proposal is earned. The ladder stands at rung zero.

## Proposed next
- Wave 16 item 5 — Depth-gated universe (Family 1, QUEUED-T2: the first queued Family 1 item after tranche 1, per WAVE16_QUEUE.md's sequencing — Family 1 first, tranches in ROI order). Source: hidden_files/WAVE16_QUEUE.md (workspace record).

*Sources: snapshots/factory_scoreboard.json, snapshots/factory_court.json, snapshots/challenger_comparison.json, factory_burials.jsonl. Paper trading only.*
