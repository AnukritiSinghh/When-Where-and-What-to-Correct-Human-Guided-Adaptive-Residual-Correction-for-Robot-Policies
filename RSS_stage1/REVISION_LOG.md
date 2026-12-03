# ARC — RSS 2027 Stage 1 revision log (2026-12-03)

Source: `../RSS/main.tex` (full-length paper, commit 33e4ea4; unchanged, snapshot in `main_fulllength_snapshot.tex`).
Stage 1: `main.tex`, `references.bib` (copy, URL/DOI fields stripped for space), `IEEEtran.cls` (unchanged copy).
Full diff: `stage1_vs_fulllength.diff`. Deadline: Dec 4, 2026 AoE (5 pages content + 1 page references, anonymous,
no links, no supplementary material at Stage 1).

## Build and layout

- `tectonic` (XeTeX) ignores `\usepackage{times}` and falls back to Latin Modern without bold
  (`ARC_stage1_tectonic_default_font.pdf`, 6 pages, content ends p. 5). A preview with TeX Gyre Termes (a Times
  clone, set only in a temporary copy) is `ARC_stage1_preview_times.pdf`: 6 pages, content ends on p. 5, references
  on pp. 5–6. **The submission PDF must be compiled with pdfLaTeX (Overleaf) and re-checked**; Times is narrower
  than Latin Modern, so the page count should not grow.
- Template, margins and font sizes untouched. `\vspace` only around floats (≤ 16 pt).
- No PENDING markers, advisor-comment macros, `\new{}` colour, links or author metadata remain (checked by grep and
  `pdfinfo` of the PDF and every included figure).

## By section

**Abstract.** Rewritten to about 180 words: local failure → corrections as structure (WHERE before WHEN) → ARC → evidence
(96.0–99.9 %, 12/36→27/36, 72→85 %, 5 % ticks, Hammer 1.5× 77 vs 53/56) → the ablations that test the hypotheses.
"Needs to be updated" annotation removed. The claim "continues to improve the policy in configurations in which
the human provided no corrections" was dropped (only Hammer supports it).

**Introduction.** Narrative order kept (competent-but-local failures → fine-tuning is global → residuals raise
when/where → corrections carry more than actions → ARC → reward picks the action → hypotheses → evidence). Most
sentences kept verbatim. Changes:
- "We argue that corrections should not be imitated" → the brief's sentence ("need not be treated solely as action
  targets ... timing and geometry can provide structure").
- "Imitating the correction is therefore neither necessary nor sufficient" removed (not shown by our data).
- WHERE now precedes WHEN everywhere in the introduction; hypotheses reordered: H1 WHERE, H2 WHEN, H3 generalization.
- Removed the stray `(Sec.~\ref{sec:res_baselines}).` left by the Overleaf merge.
- Evidence paragraph: compactness/stability (H1), 12/36→27/36, 72→85 %, 5 % ticks (H2), Hammer 77/53/56 (H3), and an
  explicit statement that compactness does not establish the exploration benefit and that the first Hammer ablation
  does not yet separate the subspace from alternatives.

**Related work.** Four paragraphs → three (corrections; residual refinement; structured exploration). Kept HG-DAgger,
DAgger, FlowDAgger, UniSteer, HIL-SERL, SiLRI, Q-OIL, correction timing, ResiP, Policy Decorator, ResFiT, MiDAS,
EigenDEXplore, DGN, SART. Removed RL Token and FRS (peripheral to the novelty argument) and RT-2/OpenVLA from the
first intro sentence. Characterizations are the full paper's; they were **not** re-checked against the PDFs today.

**Method.** Problem setting merged into the method section ("Setting" paragraph). Order WHERE → WHEN → WHAT. All three
equations kept. Corrections from the code (see "Technical verification"): σ_k = √λ_k (uncentered RMS), critic input is
the joint-space residual, Threading actor restricted to human-support sectors, replay stores the residual after
action clipping. The "What ARC changes and what it does not" paragraph removed (repeats Setting).

