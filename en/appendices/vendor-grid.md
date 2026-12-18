# The "author x reviewer" grid: does a reviewer from another vendor help

> The plan and the deviations are kept as they were; the results were recalculated on 17.12.2026.

> 18.12.2026. The "defect" labels are preliminary: agreement with a human on 50 PRs is 66%, kappa 0.35. The check continues. Details in appendix L.

## 1. Plan, written on 16.12.2026 before data collection

Earlier comparisons ([fix-outcomes.md](fix-outcomes.md), section 4a) are weak: after cleaning, 22-39 PRs remained per "same vendor" cell, and the properties of the author and the reviewer are mixed with the vendor match itself.

- **Authors (by the trace in the PR):** Claude Code (signature in the description), Codex (branch `codex/`, without a Claude Code signature), Copilot agent (account). **Reviewers:** Claude app, Codex review, Copilot review, exactly one of them; PRs with CodeRabbit, Gemini and Cursor are excluded.
- **8 of 9 cells:** the Copilot agent + Claude app pair almost does not exist (70 PRs on GitHub).
- **Sampling:** merged PRs created 01.03-10.11.2026, random time windows, at most 2 PRs per repository in a cell. PRs from earlier samples are excluded, so this is a replication on other PRs (the repositories partly overlap, see section 2). Only PRs where the reviewer gave a real review **before the merge** (not a rate-limit message) are included.
- **How PRs are taken from a window (clarified in round 4):** the search returns the first 30 PRs in its own sort order, and up to 8 of them are chosen at random. A window is one hour; for the two rare cells, 8 and 12 hours. If a window has more than 30 PRs, the rest cannot get into the sample.
- **Target:** 330 PRs per cell, about 250 of them active.
- **Outcome 1 (primary):** the PR's lines were fixed within 30 days (`fix_outcome.py`). **Outcome 2:** the same, but the fix is a defect by the labelling. I label the fix headlines without seeing the author and the reviewer.
- **Main analysis:** outcome ~ same vendor + author + reviewer + log(size), GEE clustered by repository. The "same vendor" effect is the interaction, cleaned of the fact that one author makes mistakes more often and one reviewer works in different projects.
- **Hypothesis H1:** with the same vendor, fixes are more frequent (OR > 1). **Refutation:** the upper bound of the interval is below 1.5 - no noticeable harm; an interval that includes both 1 and 1.5 - no answer.
- **Robustness checks:** only active PRs, with adjustment for activity; only PRs without human reviewers; without the largest 10% of PRs.
- **Descriptive:** defect classes by cell. I do no significance tests by class; there is not enough data for that.

### Deviations from the plan, written on 16.12.2026 before looking at the outcomes

- From one time window I take up to 8 random PRs instead of 3: otherwise collection is too slow. The first roughly 320 PRs were collected under the old rule. The limit "at most 2 PRs per repository in a cell" is unchanged. A restart takes a new random seed.

### Additional checks, written on 16.12.2026 after the main result but before collecting their data

The main result is known by this point: for all fixes OR 1.13 (0.92-1.38), for labelled defects OR 1.35 (1.05-1.73), and the whole second effect comes from one cell, Codex x Codex. So these are post hoc checks: they can weaken the conclusion but cannot make it confirmed.

1. **Second rater.** A separate agent sees only the headlines, in a different order, and the description of the classes. It does not know the hypothesis, the groups or the first rater's labels. I compute the agreement (kappa) and repeat the analysis with its labels and on the cases where both agree.
2. **Negative control.** For each grid PR I take a merged PR **from the same repository and the same author agent**, created within 45 days, that no AI reviewer looked at (`grid_control.py`, up to 200 per cell). The reviewer did not act on them. If the "same-vendor effect" is there too, it is a property of the projects, not of the review. I fit the same equation on the control and the interaction "same vendor x was reviewed". Decision: OR on the control not lower than on the main data - the effect is explained by the project mix. OR on the control about 1 and the interaction with p < 0.05 - an argument for a real effect. Anything else - no answer. Weakness: a PR without review in such a project may itself be different (smaller, more urgent); I adjust for size.

3. **Found or missed** (written on 16.12.2026 after the control, before collecting the comments). The whole Codex x Codex difference lies in the first day after the merge. For the 331 grid defects I take the reviewer comments made before the merge and the lines that the fix changes (`grid_flagged.py`). "Flagged" means the same file and a distance of at most 10 lines. The outcome "missed" is a defect with no flagged spot. If the Codex x Codex effect exists only for the "flagged" ones, it is a debt of unaddressed comments, not reviewer blindness.

