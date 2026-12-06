# Defence sheet: notebook 5 (predictions for the test season 2010)

## The story in five lines
1. The teachers released the 2010 season without results: teams, opening coaches, player lists and the biographies of new players. We predict it the day before the first game.
2. We add the 2010 rows to the original tables and rerun the feature code of notebook 1. The rebuilt rows up to 2009 are identical to the exported tables (max difference 5e-11), so 2010 gets exactly the same features as the training data.
3. Nothing is tuned on 2010. Each final model first reproduces its 2009 result (Spearman 0.540, PR-AUC 0.103 with 8 flagged teams, MAE 15.219), then it is refitted once on 1967-2009 and predicts 2010.
4. Predictions: (a) Chicago, Washington, San Jose, Vancouver, Philadelphia on top, Edmonton last; (b) Washington, NY Islanders, Anaheim, Nashville, Tampa Bay and Carolina flagged; (c) Flyers led by Carcillo 211, Hartnell 114, Shelley 85 PIM.
5. Washington's 0.73 coach-change probability is very likely an artefact (extreme 2009 attack, outside the training data); we keep it because changing it by hand after seeing it would be an undocumented change to the model.

## Section by section

| Section | What the cell does |
|---|---|
| 1 | Loads the 22 original tables and the 5 test tables into DuckDB, checks that every 2010 team, coach and player connects to the history, then appends the 2010 rows with `stint = 1` and `G = 82`. |
| 2 | Reruns the team feature code of notebook 1 (profile, corrected coaches, tenure, career record, z-scores, cap, indicators) on all seasons and compares the rows up to 2009 with `modeling_table.csv`. |
| 3 | Same for the player table of task (c); in 2010 every listed player is kept because games played is not given. Compares with `player_pim_table.csv`. |
| 4 | Task (a): Lasso (alpha 0.001) on the ppg z-score; 2009 check, then 2010 prediction turned back into points with the 2009 mean and SD; league, conference and division ranks. |
| 5 | Task (b): gradient boosting (100 trees, depth 2, lr 0.1), threshold 0.237; 2009 check, 2010 probabilities, flagged teams and the k riskiest; a check of how unusual Washington is. |
| 6 | Task (c): Poisson boosting (500 iterations, lr 0.05, 31 leaves) plus the goalie rule; 2009 check, prediction for all 979 players, export of the 28 Flyers. |
| 7 | One figure with the three predictions for the slide (`predictions_2010_slide.png`). |
| 8 | Conclusion: checks, predictions, decisions, files and limitations. |

## Code you must be able to explain
- **`UNION ALL BY NAME` (1):** stacks the test rows under the original ones by column name; columns the test file lacks stay empty. `82 AS G` and `1 AS stint` are the only values we add.
- **`(s.GP > 0 OR s.year = 2010)` (3):** the notebook 1 rule "played at least one game" cannot be checked in 2010, so every listed player counts.
- **The comparison with the exported tables (2, 3):** merge on the keys, take the largest absolute difference over every feature and check that the missing cells are the same; `assert` stops the notebook if anything differs.
- **`predict_ppg`, `predict_change`, `predict_pim` (4-6):** train on every season before `season`, predict `season`. Called with 2009 they must give the numbers of notebooks 2-4; called with 2010 they give the test predictions.
- **Back-transform (4):** the model predicts a z-score; `pred * sd_2009 + mean_2009` gives points per game, times 82 gives points.

## Likely questions and answers
- **Why rerun the whole feature code instead of reading the exported tables?** The exported tables stop at 2009, and the 2010 features need the 2009 season profile, which is not exported. Rerunning the same code and checking the old rows match proves the 2010 rows are built the same way.
- **Is setting G = 82 and stint = 1 leakage?** No. The schedule (82 games since 1995) is published before the season, and every test row is the coach or player on opening day.
- **Why refit on 2009 too?** 2009 is now a known season and the most recent one, so it is the most relevant training data. The model choices stay the ones made on 1995-2001.
- **Why is Washington the top coach-change risk?** Its 2009 goals for and shooting % are at the +3 cap and PDO is +2.3; only 2 earlier teams had goals for at the cap, so the trees extrapolate. Of 51 earlier teams after a season with points z > 1.5, only 7.8% changed coach.
- **Why does Philadelphia jump from 18th to 5th?** It was unlucky in 2009 (luck z -1.80) and went deep in the playoffs (series won z +2.48); notebook 1 showed that luck does not repeat.
- **Why are predicted points between 77 and 114 when real seasons go from about 60 to 120?** Shrinkage towards the mean: the model is right on average but cannot pick the extreme teams. The order is the deliverable.
- **What error should we expect?** From the evaluation seasons: about 6 places per team (task a), about one flagged team in three changes coach (task b), about 17 minutes per player (task c).

## Key numbers
| What | Number |
|---|---|
| Test files | 30 teams, 30 coaches, 979 players, 87 goalies, 150 new Master rows |
| 2010 players | 780 played in 2009, 149 rookies, 50 back after a gap; 28 Flyers |
| Rebuilt vs exported tables | max difference 5e-11, same missing cells |
| 2009 checks | Spearman 0.540; PR-AUC 0.103, 8 flagged; MAE 15.219 |
| (a) 2010 top / bottom | Chicago 114 points ... Edmonton 77; Spearman with the 2009 order 0.874 |
| (b) 2010 | prevalence 0.207, k = 6, 6 flagged; Washington 0.732 |
| (c) 2010 Flyers | total 1,172 PIM; Carcillo 211, Hartnell 114, Shelley 85 |
