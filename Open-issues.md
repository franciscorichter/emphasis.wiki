# Open issues

Decisions that wait on the author, defects in the package, places where the written record
disagrees with the data, and what the repository does not record. Each entry names the page that
gives the evidence. In every disagreement below, the experiment pages follow the data files.

## Decisions for the author

- **Relaxation default.** E10b's pre-set rule is met (a fixed ⅛ converges 107 of 139 diverging
  units at 1000 sweeps, `"auto"` 77), so the rule changes the default to ⅛; the package still
  ships `damping = "auto"`. [E10](E10)
- **The ED-aware thinning ordering.** It fails rule C4 (ED-aware ≥ mean-field on 77% of trees
  against 95%) and remains the default thinning variant for ED and K models. [E3](E3)
- **Which family split to quote.** For the 29 families of E28 the parsimonious choice gives
  `nd` 1, `ned` 8, `nk` 7 among the 18 lineage-level verdicts (plus `cr` on 2), the minimum AIC
  gives `ned` 8, `nk` 10; the merged-table counts (21: `nk` 12, `ned` 9) use the minimum-AIC
  winner. The record does not say which a paper quotes. [E28](E28), [E26](E26)
- **Whether relaxation is reported to the caller.** Raised by E10's design; no decision is
  recorded. [E10](E10)
- **The supplement's reading of E35 (a).** It calls the turnover-0.25 negative K slope "the first
  extinction slope recovered in the study"; by the pre-set rule the slope is "not identified"
  (positive arm sampler-limited). [E35](E35)

## Package defects

- **A fit its clock cannot stop.** The wall clock is read only between iterations, so a fit whose
  E-step never returns runs on: E30's `nd-em035-k03` ran 60 hours with a four-hour `max_time`
  and was stopped by hand. [E30](E30)