4. **Did the reviewer name this exact defect** (written on 16.12.2026 after check 3, before the labels). Line proximity does not prove this. All 247 cases with a comment in the same file are read by an independent agent: it sees the text of the fixes and the comments, and does not see the author, the reviewer, the distances or the hypothesis (`grid_named_sheet.py`). The same analysis: "named" (yes) and "not named" (all other defects). The conclusion of check 3 holds only if the Codex x Codex effect sits in "named".

The numbers in this section are those known at the time of writing. The current numbers are in sections 2 and 3.

## 2. Results (recalculated on 17.12.2026 after review rounds 1-4)

2,640 PRs were collected, 330 per cell. After cleaning, **2,444 PRs from 1,992 repositories** were counted: 552 have a fix, and 316 of them have a defect by the labels of rater 1. There is one label per PR: the 552 PRs are 810 "PR and fix" pairs, 168 PRs have several fixes, and a defect counts if it is in at least one headline. For 20 PRs the headline text was shortened: for 15 to 120 characters per headline, for 9 to 330 for all of them together, for 4 both. Without them, Codex x Codex for the four raters is 2.17-2.36 instead of 2.12-2.32. Scripts: `pilot/grid_analyze.py`, `grid_break.py`, `grid_raters.py`, `grid_extra.py`, `grid_external.py`, `grid_control_clean.py`, `round3_grid.py`, `round4_experiments.py`, `round4_experiments2.py`, `round4_labels.py`; the outputs are in `.out` files with the same names.

| Outcome | "Same vendor" OR | 95% interval | p |
| --- | --- | --- | --- |
| 1, primary: all fixes | 1.14 | 0.92-1.41 | 0.22 |
| 2: labelled defects | 1.41 | 1.09-1.83 | 0.009 |

**By the rule from the plan:** for the primary outcome the upper bound 1.41 is below 1.5, so by this outcome there is no noticeable harm from a same-vendor reviewer. The margin is small, and there are two caveats:

- **The plan's checks for the same outcome:** active PRs with adjustment for activity 1.03 (0.83-1.29) (activity also counts the fixes themselves, i.e. it partly selects on the outcome; the main models do not include it); without the largest 10% 1.14 (0.91-1.44); without human reviewers 1.18 (0.93-1.49), i.e. right at the bound.
- **The outcome is measured with error.** A defect is present in 57-64% of PRs with a found fix (blind labelling, four raters); whether `git blame` linked the fix to the PR correctly was not checked separately. If the errors did not depend on the vendor pair, they would pull the OR towards 1, and the true effect could be larger than the measured one. The rule applies to the measured outcome, not to "harm in general".
- **The fix search is incomplete, and unevenly so (round 4).** The 8 largest files of the PR were checked, the last 40 commits per file and the first 5 fixes; only deleted and changed lines are visible. 36.9% of PRs have more than 8 files: from 22% in the Claude Code x Copilot pair to 48% in Codex x Codex. So the measurement error does depend on the pair. With adjustment for the number of checked files and fixes 1.11 (0.90-1.38), defects 1.40 (1.07-1.82), Codex x Codex 2.29 (1.35-3.90). On 1,232 PRs without truncation: all fixes 1.29 (0.87-1.90), defects 2.03 (1.22-3.38), with the other raters 1.54-1.80; Codex x Codex 5.26 (1.89-14.59), with the other raters 3.63-4.77. This selection partly goes by the outcome, and there are few events in it, but the upper bound of the primary outcome on it is above 1.5.

- **Outside the plan: without one of the authors.** Without Claude Code 1.28 (0.97-1.70), without Codex 1.09 (0.63-1.91), without the Copilot agent 1.09 (0.82-1.44). In the first two cases there is less data, the upper bound is above 1.5, and there is no answer.
- **Shared repositories.** 106 PRs from 65 repositories are also in the first wave (the PRs themselves do not repeat). Without them 1.17 (0.95-1.45), defects 1.46 (1.12-1.90), Codex x Codex 2.45 (1.45-4.15).

For defects the interval excludes 1 but includes 1.5: an effect is possible.

Share of PRs with a later defect fix (rater 1):

