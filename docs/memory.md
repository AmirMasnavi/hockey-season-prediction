# Project memory

Last updated: 2026-11-02 (Europe/Lisbon)

## User preferences
Concise communication; all analysis in Python; start with casual EDA; code sandwiched between intent and findings markdown; maintain project docs/memory; make frequent milestone commits.

## Completed
- Created prd.md, agent.md, memory.md, data.md under docs/, with root AGENTS.md routing to the canonical rules.
- Built and executed notebooks/01_data_understanding.ipynb: 12 analysis steps, 39 cells, raw previews, profiles, join checks, era missingness, season structure, ranking/coach candidates, plots, exact t−1 feature table and explicit X/y previews. All code cells have intent/findings markdown.
- Added eight reproducible EDA report CSVs, README and pinned tested Python environment requirements. Raw CSVs preserved.
- Read the user's Colab in the existing in-app browser after web retrieval failed. It is 01_supervised_learning_tabular_CLASS.ipynb, a Titanic supervised-learning lab. Its inspection/class balance/leakage/pipeline principles inform the project; its shuffled splits are not appropriate for future-season hockey validation. Added info(), categorical summaries, majority-class ratio and plot. Did not modify or run the reference notebook.

## Established facts
22 CSV tables; seasonal tables end at 2009. Teams: 1,459 rows, including 1,265 NHL; Scoring: 43,848; Coaches: 1,741. Five league codes occur. NHL lacks 2004. Checked keys and NHL franchise-season identity are unique and non-null. No exact duplicates or text-trimming changes. Nine tested team/Master relationships have zero orphans. Detroit 1998 has two co-coaches sharing stint 1.

In 2009 rank is division-scoped (six groups, each 1–5), not global NHL rank; points ties affect 15 teams. Complete NHL coaching coverage; 225/1,265 (17.79%) have multiple stints. A no-change predictor has 82.21% descriptive accuracy, not a held-out score. Coach loss totals differ from team losses in 147 rows: 1998 co-coaching plus 1999–2003 accounting differences. Modern NHL games/points identities hold in all 150 rows from 2005–2009.

Exact t−1 franchise join: 1,198 matched rows, 67 unmatched; 2005 is intentionally unmatched because 2004 is absent. Historical 2009 illustration: 1,168 earlier eligible rows and 30 holdout rows. Prior points/game and goal-difference/game correlations with next-season points/game are 0.636 and 0.637, pooled across eras; no predictive validation claim.

## Decisions
NHL is provisional for detailed EDA. Keep raw data unchanged; no broad imputation. Use exact calendar-year lags. Stored rank needs scope confirmation; points/points-game regression with within-season sorting is a candidate. Co-coaches sharing a stint do not alone imply a change. Missing labels stay unknown. Only prev_* columns are whitelisted for X_preview; current outcomes and labels are excluded. This EDA inspected development seasons including 2009; reserve a genuinely untouched final test later. No model training yet.

## User clarification / pending questions
User confirmed the assignment has not clarified coach-change semantics. Keep in-season and offseason proxies provisional. User requested all work in Python and provided a course reference, but did not specify test season/league. Official target ranking scope/tie rules and task (c) remain unknown.

## Next step
Independent review complete; repository publication is the current milestone. Then review findings together; confirm target scope when assignment details arrive. Choose a relevant era and explicit feature policy, then chronological backtests with simple baselines before model comparison. Do not invent task (c).

## Verification / environment
Python 3.14 project .venv with pandas, numpy, matplotlib, nbformat, nbclient, ipykernel. Local Jupyter execution required permission for localhost kernel ports. Dependencies and milestone Git writes were approved automatically. requirements.txt pins the tested environment. Notebook is portable to Colab with the CSV folder supplied, but Colab execution is unverified.

## Milestone commits
40ae1ad — initial scope/rules/memory.
3f4589f — executed introductory EDA and reports.
Subsequent commit finalizes course-reference checks, source-data snapshot and documentation; consult git log for its hash.


## Active milestone: conclusion, independent review and private repository
User authorized creating a new private GitHub repository and pushing the project after an independent agent review. Before implementation, record this milestone and commit it. Add a comprehensive notebook conclusion; review data/target correctness, reproducibility, omissions and future requirements; apply justified improvements; verify and commit; create a private repository and push. Final test season and coach-change definition remain unconfirmed. Initial GitHub authentication check failed under restricted network; recheck with network access before concluding authentication is unavailable.

Starting milestone committed as 0b2e6a3. GitHub authentication works with network access (account AmirMasnavi); no remote exists yet. Independent review agent dispatched. Comprehensive conclusion added to notebook, covering every analysis section and outstanding modeling requirements.


