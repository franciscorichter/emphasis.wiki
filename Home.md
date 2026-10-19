# emphasis experiments

`emphasis` fits birth-death diversification models to a dated phylogeny by Monte Carlo EM: the
hidden part of the tree (extinct and unsampled lineages) is drawn by importance sampling under one
of two proposals, and the expected complete-data log-likelihood is maximised over the draws. Its
speciation and extinction rates can depend on the number of lineages $N$ and on three
lineage-level covariates: the centred pendant age $D$, evolutionary distinctiveness ED (raw or
centred) and the count of ancestral splits $K$. That gives ten named models (`cr`, `dd`, `d`,
`nd`, `ed`, `edc`, `ned`, `nedc`, `k`, `nk`; see the [Glossary](Glossary)). The experiments test
whether the estimator returns the exact maximum-likelihood estimate where one exists (`cr`, `dd`),
with which proposal and at what cost; whether lineage-level coefficients are recovered and
selected against their generating values; how a model is chosen (the one-call ladder and the
dgLARS covariate path); what a reconstructed tree says about extinction; and what the workflow
returns on real family and class-tree clades. The conclusions across all of them are in
[What we know](What-we-know); the record-versus-data conflicts and pending decisions in
[Open issues](Open-issues).

## How to read a page

Every experiment page has the same headings, in this order:

| heading | what it holds |
|---|---|
| (top table) | status, dates, host, package build, driver and analysis scripts, data files |
| Question | why the experiment was run, and which earlier result led to it |
| Design | what was simulated or fitted, with a parameter table |
| Pre-set rule | the decision rule as registered in `00-design.md` before the data existed |
| Results | the numbers, a table, and at least one figure with a caption saying what to read off it |
| Conclusion | the verdict under the rule (met / not met / not evaluable), what it means, what it does not show |
| Related | the experiments that led to it and followed from it |

Variants of an experiment (E8b, E10b, E12b, E14b, E19b, E21a/b, E24b, E31b, E34r, E36c, …) are
sections inside the parent page. Three markings recur in tables and verdicts:

- **sampler-limited**: the cell's median effective sample (ESS) is below 10; its rates are
  reported and not read against the rule.
- **clock-limited**: the wall clock ended more than 10% of the fits in the cell (the convention
  fixed on 2026-10-07 after [E31](E31)); its rates are floors.
- **unfinished**: the fits ran to their iteration cap without meeting the stopping rule.

## The map

### 1. Does the estimator reach the exact answer, and with which sampler?

| experiment | question | status | answer |
|---|---|---|---|
| [E1](E1) | MCEM against the exact MLE under `cr` and `dd`, 20-100 tips | complete | C1 met on 27 of 30 cell x proposal rows; the surrogate gives up a median 0.00-0.32 nats; its reported log-likelihood equals the exact one to 10$^{-12}$ under `cr` |
| [S](S) | the same comparison from 25 to 800 tips | complete (`ned` arm stopped) | under `cr` MCEM lands on the exact MLE within a tenth of that MLE's own spread, offset 1-6% upward; cells from 100 tips clock-limited |
| [E3](E3) | ED-aware against mean-field thinning for `ned` | complete | ordering holds on 77% of trees, not the 95% required; ED-aware completes where mean-field fails (23 trees) |
| [E4](E4) | cost of one E-step by model, proposal, size | complete | 0.06-4 s from 25 to 400 tips; surrogate 4.7-7.0x thinning under `cr`, but cheaper per effective draw from 100 tips |
| [E6](E6) | proposal ranking against the sampling fraction | complete | surrogate ahead on `cr`, `dd`, `ned` at every $\rho$; only `ed` crosses, between $\rho$ 0.8 and 0.6 |
| [E7](E7) | where the surrogate proposal is usable | complete | ESS ≥ 10 everywhere except strong negative ED effects (-0.35$\lambda$) at turnover ≥ 0.25; thinning below 10 in 54 of 67 cells |
| [E9](E9) | does `mc_error` stop where the estimate has settled | complete | never stops early (0 of 17 while steps share a sign); lands about 2% from a 400-iteration reference |
| [E10](E10) | relaxation of the surrogate's mean field | complete (with E10b) | fixed ⅛ converges 107 of 139 diverging units against 77 for `"auto"` at 1000 sweeps; relaxed mean fields give ESS ≈ 1 |
| [E13](E13) | per-iterate noise and settling | complete | noise falls as about 1/√draws (1-7%); settling iteration depends on the criterion and is not a scaling |
| [E15](E15) | where the time of a `ned` iteration goes | profile complete | the parts take under 2 min; one iteration from the box 77 s, 78 min, 5.1 h at 100/200/400 tips: the cost is the starting point |
| [E42](E42) | MCEM against the exact MLE on E40's real trees | complete | on 75 trees MCEM sits at the exact maximum: median deficit -0.079 (`cr`) and -0.005 (`dd`) nats on complete trees; the exact `dd` maximum puts extinction at zero |

### 2. Are lineage-level coefficients recovered and selected?