| Author / reviewer | Claude | Codex | Copilot |
| --- | --- | --- | --- |
| Claude Code | **14.4%** (291) | 12.2% (320) | 10.5% (314) |
| Codex | 12.0% (259) | **20.1%** (319) | 9.8% (315) |
| Copilot agent | no data | 13.1% (312) | **11.1%** (314) |

### What the cleaning on 17.12.2026 changed

The review found the data errors; I checked each one against the raw responses (`pilot/clean_outcomes.py`, `grid_analyze.py`):

1. **96 PRs without a real review.** Claude app wrote "configured for manual triggering", "PR from a fork, automatic review is disabled", "review paused". The plan requires a real review, so these PRs were removed (`grid_excluded.csv`, 95 of them in the Claude column).
2. **57 PRs with a deleted base branch.** GitHub returned an empty answer, and the script read this as "not fixed". The outcome of such PRs is unknown; they are excluded. In the control there are 62 such PRs.
3. **13 PRs merged on 16.11.2026 and later** (round 2); the date cutoff was taken with a margin. 12 of them have an observation period shorter than 30 days, one (`cammy#1`) has 30 days and 7 hours; with it there are 2,445 PRs, all fixes 1.14 (0.92-1.40), defects 1.40 (1.08-1.81), the conclusion is the same.

| | Before cleaning | After round 1 | After round 2 |
| --- | --- | --- | --- |
| PRs in the analysis | 2,602 | 2,457 | 2,444 |
| All fixes, OR | 1.13 (0.92-1.38) | 1.14 (0.92-1.41) | 1.14 (0.92-1.41) |
| Defects, OR | 1.35 (1.05-1.73) | 1.41 (1.09-1.82) | 1.41 (1.09-1.83) |
| Codex x Codex, defects | 2.11 (1.28-3.50) | 2.26 (1.35-3.78) | 2.26 (1.35-3.78) |

The conclusions did not change.

### "Exactly one reviewer" is not fully met

Sampling excluded other reviewers by formal GitHub reviews and did not see reviews in ordinary comments or reactions. By the PR snapshot and by the reactions (`pilot/grid_competitors.py`, `reactions_collect.py`), in **143 of 2,444 PRs (5.9%)** another reviewer from the plan's list showed up before the merge (most often Codex or CodeRabbit), and counting any second AI reviewer, including Greptile and Sourcery, there are 207 such PRs (8.5%). Two more PRs had only a 👍 from Greptile; with them there are 209, and the numbers below are the same.

| What is excluded | PRs | All fixes | Defects | Codex x Codex, defects |
| --- | --- | --- | --- | --- |
| Nothing (main table) | 2,444 | 1.14 (0.92-1.41) | 1.41 (1.09-1.83) | 2.26 (1.35-3.78) |
| Second reviewer from the plan's list | 2,301 | 1.13 (0.91-1.40) | 1.40 (1.08-1.82) | 2.25 (1.33-3.79) |
| Any second AI reviewer | 2,237 | 1.15 (0.93-1.43) | 1.48 (1.13-1.93) | 2.41 (1.41-4.12) |

### Attempts to break the defect result

These were devised after the result became visible, except for the checks from the plan.

- **One cell.** Codex x Codex: OR 2.26 (1.35-3.78). Without it OR 0.90 (0.50-1.60). In the same kind of separate models, Claude 1.64 (0.86-3.09), Copilot 1.37 (0.75-2.50), neither significant. Whether Codex differs from the common effect of the two other pairs is unclear: 2.76 (0.85-8.95), p = 0.09; with the other raters 3.0-3.8, p from 0.02 to 0.05. These are deviations from the sum of the author and reviewer effects. Direct comparison within one author: Claude 1.25 (0.81-1.93), Codex 1.91 (1.27-2.87), Copilot agent 1.01 (0.62-1.65). The data do not show a general "same-vendor effect". **For all fixes** Codex x Codex does not stand out: 1.40 (0.92-2.15).
- **Checks from the plan:** active PRs with adjustment for activity 1.30 (1.00-1.69); without human reviewers 1.54 (1.15-2.07); without the largest 10% 1.39 (1.05-1.84).
- **Project mix.** With adjustment for stars, comments, people, time to merge, month and activity, "same vendor" gives 1.27 (0.98-1.66), Codex x Codex 1.96 (1.16-3.30). Activity is measured after the merge, so adjusting for it may also take away part of the effect; without it 1.31 (1.01-1.70) and 1.99 (1.19-3.33).
- **One PR per repository**, 200 random samples: median OR 1.43, p < 0.05 in 93% of the samples. Large repositories do not create the effect.
- **The Codex column consists of PRs where Codex had already found something.** Codex almost always publishes the formal GitHub review, on which the sampling was built, only with inline comments: without them 0.6% of its PRs, Claude 25%, Copilot 31%. If there are no comments, it leaves a comment "Didn't find any major issues" or only a 👍 reaction. Such PRs did not get into the Codex column. If only PRs with inline comments are kept for all three, Codex x Codex 2.43 (1.41-4.20), "same vendor" 1.46 (1.12-1.92).