## Review and publication status
- Starting state/memory committed: 0b2e6a3. Complete notebook conclusion committed: 422ca59.
- Independent review completed and final verification passed. Findings and resolutions are in docs/review.md. Added postseason-only Ottawa 2001 coaching audit, regular-g>0 sensitivity (zero binary label differences), and modeling era sample sizes. Modern target-era sample: 120 matched rows across 2006–2009, 19 positives. Proxies remain provisional; no model training.
- Added scripts/run_eda.py: execute with the active Python interpreter or use --check for saved-output verification. Verified 12 executed code cells, five figures, intent/findings sandwiches, complete final conclusion and 22 source checksums. Eight CSV reports plus source checksum JSON. Colab remains unverified.
- Created new private repository: https://github.com/AmirMasnavi/hockey-season-prediction. Reviewed implementation committed as 9ad882d and successfully pushed to origin/main. GitHub confirmed isPrivate=true and default branch main. This publication-status note is committed afterward; use git log for the latest documentation commit. Working tree was clean after the implementation push.
- Next substantive work: confirm targets/test membership; choose training era and gap/entrant policy; build chronological baseline evaluation before model comparison. Reviewer found no remaining blockers to publication.


## Adopted decisions (2026-11-02)
- User has no instructor to ask, so they accepted the proposed decisions; recorded in prd.md (business goals, data mining goals, adopted decisions). NHL only; 2009 final test; points per game sorted league-wide (division secondary); coach change = in-season (>1 stint); Python plus SQLite/DuckDB. Task (c) still TBA.
- User shared the course grading rubric (CRISP-DM BU/DU/DP/modeling, project management, tools, presentation). Use it to guide remaining work: richer multivariate EDA, 6 data-quality dimensions, outliers, fold-internal imputation/resampling/feature selection, 4+ algorithms with systematic tuning, baselines, significance tests, overfitting analysis, feature importance, and a project-management tool.
- User dislikes redundant documentation; only add docs that carry new information.
- Data preparation notebook completed (see below).

