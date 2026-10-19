# Estimability under the conditioned likelihood: the plan

**The question.** For each model separately — `cr`, `dd`, `d`, `nd`, `ed`, `edc`, `ned`, `nedc`,
`k`, `nk` — how well are its parameters estimated, and from how many tips is each estimate
reliable, when the likelihood is the one conditioned on the survival of the clade.

This page is the plan and its status board. Each step becomes an experiment page when it runs;
the board below links them and is updated as results come in.

## Status board

| step | what | experiment | status | result |
|---|---|---|---|---|
| 0.1 | D defined one way in likelihood and simulator | — | **done**: emphasis `4e0b9dd` | D constant between events in the likelihood |
| 0.2 | complete trees: the likelihood is the simulator's, for every model | [E44](E44) | done | `d`/`nd` fixed by the D change; raw `ed` has no mismatch but a $\beta_0$-$\beta_{ED}$ ridge per tree; `cr`, `dd`, `edc`, `nedc` pass |
| 0.3 | the conditioning factor: exact where possible, emulator validated elsewhere | [E43](E43) | exact `cr`/`dd` functions done and checked against simulation; emulators trained 2026-10-17; the Monte Carlo reference **running** on whitebox since 2026-10-17 (1287 of 1600 points at 2026-10-18) | the exact functions match simulation of $10^5$ clades within 1 SE (`cr` $\log P$ -1.7222 against -1.7252, `dd` -1.9920 against -1.9993) |
| 0.4 | simulations conditioned on survival only | [E43](E43) (a) | **done**: every generator calibrated to the median surviving size, no window | targets some generators cannot reach are listed in E43's amendment |
| 0.5 | fits that finish, in boxes that do not bind | [E41](E41) | **pilot read** (16 trees): the edge binds on 4 of 63 edge fits, the parsimonious choice unchanged on 16 of 16; the box stays | `nd` and `nk` do not meet the stopping rule within 1000 iterations on any of 32 fits (ESS 123 and 272 of 2400): sampler-limited on real trees, so E46 budgets draws, not iterations, for them |
| 1 | `cr` and `dd`: conditioned MCEM against the exact conditioned MLE, 25-800 tips | [E45](E45) | **running** on the Studio since 2026-10-16 (643 of 1720 fits at 2026-10-19, about 60 a day; the `dd` cells move to whitebox once E43's reference finishes) | `cr` 25-100 tips: MCEM at the exact maximum in every cell (median deficit -0.002 to -0.014); $\lambda$ reliable from 25 tips (0.40: from 100); $\mu$ not reliable up to 100 tips |
| 2 | the eight lineage-level models: accuracy by size, turnover and effect | E46 | planned | |
| 3 | (later) model choice with the conditioned ladder | E47 | not yet designed | |

## Why the existing experiments do not answer it

- **Unconditioned fits.** Every estimation experiment maximised $f(y \mid \theta)$; only
  [E34](E34) and [E36](E36) conditioned, and only to measure the difference.
- **The conditioning factor is validated only for `cr` and `dd`.** [E36](E36)c measured the
  emulator against the exact survival probability: 90th-percentile error in $\log P$ of 0.26-0.28
  at 2000 training clades after the label fix. For the lineage-level models there is no exact
  value, and against 400-clade Monte Carlo references no learner met the adequacy rule
  ([E36](E36) a). How much the emulator varies between trainings has never been measured.
- **Simulations conditioned on more than survival.** Several designs kept a tree only if its size
  fell in a window ([E27](E27), [E38](E38)); no likelihood carries that condition.
- **D was defined two ways (until emphasis `4e0b9dd`).** The simulator held a lineage's centred
  pendant age $D$ constant between events, as its definition implies ($D_s = E_s - M$, and both
  grow at unit rate); the likelihood held $M$ at its end-of-segment value, so $D$ grew within a
  segment. `d` and `nd` fits before the change therefore estimated a slightly different model from
  the one that generated the trees, a candidate explanation for $\beta_D$ returning at 0.43-0.82 of
  its value in every D experiment ([E19](E19), [E30](E30), [E31](E31), [E37](E37)); [E44](E44)
  measured the difference on complete trees.
- **Unfinished fits and binding boxes.** Most lineage-level fits ended on their iteration cap or
  clock, and on real trees many parameters end on a box edge ([E40](E40), [E41](E41)).

## Phase 0 — make the measurement possible

**0.1 One definition of D (decision).** Done: emphasis `4e0b9dd` makes the likelihood hold $D$
constant on a segment, as the simulator and the definition do; the model itself does not change.
Verified by step 0.2 ([E44](E44)).

**0.2 The complete-data likelihood is the simulator's (E44).** For each of the ten models, simulate
complete trees (extinct lineages kept, $\rho = 1$, 100 tips, 40 trees, effects $\pm 0.35$ per scale
unit) and maximise the complete-data likelihood directly — no augmentation, no Monte Carlo.
Rule: the median ratio of every coefficient to its generating value is in [0.9, 1.1] and the
right sign holds on ≥ 95% of trees. Any model that fails has a likelihood-simulator mismatch,
and is fixed before it enters Phase 2. Cost: minutes.

**0.3 The conditioning factor (E43).** $P(S \mid \theta, T, \rho)$ — the probability that both
crown lineages leave a sampled descendant — does not depend on the observed tree, so one
function per model, crown age and sampling fraction serves every fit.
- `cr`: the closed form $p(0)^2$; `dd`: the master equation on the two crown subclade sizes
  (`sim/E36c-survival.cpp`). Passed to `estimate_rates(cond = )` as functions: no emulator error.
- Lineage-level models: an emulator trained once per model on clades from the whole box, with
  capped clades counted as survived, at 2000, 5000 and 20000 training clades.
- Measured: (a) accuracy against a direct Monte Carlo estimate with 20000 clades at 200 points
  drawn near the estimates of the planned cells (unbiased, standard error known); (b) retraining
  variability — 20 trainings with different seeds, the spread of $\log \hat P$ and of its gradient
  at the same points; (c) for `cr`/`dd`, the emulator against the exact value at the same points.
- Rule: an emulator is adequate if, at the points, the 90th percentile of $|\log \hat P - \log P|$
  is at most 0.05 and the retraining standard deviation of $\log \hat P$ is at most 0.02 — small
  against the conditioning term itself, which is -0.01 to -0.2 at the estimates seen so far
  ([E34](E34)r). Otherwise the training size is raised; if 20000 clades do not suffice, the
  conditioned fit uses the Monte Carlo estimate at each M-step candidate instead (slower, unbiased).

**0.4 Simulations conditioned on survival only.** Every generator keeps a tree only if both crown
lineages survive to $T = 15$; no size window. The target size is reached by calibrating the
generating parameters (the median tree size of the cell), and the realised sizes are reported
and used as the covariate of every curve. The likelihood conditioned on survival is then the
correct one for these trees.

**0.5 Fits that finish, in boxes that do not bind.** From [E41](E41): every fit runs under the
`mc_error` rule with up to 1000 iterations, a clock at least four times the measured need,
started from the nested model's estimate; a fit that ends on a box edge is refitted with that
edge moved out, and a parameter that still follows the edge is reported as "not bounded by the
tree" rather than read. A fit that does not finish is reported as unfinished and not read.

## Phase 1 — `cr` and `dd` against the exact conditioned MLE (E45)

The two models with an exact likelihood, so both questions can be answered: does MCEM reach the
exact estimate, and how far is the exact estimate from the truth at each size.

| | |
|---|---|
| models | `cr`; `dd` on the exponential link ($\lambda$, $\mu$ log-linear in $N$) |
| tips | 25, 50, 100, 200, 400, 800 (`dd` to 400) |
| turnover at the crown | 0.10, 0.25, 0.40 |
| $\rho$ | 1, and 0.8 at 100 and 200 tips |
| trees per cell | 40 |
| fits | conditioned MCEM (exact survival function); exact conditioned MLE (`bd_ML` cond = 1; the replaced-rate `DDD` likelihood of [E42](E42) with cond = 1) |
| read | per parameter: median ratio to the generating value, central 80% of the ratio, RMSE; the deficit $\ell(\hat\theta_{MLE}) - \ell(\hat\theta_{MCEM})$; profile-likelihood 95% interval and its coverage |

**Rule.** MCEM agreement: the study's C1 (median deficit ≥ -0.5 nats, 90th percentile of
$|\Delta\ell| \le 2$). A parameter is **reliable at a size** when, in that cell, the median ratio is
in [0.8, 1.25], the central 80% of ratios lies within [0.5, 2], and the 95% interval covers the
generating value on ≥ 90% of trees. The answer is, per model, parameter and turnover, the
smallest size from which the parameter is reliable.