- **Who the author "Codex" is (round 4).** It is identified only by the `codex/` branch (without a Claude Code signature), and such a branch is also used by people and by other tools. A link to a Codex task is in 15% of 893 PRs (in none since October), the word "codex" in the description, title or commits in 43%, in the Codex x Codex pair in 53%. Only PRs with this word: Codex x Codex 1.98 (1.04-3.77); only PRs without it: 2.40 (1.26-4.55). So the effect does not rest on the marked PRs alone, but the authorship of the rest is not confirmed.

### Raters

Four independent raters saw only the headlines: two Claude agents, GPT-6.3-Astra and Gemini 4 Neon. The plan and the decision rules were written before the labels of the external models: `pilot/EXTERNAL-RATERS-PLAN.ru.md`.

| Labels | Defects | "Same vendor", OR | Codex x Codex, OR | Without Codex x Codex, OR |
| --- | --- | --- | --- | --- |
| Claude, rater 1 | 316 | 1.41 (1.09-1.83) | 2.26 (1.35-3.78) | 0.90 (0.50-1.60) |
| Claude, rater 2 | 346 | 1.38 (1.08-1.77) | 2.32 (1.41-3.81) | 0.76 (0.44-1.33) |
| GPT-6.3-Astra | 338 | 1.32 (1.03-1.70) | 2.12 (1.27-3.52) | 0.75 (0.43-1.32) |
| Gemini 4 Neon | 353 | 1.38 (1.07-1.77) | 2.20 (1.34-3.61) | 0.84 (0.48-1.46) |

Agreement on "defect or not" on the 552 analysis fixes is 87-95% in all pairs, kappa 0.72-0.89. All three vendors at once agreed in 84% of cases, all four raters in 83%. Three reviewers (Codex, Claude, DeepSeek), without the first rater's labels, labelled the same 200 random cases (`pilot/reviewer_labels/`): agreement with the four raters 88.5-92.0%, kappa 0.77-0.84; for Codex 89.5-91%, kappa 0.79-0.82. With their labels on these 200, Codex x Codex ranges from 2.15 (1.28-3.61) for Codex to 2.41 (1.43-4.05) for Claude. **By the written rule, Codex x Codex remains a hypothesis:** the lower bound is above 1 for both external raters.

**What the labels do not remove.** Everyone sees the same text. Among the fixed Codex x Codex PRs, 77% are called defects, in the other cells 49-62% (rater 1). If after a Codex review fixes are more often described as defects, this will affect any rater, and by the outcome without labelling the cell does not stand out. This can only be checked on the code itself.

The first two raters agreed in 89.5% of cases (kappa 0.78), but in one cell, Codex x Codex, the agreement is weaker, kappa 0.65 (computed before the cleaning). Earlier there was a note here about an error in item 292; it is wrong (both raters assigned `defect`) and has been removed.

## 3. Why Codex x Codex stands out (recalculated on 17.12.2026 after review rounds 1-4)

All checks here were devised after the main result. The rules were written before the data of each check, but this is a search for an explanation, not a confirmation.

### 3.1. Negative control: the question remains open

The idea: take PRs of the same repository and the same agent that the AI reviewer did not see. If the Codex x Codex pair stands out there too, the cause is the projects, not the review.

**In the Codex column this idea was not carried out.** Sampling checked reviews and comments, but Codex often responds only with a 👍 reaction. I collected the reactions for all PRs (`pilot/reactions_collect.py`):

| Control column | PRs | With 👍 from Codex | Of them before the merge |
| --- | --- | --- | --- |
| Codex | 523 | 381 (73%) | 221 (42%) |
| Claude | 231 | 15 (6%) | 12 |
| Copilot | 401 | 15 (4%) | 10 |