## Data preparation milestone (2026-11-02)
- notebooks/02_data_preparation.ipynb executed and verified (10 code cells, 5 figures). Exports: data/processed/modeling_table.csv (938 × 45) and reports/prep/*.csv. scripts/run_eda.py now takes a notebook path.
- Key results: six quality dimensions; shootout goals explain all GF/GA mismatches; Phoenix 2009 coach corrected in derived copy; 100% entity match rates; within-season z-scaling; outliers kept, continuous z capped at ±3, 1994 short-season flag; iterative imputation best (RF 0.761, Bayesian ridge 0.788 vs mean 0.969) and goes inside modeling folds; 3 redundant features dropped (26 kept); training era from 1967.
- Validation 2005–2008: persistence Spearman 0.514; Ridge with all 26 features 0.485 (feature selection needed). Coach PR-AUC about 0.20 vs prevalence 0.175 (hard task).
- Environment: this machine has Python 3.11; .venv recreated; requirements.txt changed from macOS/3.14 pins to top-level minimum versions (adds scikit-learn, scipy, duckdb).
- Next step: modeling notebook (03): baselines, 4+ algorithms, systematic tuning, fold-internal imputation, class weights/SMOTE and filter+wrapper feature selection, significance tests, overfitting analysis, feature importance. Keep 2009 untouched until final evaluation.

## Notebook 02 rewrite (2026-11-02)
- User rewrote notebook 02 in a simpler, plainer style; AI use is allowed in the course. Keep code short, comments minimal and markdown plain, with numbers in every findings cell.
- Current version: 12 quality checks across six dimensions, match rates, five coach features, tenure × standing heatmap, outliers (z, IQR, Isolation Forest), imputation test (iterative 0.813 SD error vs mean 1.026), 22 features after dropping gd and pythag, growing-window test (all seasons since 1967: Spearman 0.506 vs persistence 0.514; coach PR-AUC 0.259 vs 0.175). reports/prep removed; the notebook only writes data/processed/modeling_table.csv.

## Task (c) added to notebooks/1_eda.ipynb (2026-11-21)
- Teachers announced task (c): PIM per player in the regular season. Team decisions recorded in prd.md (player-season grain, stints summed, all players with GP > 0, total PIM target). User should confirm them.
- Added 1.2/1.3 rows (G4), 2.13 distribution, 2.14 persistence, 3.12 player table export (data/processed/player_pim_table.csv, 29,689 x 25, 15 features), 3.13 rolling-origin baselines, conclusion rows 13-15. Also added a missing findings cell between the two 3.1 code cells.
- scripts/run_eda.py now defaults to notebooks/1_eda.ipynb and hashes CSVs with CRLF normalised (Windows autocrlf checkouts failed the checksum). Verified: 36 code cells, 31 figures, sandwiches, 22 unchanged sources. Python 3.12 global env on this Windows machine (no .venv).
- Trim pass (same day): removed the 2.10 pair plot, merged 3.5 boxplots, dropped the repeated Kruskal-Wallis in 3.4; renumbered section 2 (task c = 2.13-2.14, knowledge = 2.15). Task (c) code simplified to step-wise SQL and 15 features (boosted Poisson MAE 19.08 vs persistence 20.97, 13/13 seasons). Table renamed everywhere to modeling_table.csv.
- Added 3.10.1: none / class weights / random oversampling / SMOTE inside imblearn pipelines, rolling origin. No treatment best (pooled PR-AUC 0.272, top-quarter recall 42.5%); resampling doubles predicted probabilities. Covers the rubric's SMOTE-correctly row.
- User goal: "beyond expectations" on the EDA rubric; prefers trimming repetition over cutting evidence. Remaining rubric gap: feature selection (filter + wrapper inside folds) lives in notebook 4.
- Full audit (same day): every findings cell checked against executed output; all numbers matched. Fixed: 2.6/2.15 wrongly called persistence a weak ranking baseline (uniform shrinkage does not change the order); 6 unlabeled lowercase paragraphs now "**Interpretation:**"; 3.10 plan aligned with 3.10.1. Task (c) persistence now scaled to schedule (48-game 1994 season): MAE 20.81. prd.md and README.md updated to 1_eda.ipynb and the 1995-2008 folds.
- Next: model task (c) in 2_regression (Poisson/Tweedie losses, trees), beat MAE 19.08 (persistence 20.81).

## Notebook 01 rewrite (2026-11-03)
- Rewritten in the plain notebook-02 style, 11 code cells, 7 figures, no report exports (stale reports/eda CSVs removed; source_sha256.json kept). Added business understanding (stakeholders, hockey context, goals, DM-goal table) and three DU analyses; rank example uses 2008, not the 2009 test season.
- Findings (1967/1968-2008): regression-to-mean slope 0.62; last season's luck vs points change r = -0.27 (luckiest quarter -0.24 SD, unluckiest +0.26). Coach changes follow last season's points (Mann-Whitney p = 0.0005; chi-square p = 0.003, bottom third 27.6% vs top 16.4%) but not luck (p = 0.62). PCA PC1 39% defence/goaltending, PC2 20% offence; k-means silhouette low (0.22 at k=2), k=4 used for readability: dominant, defensive, open, weak; open and weak teams change coach more next season (21.4%, 23.9%).
- Implication for modeling: luck should help beat persistence; style features may help coach-change prediction.

## Notebook 2_regression rewrite, task (a) (2026-11-21)
- A colleague's AI-looking version (joblib, ALGOS framework, rubric tags in headings, read missing model_table_v2.csv) was rewritten in the 1_eda style: plain loops, intent -> code -> findings, rubric table at the end, seconds per fit added. Same methods, grids, seed 0 and split (tune 1995-2001, evaluate 2002-2008, test 2009). Original kept only in the session scratchpad.
- Results reproduce the original: final model Lasso (alpha 0.001) on ppg z-score, evaluation Spearman 0.545 vs persistence 0.518 (4/6 seasons, p = 0.56), MAE 0.118; 2009 Spearman 0.540 vs 0.474. Full run 8 minutes without parallelism (user asked about joblib; kept plain loops since under 10 min).
- Notebook 1 decision 10 (3.9 and conclusion) and prd.md now state the split: choices on folds 1995-2001, comparison on 2002-2008.
- Part B, task (c), added as sections 11-16 (conclusion = 17, both tasks). Five algorithms (Poisson GLM, Ridge on log1p, k-NN, random forest, HistGradientBoosting Poisson), median imputation, rule = lowest tuning MAE. Final: boosting, eval MAE 17.39 vs persistence 19.43 (10.5%, 6/6 seasons, Holm p 0.156); 2009 MAE 15.36 vs 17.12, bootstrap gain [0.96, 2.50]. G4 met. Goalies worse than persistence (idea for notebook 4: goalie rule). Exports data/processed/predictions_2009_pim.csv. Full run about 10 minutes.
- Next: notebook 3 (task b, classification) and notebook 4 (feature selection for both regression tasks).
- Speed and prose pass (same day): joblib Parallel only inside tune() / pim_tune() (PYTHONWARNINGS=ignore in setup for the workers); results identical. Cell compute time about 6 min on a Ryzen 9800X3D (tuning cells about 5 min -> 2 min); remaining cost is plain loops (validation curves 82 s, improvement 49 s). Findings shortened from about 4,900 to 2,500 words, same evidence.
- Findings middle version (user worried short text could cost marks): reasoning restored in sections 4, 5, 6, 8, 13, 14; about 3,060 words (109 per cell; notebook 1 has 192 per cell, left as is). Audit of notebook 2: every findings and conclusion number cross-checked against outputs by script; only rounded or derived values unmatched (968 -> about 970, 962 = group sum, 0.066 = difference). README and prd.md now describe notebook 2, its outputs and runtimes.

## Notebook 3_classification rewrite (2026-11-23)
- Colleague's version (custom estimator classes, parallel everywhere, rubric tags, read missing model_table_v2.csv, wrong ROOT path) rewritten in the 1_eda/2_regression style; same methods (7 algorithms, 5 imbalance strategies, SMOTE leak demo, grids, curves, capped-F1 threshold, Friedman/Wilcoxon/bootstrap, overfitting, improvement, odds ratios, tree, 2009). One parallel helper (evaluate_many). Seed 0.
- Added the G2 check (top-quarter share) and grid-search timing; 'career points share' terminology. Selection rule: best pooled tuning PR-AUC, per-season tie-break within 0.005 (user chose option a); with the new feature order boosting is best on pooled alone (0.299 vs tree 0.295), disclosure kept in limitations.
- Results: boosting eval pooled PR-AUC 0.331 vs baseline 0.310 (Friedman p 0.90, bootstrap +0.021 [-0.129, 0.158]); top-quarter share 0.417 (G2 met narrowly); 2009 catches none of 3 changes. Cell compute about 2.3 min.
- Task (c) does not belong in notebook 3 (regression, done in notebook 2). Next: notebook 4.

## Notebook 4_feature_selection & Task (c) improvement (2026-11-23)
- Created, executed and verified `notebooks/4_feature_selection.ipynb` (23 cells: 7 code cells, 3 figures, intent/findings sandwiches, conclusion) using `.venv` (Python 3.12) and `scripts/run_eda.py`.
- Covers inside-fold **filter** (`SelectKBest` with `f_regression`/`f_classif`, `mutual_info_*`), **wrapper** (`RFE`, `SequentialFeatureSelector`), and **combined filter -> wrapper** pipelines for all three tasks (plus a leakage demonstration in Section 1).
- Task (a): `Combined MI(18)->RFE(10) (Lasso)` beats `All 27` on `TUNE` (0.6200 vs 0.6152 Spearman) and matches closely on `EVAL` (0.5404 vs 0.5455, Wilcoxon p=0.562; `Combined f_reg(18)->RFE(10)` 0.5576).
- Task (b): `All 27 (GB)` outperforms all reduced subsets on `TUNE` (0.2992 vs 0.2212) and `EVAL` (0.3315 vs 0.2434).
- Task (c) + Model Improvement: Retaining all 15 features is best, and `HGB 500 (lr=0.05) + Goalie rule` (schedule-scaled persistence for returning goalies) improves MAE over Notebook 2's final model on `TUNE` (20.6540 vs 20.7209), `EVAL` (17.350 vs 17.391), and `2009` (15.219 vs 15.357, Goalie MAE 2.949 -> 2.271).
- Consistency fix (2026-12-01): notebook 4's "Notebook 2" reference was the default boosting model (lr 0.1, 31 leaves), not notebook 2's tuned model (lr 0.03, 300 iterations, 15 leaves), so its 2009 MAE (15.33) disagreed with notebook 2 (15.36). Notebook 4 now uses the tuned model and asserts it reproduces 17.39 (evaluation) and 15.36 (2009); re-executed, task (a)/(b) results unchanged, task (c) winner unchanged.

## Test season 2010 (2026-12-06)
- Teachers released the test season 2010 (Teams, Coaches, Scoring, Goalies without results; new Master rows). Files in hockey_test_data/. Presentation (deadline 6 Dec) needs one extra slide with the predictions; task (c) only for players opening 2010 with PHI (28 players). Feedback on 9 Dec.
- notebooks/5_test_2010.ipynb: appends 2010 to the tables (stint = 1, G = 82), reruns the notebook 1 feature code (rebuilt rows up to 2009 identical to both exported tables), asserts the 2009 results of the final models (0.540, 0.103 / 8 flagged, 15.219), refits on 1967-2009, predicts 2010. Runs in about 10 s.
- 2010 predictions: (a) Chicago, Washington, San Jose, Vancouver, Philadelphia top; Edmonton last. (b) flagged: WAS, NYI, ANA, NAS, TBL, CAR; Washington 0.73 judged an artefact (extreme 2009 offence), kept and disclosed. (c) Flyers: Carcillo 211, Hartnell 114, Shelley 85; total 1,172.