**Experimental setup.** Compressed; hardware ACT vs released multitask ACT-CLIP distinguished; the two imitation
baselines described separately (supervised full-joint residual behind the gate on hardware; single-round
HG-DAgger-style fine-tune in simulation). 12 trials per method per task (verified: `paper_figures/data/
results_master.json`, n = 12 for every cell); 100 matched scenes in simulation. "16 s / 18 s" now stated as active
corrected motion, with total session time longer.

**Results.** Three questions: A competent policies (combined Table I); B structure (WHERE → Table II + Fig. 3 +
Hammer ablation; WHEN; WHAT; ResFiT); C unseen configurations (Fig. 4). Hammer seen-scene result stated as not
separating ARC from fine-tuning.

**Planned validation (new section, Table III).** The five-variant design, how scales and bounds are matched (as
actually implemented in the ablation inputs), multiple draws and seeds, metrics, and the H3 trajectory analysis.

**Discussion and conclusion.** Merged and shortened; the "VLM monitor" idea and the long imitation-vs-ARC cost
discussion moved out (kept in the full paper).

## Removed from Stage 1 (all preserved in ../RSS/main.tex)

Figures: F_results_robot, F_results_sim (bars duplicated the tables), F_when_fix (WHEN trajectory), F3_threading_
interaction (ResFiT curve), F_what (coefficient scatter / CDF; its numbers stay in the text), F_unseen (placement
illustration). Tables: separate robot and simulation tables (merged into Table I), the WHEN gate table (numbers moved
into one paragraph), the generalization table (replaced by Fig. 4). Text: label-window sweep (L ∈ {1,3,5,10}),
marker AUPRC/onset recall and 8.5 % / 21.3 % exploration-time gate rates, Threading "57 of 72 successes closed"
argument for WHEN, HG-DAgger 2 % data-share argument, Hammer rescued/broken counts at seen scenes (kept for
Threading), "Imitation matches in distribution" discussion, VLM-monitor outlook.

## Figures

- Fig. 1 `figures/fig1_arc_overall_A.pdf` unchanged (already tightly cropped: ~6 px margins, one 10 px internal gap);
  shown at 0.8 `\textwidth`. Further height reduction needs the source design file, which is not in the repo.
- Fig. 2 `S1_tasks` (new): the five original frames (same crops as the old results figures), one strip, no bars.
- Fig. 3 `F_explore.pdf` unchanged (measured probes and ARC coefficients), at 0.8 `\textwidth`; caption labels it as
  one illustrative scene.
- Fig. 4 `S1_generalization` (new): two-panel line chart, Wilson 95 % intervals, ARC blue/solid/filled triangle,
  ACT light dashed circle, HG-DAgger grey dotted square (distinct in grayscale).
- Script: `rss_2027_phase1/make_stage1_figures.py` (writes to `RSS_stage1/figures/`).

## Result verification (all values in the PDF)

| Claim | Source | Status |
|---|---|---|
| Robot 7/3/2, sup 3/5/3, ARC 12/7/8 of 12 | `paper_figures/data/results_master.json` q1 | verified |
| Threading 72/78/85 (14 rescued/1 broken; HG 10/4) | `rss_2027_phase1/data/generalization_table.json` | verified |
| Hammer 89/93/93 | same | verified |
| Shift values 53/56/77, 39/37/46; 30/36/37, 11/12/13 | same | verified |
| Paired ARC−HG Hammer +21 [11.5, 30.0], +9 [1.6, 16.2]; Threading +1 | same (`arc_vs_hg`, HG plain) | verified |
| Shift breaks ARC 1/2 vs HG 7/4 (Hammer); ARC 0/0 (Threading) | same | verified |
| WHERE table values | `RESULT_PROVENANCE.md` P4.1–P4.3, `results_master.json` | as in full paper; see open questions |
| Gate AUROC, 27/28, 15/72, 11/11, 57/89, 5 %, 7 % | `RESULT_PROVENANCE.md` P3.1–P3.8 | verified there; cup 0.862 is "reported" only |
| Hammer ablations 76/96/93/93, budgets 480/480/607/480 episodes | Nexus `arc_ablations/HammerNail-v1/*/td3/` | verified today |
| ARC steps 129,648 / 118,560 | `RESULT_PROVENANCE.md` P6.1, P6.2 | verified |
| WHERE-matched supervised policy success | `RESULT_PROVENANCE.md` P5.2 | never measured; stated as such |