So in the Codex column the earlier comparison was mostly not "with review vs without review" but "Codex found comments vs Codex found nothing".

Control: 1,321 PRs collected, 1,213 with a known outcome, 1,155 have a "cell and repository" pair in the cleaned grid. 105 defects. Scripts `grid_control*.py`, main table - `grid_control_clean.out`.

| Defects, Codex x Codex | Control, OR | Difference between grid and control, OR | p |
| --- | --- | --- | --- |
| The whole control, as before | 0.70 (0.30-1.63) | 3.23 (1.26-8.30) | 0.015 |
| Without PRs with an AI reaction before the merge (906 PRs) | 0.68 (0.26-1.82) | 3.29 (1.14-9.54) | 0.028 |
| Without PRs with any reaction from known AI bots (739 PRs) | 0.71 (0.21-2.46) | 3.14 (0.84-11.84) | 0.09 |
| The same, Codex column only before 06.10.2026 (713 PRs) | 0.87 (0.23-3.24) | 2.58 (0.64-10.37) | 0.18 |
| **The same, without PRs where an AI review was found on reading (652 PRs, round 3)** | 0.95 (0.24-3.69) | **2.37 (0.56-10.00)** | **0.24** |
| Direct comparison within Codex PRs, control of 713 PRs | 1.62 (0.57-4.55) | 1.16 (0.38-3.50) | 0.80 |

**Why only before 06.10.** In early October Codex almost stopped giving 👍: in the Codex column of the control the reaction is on 381 of 497 PRs merged earlier and on none of the 26 merged later (`reactions_calendar.out`). In the openai/codex repository there is issue 55511 (20.10) about the same breakage "since about mid-October"; its author saw it on GHE.com, and on 27.10 another user wrote in the same thread that they see something similar on github.com. The date 06.10 comes only from our data. The absence of 👍 after this date does not mean there was no review, so such PRs cannot be considered clean. If the grid is also taken only before 06.10: 2.51 (0.61-10.29). Found in the second review round; the date was chosen from the data.

**Hidden AI reviews in the control (round 3).** Sampling excluded known bots by a list. I scanned the messages of all 1,321 control PRs by keywords and read the disputed ones (`round3_grid.py`, list - `grid_control_ai_seen.csv`). In 90 PRs there was an AI review before the merge: in 71 this is stated directly, in 19 it is very likely. It came through `github-actions`, through the project's own app or from a human's account ("Reviewed by Claude Code"). In the control of 713 PRs, 61 such PRs remained, 3 of them in the Codex x Codex cell. The list is a lower bound: I did not read messages without keywords, and I did not run such a search in the grid itself.

**Pair matching.** After the exclusions some PRs lost their pair, so I recalculated on the remaining pairs only. The difference for Codex x Codex: 3.89 (0.75-20.36) on 857 grid PRs and 693 control PRs with a shared cell and repository, 4.46 (0.82-24.24) on 691 exact pairs; without hidden reviews 4.03 (0.68-23.84) on 632 pairs. The lower bound is below 1 everywhere.

In all rows except the first, the grid is taken without PRs with a second reviewer from the plan (2,301 PRs). The difference is a deviation from adding up the effects of the author, the reviewer and "was reviewed", not "the risk grew 3 times".

**Conclusion: the control does not answer the question.** In the cleanest control, 29 PRs and 6 defects remain for the Codex x Codex pair. The point estimate is smaller than before, and the interval includes 1. By the rule of the plan, an interaction with p < 0.05 is needed; there is none: "anything else - no answer". The explanation "it is just such projects" is neither refuted nor confirmed. The earlier conclusion "an argument against the project mix" is withdrawn.

What else is known about the control (all numbers are for the whole control, before excluding reactions):