| experiment | question | status | answer |
|---|---|---|---|
| [E2](E2) | `ned` recovery and selection over size, $\rho$, turnover | complete (main tier) | C3 met in 1 of 16 effect cells; turnover 0.5 biases $\beta$_ED by 1-4 SD |
| [E14](E14) | do emphasis and `evesim` simulate the same trees | complete (with E14b) | no KS rejection in 30 comparisons; completion rates match once `max_tries = 0` |
| [E11](E11) | does the estimator invent an ED effect on `evesim` trees | complete, `ned` fits unfinished | specificity met: `ned` selected on 0.05 and 0.00 of null trees |
| [E12](E12) | where the ED term becomes selectable (turnover 0.10) | complete (with E12b) | 0.80 contour between -0.35$\lambda$ and -0.60$\lambda$ at 100-400 tips; false positives 3.3%; all clock-limited |
| [E16](E16) | the same at turnover 0.25 | complete | contour between -0.35$\lambda$ (0.67) and -0.60$\lambda$ (1.00); no false positive |
| [E18](E18) | does a centred ED covariate lift selection | complete | rule not met: 0.10-0.20 at -0.15$\lambda$ against 0.5 required; `nedc` is equivalent to `ned` |
| [E24](E24) | the single-covariate models `ed`, `edc`, `d`, `k` | complete (with E24b) | `edc` meets every half (ratio 0.96, 1.02; selection 0.95, 0.85); `d` has 0.15 false positives |

### 3. The pendant-age model and the ancestral-splits covariate

| experiment | question | status | answer |
|---|---|---|---|
| [E19](E19) | `nd` recovery and selection, thinning (E19) and surrogate (E19b) | complete, clock-limited | sign recovered, size not: ratio 0.30-0.47 (E19), 0.43-0.63 (E19b) at ±0.35 |
| [E30](E30) | E19b's design with 300 iterations and a 4-hour clock | complete, clock-limited | ratio 0.67 at -0.35; 0 of 39 fits met the stopping rule |
| [E37](E37) | the same trees with 1000 iterations | stopped 2026-10-15 | stopped after the D fix changed the likelihood it maximises; 6 of 40 fits kept |
| [E31](E31) | can the ladder tell `nd` from `ned` at 200 tips | complete (with E31b) | no: `nd` chosen on 5 of 20 own trees, the pair on 9; $\beta$_D at 0.68 |
| [E21](E21) | `nk` recovery by fitting (E21a) and on the path (E21b) | complete | $\beta$_K recovered (0.95, 0.92 at ∓0.35); selection 0.15 and 0.60; on the path ED carries K's signal |

### 4. Model choice: the ladder and the path

| experiment | question | status | answer |
|---|---|---|---|
| [E8](E8) | can Monte Carlo bias reorder an AIC ranking | complete (with E8b) | flips 1 of 101 wrong choices (a 0.003-AIC tie); guard flagged 0 of 240; $\beta$_ED found at 0.75 of its value |
| [E20](E20) | does one dgLARS path select the generating set (100 tips) | complete | met for `cr` only (0.90); D and ED not separable |
| [E22](E22) | the path at 50, 200, 400 tips | complete | null 0.85-1.00; `dd` N alone 0.40-0.70; `ned` N+ED never ≥ 0.80 |
| [E23](E23) | what `estimate_rates(model = "all")` chooses | complete | clade-level half met at 100 tips; `nk` 0.70, `ned` 0.20, `nd` 0.00 |
| [E27](E27) | the ladder across eight conditions | complete | `nk` chosen on 11-15 of 20, `ned` on at most 2; turnover 0.25-0.40 moves null trees to `cr` |
| [E33](E33) | the path at a fitted estimate; the extinction path with a driver | complete | (a) not usable as a route; (b) extinction driver not detected |

### 5. The extinction side, conditioning and the information a tree carries

| experiment | question | status | answer |
|---|---|---|---|
| [E29](E29) | on finished fits at 200 tips, is extinction recovered | complete | no: rate 26x below 0.05, ED slope on the box limit; $\beta$_ED 1.02 on the 7 finished fits |
| [E32](E32) | wider box, extinction driver, exact estimators | complete | not identified: estimates follow the box for a 0.01 log-likelihood gain; `bd_ML` puts $\mu$ at zero on 37 of 40 trees |
| [E34](E34) | is zero extinction an artefact of not conditioning | complete (with E34r) | no: rate within 2x of 0.05 on 1 (E34r: 0) of 20 |
| [E36](E36) | the survival emulator, and a network against the GAM | complete (with E36c) | the package's label for cap-passing clades was a defect; fixed in `d3dee92` (2000 clades) |
| [E35](E35) | (a) K driver at turnover 0.25; (b) misstated $\rho$ | complete | (a) negative slope at 0.75 of its value, positive arm sampler-limited; (b) selection unchanged by ±0.1 in $\rho$ |
| [E38](E38) | exact profile likelihood of extinction by turnover and size | complete | at turnover 0.10 extinction is never detected on 80% of `cr` trees up to 1600 tips; `dd` detects it on every tree from 100 |

### 6. Real trees