## Technical verification (code read today)

1. **Critic input.** The paper said `Q(x_t, u_t)` with normalized coefficients. Code (`sim/arc/train_pc_actor.py`,
   `train_matched_critic.py`): the critic takes the recorded executed joint-space residual, divided per joint by the
   std of pushed residuals (`--critic-act-scale`); only the actor is confined to span(B_H) ("constraining the critic
   destroyed outcome separation on the robot"). Manuscript corrected to `Q(x_t, r_t)`.
2. **Critic warm start.** Simulation critics are first fit as "matched" critics (hold the residual n ticks, then
   bootstrap with zero residual) and used to warm-start TD3. Not described in the manuscript (space); TD3 is still
   the actor-critic algorithm. Author decision: mention in Stage 2?
3. **σ.** `derive_basis.py`: `sd = sqrt(eigenvalue)` of the uncentered second moment = RMS of the projected
   coefficients, not a centered standard deviation. Manuscript now says so. (Threading/Hammer bases are flagged
   `uncentered: true`; I did not re-derive their sd values.)
4. **Clipping.** Replay stores `a_exec − a_base` after action clipping; the Threading README notes that controller
   joint-limit clipping is not recorded, and that the executed residual was within 1.6e-7 of span(B_H). Manuscript:
   "after action clipping".
5. **Threading actor.** `train_supported_pc_actor.py` / `supported_actor.py`: the actor selects one human-support
   sector (a pair of directions) and a bounded radius/angle inside it; it is not the plain box of Eq. (3). One
   sentence added.
6. **Actor loss.** Q is normalized by its batch mean magnitude (`alpha_q / |Q|`); no BC. Not stated in the paper.
7. **n-step.** n = 3 (Threading, `threading_r2_train.sbatch`) and n = 10 (Hammer, `ablation_train.sbatch` /
   `pc_path_td3_v1`) confirmed; hardware n = 3 not re-checked.
8. **Threading 29 vs 18.** Verified (`maniskill/reports/threading_act_collection_20261102/README.md`): the basis is
   fit on the 18 "paired recovery" episodes (ACT alone fails, corrected rollout succeeds; 238 active ticks). The 29
   episodes / 329 ticks are all correction files (HG-DAgger windows). Table II caption now says this.

## Unresolved questions for the authors

1. **Hammer ablations (author decision 2026-12-03).** The paper reports only ARC vs the random subspace (76 vs 93;
   7 rescued / 20 broken vs 9 / 5). Also run and NOT in the paper: random-orthogonal 96 (6 vs 3 discordant scenes vs
   ARC, sign test p = 0.5), full joint 93, always-on gate 93 (files on Nexus `arc_ablations/HammerNail-v1/`). The text
   says the single draw does not by itself establish H1. Threading WHERE ablations (added to the paper): random and
   B_H-orthogonal subspaces 68 / 68 vs B_H 82 after one round (ACT 72), 510 episodes / 30k TD3 steps each, sign test
   p = 0.0005 / 0.0001. Hammer shift ablations (WHERE n.s.; always-on 64/35 vs 77/46) not in the paper.
2. **Marker WHERE counts.** Paper/Table II: 12 episodes / 602 ticks / 96.0 % / 0.995. `results_master.json`: 11
   episodes / 558 ticks, recomputed 96.0 %, stated 96.2 %, worst LOEO 0.9952. Not changed; please confirm.
3. **Tray LOEO.** Provenance marks tray WHERE as PARTIAL; stated 97.7 % / 0.995 vs recomputed 97.3 % / 0.993 (paper
   uses the recomputed values).
4. **Cup gate AUROC 0.862** is "REPORTED (manuscript only)" in provenance, not re-verified.
5. **"Two collect–update rounds"** on hardware and the single-direction-per-episode hardware exploration were not
   re-checked against the robot code.
6. **Hammer "12 of 20 episodes contain corrections"** — the Stage 1 text says "12 on Hammer"; confirm wording.
7. **Fig. 1 height** — reduce only with the source file.
8. **Related-work characterizations** not re-verified against the cited PDFs today.
9. **Compile on Overleaf** (pdfLaTeX, Times) and check fonts are Type 1 / page count before submitting.