- For all "same vendor" pairs: control 0.72 (0.45-1.16), difference 1.95 (1.16-3.27). With GPT labels the difference is 1.76 (1.06-2.91), with Gemini labels 2.09 (1.26-3.45). On the control of 713 PRs by rater 1: 1.97 (0.97-4.00), p = 0.06; on exact pairs 2.34 (1.01-5.41), p = 0.046; without hidden reviews 1.75 (0.84-3.63), p = 0.13, on exact pairs 1.92 (0.79-4.64), p = 0.15. So for the general "same vendor" effect too, the answer depends on the selection method: **no answer**.
- The model from the table with adjustment for activity: "same vendor" 1.76 (1.04-2.98), Codex x Codex 2.82 (1.08-7.35). Only PRs of 20-1000 lines: 2.02 (1.09-3.74) and 2.83 (0.90-8.83). For all fixes 1.34 (0.90-2.02) and 2.02 (0.94-4.38).
- Direct comparison within Codex PRs: 1.91 (1.27-2.87) with review, 0.97 (0.51-1.83) in the control, difference 1.97 (0.96-4.05), p = 0.06.
- Control PRs are smaller: median 73 lines vs 212. The clarifications of the rules for the control labels ("hardening", "scrolling") were given only to the second Claude rater.

**What the 👍 shows** (descriptive; this check was not planned). In the Codex column of the control, defects were later fixed in 8.7% of PRs with a 👍 and in 12.7% without a reaction. In the grid, where Codex left comments, Codex x Codex has 20.1%. This is consistent with a simple explanation: PRs with reviewer comments more often contain something that will be fixed later. These data cannot separate it from the "same-vendor effect".

### 3.2. When and where fixes happen

- The Codex x Codex excess is visible in the first day after the merge: OR 3.11 (1.60-6.04), later 1.32 (0.63-2.78). Without PRs that have fixes on both sides of this boundary, the ratio is larger: 3.47 (1.15-10.44) for rater 1, 2.29-3.02 for the others, p from 0.04 to 0.12. This calculation was made after the result, so it does not change the conclusion. **That these numbers differ is not shown (round 4):** in one model their ratio is 2.35 (0.83-6.66), p = 0.11; for the other raters 1.80, 2.34 and 2.05, p = 0.25, 0.10 and 0.15. Earlier this said "concentrated". The timing is taken from the earliest fix. 46 defects have fixes on both sides of the boundary; without them 4.63 (2.14-10.01) and 1.33 (0.63-2.81).
- In the control there is no first-day excess: 0.50 (0.16-1.62). But the caveats from 3.1 apply to this control.
- A reviewer comment no further than 10 lines from the fixed spot: OR 5.58 (2.30-13.55). The other defects: 1.29 (0.71-2.34). With thresholds of 3 and 25 lines and with "the same file" the picture is the same.
- **Fixed in round 2.** Earlier the distance was computed to any line of the fixing commit, even if the PR did not write it. Now it is computed only to lines that belong to the PR by blame (`grid_flagged_blame.py`). The previous numbers: 5.82 and 1.03.
- **A caveat to this check.** Only a PR with inline comments can be "flagged", and Codex almost always has them. If only PRs with comments are taken: 5.23 (2.17-12.58) and 1.41 (0.73-2.71). The previous 5.50 and 1.13 were computed before the distance was fixed.

### 3.3. The same by text: did the reviewer name this exact defect