Cost: `cr` fits are seconds; `dd` exact maximisation minutes to an hour at 400 tips. About a day
on whitebox.

## Phase 2 — the eight lineage-level models (E46)

No exact likelihood exists, so the reference is the generating value.

| | |
|---|---|
| models | `d`, `ed`, `edc`, `k` (one covariate) and `nd`, `ned`, `nedc`, `nk` ($N$ plus one) |
| tips | 50, 100, 200, 400 (400 only for models reliable at 200) |
| turnover | 0.10 and 0.40 |
| effect on speciation | $-0.35$ and $+0.35$ per scale unit of the covariate (the study's unit) |
| extinction | constant in the main arm (its covariate slope generated at 0 and estimated); an extinction-driver arm at turnover 0.40 for `ned` and `nk` |
| $\rho$ | 1 |
| trees per cell | 30 |
| fit | the generating model only (estimation, not selection), conditioned with the E43 factor, Phase 0.5's protocol |
| read | per parameter as in Phase 1, plus the sign rate for slopes; ESS and finish rate per cell |

**Rule.** As Phase 1, with two additions: a slope is reliable only if its sign is right on ≥ 95% of
trees; a cell is read only if ≥ 80% of its fits finished and its median effective sample is ≥ 10
(otherwise it is reported as unfinished or sampler-limited, which is itself the answer for that
size).

Cost: 8 models x 4 sizes x 2 turnovers x 2 signs x 30 trees ≈ 3800 fits, fewer once the 400-tip
cells are restricted. From [E40](E40) and [E29](E29): a lineage-level fit takes about 15 minutes
at 60 tips and 1-4 hours at 200. Estimate: 5-8 days on whitebox, run size by size so the curves
fill in from the small end.

## Phase 3 — model choice (E47, later)

Once Phase 2 says which parameters are reliable at which size: the conditioned ladder on the same
trees and on null trees, read by the parsimony rule. Designed after Phase 2.

## Order and dependencies

0.1 (decision) → 0.2 (minutes) → 0.3 (a day) and 0.4 (calibration, hours) → Phase 1 (a day) →
Phase 2 (5-8 days, size by size). Phase 0 ran on whitebox ([E44](E44), [E43](E43)) while
[E40](E40) finished; Phase 1 ([E45](E45)) runs on the Studio, which [E37](E37) released on
2026-10-15.

## What each result page will add

Each step's page follows the wiki's template (question, design, pre-set rule, results,
conclusion). The summary that answers the question will be a table here, filled as results
arrive:

| model | parameter | reliable from (tips), turnover 0.10 | reliable from (tips), turnover 0.40 |
|---|---|---|---|
| `cr` | $\lambda$, $\mu$ | | |
| `dd` | $\beta_0, \beta_N, \gamma_0, \gamma_N$ | | |
| `d` … `nk` | each coefficient | | |