The results on the 170 finished of the 175 bird and mammal trees, with figures: **[Real phylogenies](Real-phylogenies)**.

| experiment | question | status | answer |
|---|---|---|---|
| [E5](E5) | does the workflow run on 47 family trees | complete, superseded by E25/E28 | `cr` within 0.53 nats of `bd_ML` on all 46 fitted; `ned` beats `dd` on Corvidae and Icteridae (linear link) |
| [E17](E17) | are those margins what the fitted model predicts of itself | complete | all three real margins inside the central 90% of their bootstrap |
| [E25](E25) | the three bird families under ladder and path | complete, superseded by E28 | `nk` on Corvidae (12.0 AIC), `ned` on Icteridae, `dd` on Cotingidae |
| [E26](E26) | 47 families under the whole workflow | complete | a lineage-level model in 21 of 37 usable families (merged table: K 12, ED 9) |
| [E28](E28) | the 29 families inside the calibrated range, refitted | complete | 25 usable; parsimonious choice `cr` 4, `dd` 5, `nd` 1, `ned` 8, `nk` 7 |
| [E39](E39) | what the covariates share within a tree | complete | ED-K median -0.44 on family trees against -0.18 on simulated ones, stronger with imbalance |
| [E40](E40) | birds and mammals cut into clade-sized trees | closed 2026-10-18 at 170 of 175 | bird clades choose `ned` or `nk` on 72 of 77; ED lowers and K raises speciation on nearly every read fit; the pairs rule fails (same choice on 10 of 29), so the class-tree clades are reported, not read |
| [E41](E41) | E40's capped and edge fits continued, edges moved out | closed at the pilot (16 trees, 2026-10-19) | neither rule triggers: the parsimonious choice unchanged on 16 of 16 trees, the edge binds on 4 of 63 edge fits (the box stays); `nd` and `nk` never meet the stopping rule within 1000 iterations; 0 of 16 trees exclude zero extinction |

### 7. Next: estimability under the conditioned likelihood

How well each model's parameters are estimated, and from how many tips, with the likelihood conditioned on the survival of the clade: the plan, its prerequisites and its status board are on [Estimability](Estimability), updated as each step reports.

| experiment | question | status | answer so far |
|---|---|---|---|
| [E44](E44) | on complete trees, is the likelihood the simulator's, for every model? | complete | yes once the D likelihood holds D constant between events (emphasis `4e0b9dd`; before it `d` returned $\beta_D$ at 0.70 and 1.46); raw ED has no mismatch but a per-tree $\beta_0$-$\beta_{ED}$ ridge |
| [E43](E43) | the survival factor of each model: exact or a validated emulator | emulators trained; references 80% done | exact `cr`/`dd` survival functions match simulation within 1 SE |
| [E45](E45) | `cr` and `dd` under the conditioned likelihood, against the exact estimate, 25-800 tips | running on the Studio, 643 of 1720 fits at 2026-10-19 | conditioned MCEM reaches the exact maximum in every finished cell; $\lambda$ reliable from 25 tips, $\mu$ not up to 100 |

## Chronology

The study opened with the exact comparisons [E1](E1) and [S](S) and the first `ned` measurement
[E2](E2), then turned to the proposals ([E3](E3), [E4](E4), [E6](E6)); S's failed `ned` arm led to
the feasibility map [E7](E7), and its clocked `cr` fits to the stopping-rule check [E9](E9), the
relaxation sweep [E10](E10) and the noise study [E13](E13). [E8](E8) found ED estimable but not
selected at one point, which [E12](E12) turned into a power map; [E5](E5), the first run on real
trees, placed three bird families at turnover up to 0.3, so [E16](E16) repeated the map at 0.25
and [E17](E17) bootstrapped the families' margins; [E18](E18)
tried centring ED, and [E11](E11), gated by [E14](E14), tested specificity on another group's
simulator. The pendant-age model ([E19](E19)) and the ancestral-splits covariate ([E21](E21))
followed, with the covariate path ([E20](E20), [E22](E22)) as a second route to model choice and
[E15](E15)'s profile showing that the time of a fit is in its starting point, which gave the ladder
its nested starts. The one-call ladder ([E23](E23)) and the single-covariate models ([E24](E24))
preceded the real-data runs [E25](E25) and [E26](E26), which [E27](E27) calibrated and [E28](E28)
refitted as the analysis of record. Longer budgets at 200 tips ([E29](E29), [E31](E31)) exposed
the extinction side on the box limits, which [E32](E32), [E34](E34), [E36](E36), [E35](E35) and
[E38](E38) traced to the trees' lack of information rather than the box, the conditioning or the
emulator; [E30](E30) and [E37](E37) ask whether the pendant-age fit ever finishes. [E33](E33)
tested the path as a user runs it, [E39](E39) measured how K and ED overlap on real trees, and
[E40](E40), [E41](E41) and [E42](E42) carried the workflow to clades cut from the bird and mammal
class trees (E40 closed on 2026-10-18, E41 at its pilot on 2026-10-19). The estimability study
under the conditioned likelihood opened with [E44](E44) and [E43](E43), and [E45](E45) is running.