The checked defects are those where the reviewer had a comment in a file that the fixing commit touched: 218 of 316 (by the stricter count of section 3.2, only the PR's own lines, 186). The other 98 were counted as "not named" automatically: 38 have no inline comments at all, 60 have them, but in other files, and the defect could have been named there. I did not read these comments or the overall review text.

**The sheet was made three times, because the review found errors in it twice.**

1. The first sheet was not blind: co-author signatures in 77 of 247 pairs, Claude model names in 33. It was split between two Claude agents. On the 24 pairs of the main Claude session the agreement with them is poor: 79%, kappa 0.32.
2. In the second sheet (GPT and Gemini), service lines remained in 25 pairs, `unclear` was silently counted as "not named", and the defects of 22 PRs that were found only by GPT (3), only by Gemini (11) or by both (8) were counted as "not named" without being read. In addition, 92 of the 218 PRs have several fixes, and "named" was counted even if the comment was about the build and another commit fixed the defect.
3. The third sheet (`grid_named_sheet3.py`, rules written before the labels): all defects of any of the four raters, 265 PRs with the found fixes (up to 5) and the first 20 comments in the same file (2 PRs had 33 and 22, 15 were skipped); only a fix of wrong program behaviour counts; signatures removed. Claude, GPT and Gemini labelled it with the same prompt. Below, the numbers are from the third sheet only. It is not blind to the reviewer: the Codex comment format remained in 118 of its 120 PRs, and of Gemini's 16 `unclear` labels in Codex x Codex, in 6 cases Claude and GPT both put "yes". Comments are truncated at 900 characters, and unevenly: at least one is truncated in 26 of 59 PRs reviewed by Claude, in 7 of 86 reviewed by Copilot and in none of the 120 reviewed by Codex. Fix messages are truncated at 1,500 characters: in 20, 14 and 22 PRs. This may inflate "named" for Codex.

On the 263 analysis PRs (446 fixes, 724 comments), rater pairs agree on "yes or other" in 94-97% of cases (kappa 0.78-0.90), and on "yes or partly" in 87-94% (0.65-0.85). Relabelling of almost the same sheet by the same Claude and GPT gave the same "yes or other" decision in 97.3% and 98.1% of cases, and the same label out of four in 95.1% and 96.2%. In four PRs the defect was labelled wrongly (only tests or CI were fixed, or it was a branch merge). Without them, the OR for not-named defects is 1.52, 1.55 and 1.85 instead of 1.57, 1.60 and 1.90 (Claude, GPT, Gemini); the conclusion is the same.

Line proximity overstates: 33% of defects (104 of 316) are near a comment, while by text 11-15% are named, 13-23% with partial ones.

| Codex x Codex, defect **not named**, OR | Strict ("yes"), `unclear` = not named | Strict, without `unclear` | Lenient ("yes" or "partly"), `unclear` = not named | Lenient, without `unclear` |
| --- | --- | --- | --- | --- |
| Claude | 1.57 (0.91-2.70) | 1.41 (0.81-2.46) | 1.67 (0.94-2.97) | 1.48 (0.82-2.67) |
| GPT | 1.60 (0.92-2.77) | 1.45 (0.82-2.54) | 1.72 (0.97-3.06) | 1.55 (0.85-2.81) |
| Gemini | 1.90 (1.11-3.24) | 1.55 (0.88-2.75) | 1.83 (1.07-3.14) | 1.48 (0.83-2.64) |

The defect is defined by the labels of rater 1 (316 cases); the model decides only "named or not". If one model makes both decisions, the picture is the same: OR 1.37-1.91, and the lower bound is above 1 again in 2 cases of 12 (`grid_named3.out`).

**By the written rule, the question is not settled:** the lower bound must be above 1 for all three raters at both thresholds and with both counting methods, and it is above 1 only for Gemini and only if `unclear` is counted as "not named". `Unclear` occurs more often precisely in the Codex x Codex pair: for Gemini 16 of 58 vs 14 of 205, so the counting method matters. For named defects the OR is from 3.2 to 11 with 36-73 events: the lower bound is above 1 in all calculations, but the intervals are very wide.

### 3.4. What can and cannot be claimed

- Can say: by the measured 30-day outcome there is no overall noticeable harm from a same-vendor reviewer (OR 1.14, upper bound 1.41).
- Can say: after Codex PRs where Codex left comments, fixes called defects appear more often, and in the first day this is visible for all four raters. That there is no excess later is not shown.
- Can say: some of these fixes are reviewer comments with which the PR was merged and which were fixed later. So "the lines were fixed later" mixes a missed defect with one that was found but not fixed before the merge. This also concerns studies # 6 and # 9.
- Cannot say: "in unreviewed PRs of the same projects this is not seen". Most PRs of this control column were silently approved by Codex; there are too few clean PRs.
- Cannot say: "Codex is blind to Codex's errors". Whether the effect remains for not-named defects is not settled; the effect itself lies in one cell of eight, was found post hoc and is not visible in the outcome without labelling.
- A hypothesis for new data: Codex as a reviewer of Codex PRs more often names defects that are later fixed. For other vendors there is no data for this.
- This can be checked as follows: a new sample of Codex x Codex and Codex x Copilot that includes PRs with a single 👍 (hence PRs before October 2026), full texts, labelling by the code and not only by the headline, and the outcome "defect not named" set in advance.
- **A lesson for the method:** silent approval by a reaction is visible neither in reviews nor in comments. Any sample of "PRs without AI review" for projects with Codex is wrong without checking reactions. After early October 2026 even that does not help: in our control, not one of the 26 PRs from that time has a 👍.
- **A second lesson:** a list of known bots does not find reviews published by `github-actions`, a home-made app or the human themselves. In the "no AI review" control, 90 of 1,321 PRs (7%) were found this way.