- **The likelihood read $D$ differently from the simulator on a segment (fixed).** The likelihood
  held the clade mean pendant age $M$ at its segment-end value while the simulator held $D$ constant
  between events; emphasis `4e0b9dd` makes the likelihood hold $D$ constant too, and [E44](E44)
  measures the effect on complete trees: before the change `d` returned $\beta_D$ at 0.70 and 1.46 of its
  value, after it 0.95 and 1.16. Every D experiment before `4e0b9dd` ([E19](E19), [E30](E30), [E31](E31),
  [E37](E37), $D$ on the path, [E40](E40)'s `nd` fits) maximised the old likelihood.
- **`simulate_tree`'s `max_tries`.** It counts attempts after the first, so the default of 1 draws
  twice and completes 0.77 of constant-rate runs where one draw completes 0.52; comparisons of
  completion rates need `max_tries = 0`. [E14](E14)
- **Survival emulator label (fixed).** Clades passing the lineage cap were labelled extinct; fixed
  in `d3dee92` (labelled survived, 2000 clades). [E36](E36) (b) was not rerun after the fix.
  E34r ([E34](E34)) confirms E34's verdict under it.
- **Raw-ED simulator (fixed).** Before `f30a791` the forward simulator held rates fixed between
  events, giving `ed` clades 30% too large; E24b reruns `ed`. Trees drawn from the same seeds
  differ before and after `f30a791`, so E29/E31 are not E27's trees and E30 is not E19b's.
  [E24](E24), [E29](E29), [E30](E30)
- **Two figures print NA.** `fig-clades-effects` prints "NA of 32 families" and an empty NA panel;
  `fig-clades-shape`'s subtitle carries an NA (a missing label in the figure script). [E26](E26)
- **`compare_models()` against its own tie rule.** On Meliphagidae it chose `nd` although `ned`
  has the lower AIC with the same number of parameters, which the tie rule in `R/inference.R`
  does not allow. [E28](E28)
- **`E26-analysis.R` has no refusal for tip spread.** Macropodidae (tip spread 19%) was fitted
  and appears in the merged table (`dd`, lead over `cr` 32.6), although the design refuses trees
  above 15%. [E26](E26)

## Where the written record disagrees with the data

| page | file | what the file says | what the data give |
|---|---|---|---|
| [E1](E1) | supplement / paper | MCEM "within a few points" of the exact MLE against the generating value | median errors over trees differ more: at 20 tips and turnover 0.9 exact -47%, MCEM -31% |
| [E4](E4) | record | surrogate costs "3-10x" thinning | 4.7-7.0x (`cr`), 2.5-4.7x (`dd`) |
| [E5](E5) | report | "every one ending on `max_iter`"; "over five seeds the NED AIC moves by less than 0.6"; ED extinction slopes -0.008, -0.013, -0.008 | 21 of 24 on `max_iter`; Corvidae moves 0.64; seed 1 gives -0.0056, -0.0108, -0.0077 |
| [E7](E7) | report | thinning below 10 effective draws "in twelve, all of them plain DD" | 54 cells (12 `dd`, 32 `ned`, 10 `ed`) |
| [E8](E8) | `00-design.md`, driver defaults, supplement, `methods-study.tex` | draws equal 400 and unequal 100 vs 1600 | the files record 300/300 and 100/800; E8 ran `max_iter` 30 and E8b 100 on the same trees (from the stop records, stated nowhere); the E8b design heading has no body |
| [E9](E9) | driver default | 2000 reference draws | the traces carry 400 per iteration |
| [E11](E11) | supplement data index | E11 has no merged CSV | `results/E11/crosscheck.csv` exists (the index also wrongly lists E3's and E4's data as absent) |
| [E12](E12) | `methods-study.tex`, `paper.tex` | "a median 262 iterations at -0.35$\lambda$ … returns at 0.97 of its value" | no source in E12b's files (no iteration column; 100-tip ratio 0.96; no fit converged) |
| [E14](E14) | design; methods text | third arm under incomplete sampling; an internal check of the ED simulator (KS p 0.28-0.93) | the driver runs $\rho$ = 1; the internal check has no data under `results/` |
| [E15](E15) | design | a draw-schedule arm | no code and no data; 400-tip likelihood timings (0.07 s) fall below the 245-tip ones (1.3 s), unexplained |
| [E16](E16) | supplement | -0.15$\lambda$ ratio 1.06 | 1.055 |
| [E19](E19) | supplement | E19 zero-effect median $\beta$_D -0.0005 | +0.0013 |
| [E21](E21) | supplement | E21a median AIC difference at -0.15: 5.5 | 3.5 |
| [E22](E22) | supplement; design | 50-tip trees 31-70 tips; `dd` "N enters first on 0.95-1.00"; paths over 2 h set aside | 31-73 tips; 0.85 at 100 tips; 5 of 60 paths at 400 tips took over 2 h (max 3.1 h) and the record does not say whether they were set aside |
| [E24](E24) | ledger B | `d` at -0.35 extinction slope +0.26 | +0.026; `k` at +0.35 ratio 0.46 on 19 trees, 0.51 on all 20 |
| [E26](E26) | README; `report.tex` | 18 lineage-level families (`nk` 11, `ned` 7); "47 bird families" | merged table 21 (`nk` 12, `ned` 9); 33 bird, 10 mammal, 3 squamate, 1 amphibian |
| [E27](E27) | `cells.csv` | `rule_b` TRUE for `nk` at `r75` and `r50` | those cells are sampler-limited and rule (c) excludes them |
| [E28](E28) | README | "a lineage-level model is the parsimonious choice in 18 (`nk` 7, `ned` 8, `nd` 1)" | the split sums to 16; over 25 usable families `cr` 4, `dd` 5, `nd` 1, `ned` 8, `nk` 7; the readings differ on 5 families |
| [E30](E30) | README (2026-10-14) | all fits but one ended on the clock | 12 of 39 on the 300-iteration cap, 27 on the clock, none met the stopping rule; E30's trees are not E19b's ($\beta$_D ±0.0598 against ±0.0619), so E30 is a second sample, not a paired rerun |
| [E31](E31) | supplement, README | iteration medians 128 (`nd`) and 66 (`ned`) | 191 and 83.5 in `ladder.csv`; E31b's `ned` row is clock-limited (3 of 20), its `nd` row (1 of 20) is not |
| [E36](E36) | ledger C | the tensor GAM and the network adequate at 5000 in E36 (a) | no learner is adequate in any non-`cr` cell; the README row was rewritten on 2026-10-15 |
| [E42](E42) | `00-design.md` | at E40's estimates where $\rho$ < 1, the exact log-likelihood 0.01-0.17 above the reported one | the reported value is 0.01-0.17 above the exact one (reported minus exact positive) |

Also: [E35](E35) (b) has finished ($\rho$ 0.82, 0.92, 1.00, 40 jobs each, last 2026-10-14 19:23) and is read
by [sim/E35b-analysis.R](https://whitebox.tailf2ef50.ts.net:3000/pancho/emphasis-paper/src/branch/main/sim/E35b-analysis.R) with its README row; [E37](E37)'s `dd` fits equal E30's to every
digit on the returned trees, so only the `nd` fit changes there.

## Not recorded

- Hosts and package builds of the early runs: E2, E7-E16, E19-E24 (E22 and E20 included); the
  2026-10-02 build audit finds no surviving launch record for E7-E16. Per page: [E7](E7),
  [E9](E9), [E11](E11)-[E16](E16), [E19](E19)-[E24](E24).
- Exact run dates before [E25](E25); several pages date their runs by file times.
- The package build of [E35](E35) (b), of [E36](E36) (a) and E36c, and of [E38](E38) and
  [E39](E39).
- The clock used by [E12](E12) (driver default 3600 s; not in the CSV).
- Which seed or summary produced the ED extinction slopes in the report's E5 table ([E5](E5)).
- The earlier E21a attempt in `results/E21/failed-linear-box/` (six job files; nothing beyond the
  name) ([E21](E21)).
- [E10](E10)b's host and build; E31b's worker count ([E31](E31)).
- The validation study's own per-cell verdict table for [E1](E1) (not in the paper repository),
  and E1's per-tree data (in the package repository's `dev/validation`, not under `results/`).
