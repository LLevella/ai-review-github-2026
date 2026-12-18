# Natural experiment: what changed when the AI reviewer disappeared

> The plan and the deviations are kept as they were; results recomputed 17.12.2026. The analysis includes 178 of 180 repositories and 87 of 90 control repositories.

> 18.12.2026. The "defect" labels are preliminary: the same raters and rules are used here as in the grid, and there agreement with a human on 50 PRs is 66%, kappa 0.35. The check continues.

## 1. The event

Google closed the consumer version of Gemini Code Assist for GitHub: announcement and ban on new installations 18.06.2026, shutdown 17.07.2026; the enterprise version remained ([Google's page](https://developers.google.com/gemini-code-assist/docs/deprecations/consumer-code-review), read through search, not directly). In the data the drop is visible for PRs created from 22.07: 4,772 PRs on 21.07 and 620 PRs on 22.07 (`data/gemini_exit_daily.csv`). By week: 36,580 (15-21.07) and 3,721 (22-28.07); for CodeRabbit in the same weeks 64,757 and 70,986 (`data/gemini_exit_volume.csv`). I have not explained the 4-5 day gap from Google's date.

Why this is valuable: the reviewer disappeared not because the team decided so, but by the vendor's decision. So the selection bias that got in the way in [fix-outcomes.md](fix-outcomes.md) is weaker here. But the shutdown was known a month ahead, and the choice of a replacement is already the team's decision.

## 2. Plan, written 16.12.2026 before data collection

- **Treated repositories:** at least 5 merged PRs before the event and 5 after, Gemini was a reviewer on at least half of the "before" PRs. **Control:** the same with CodeRabbit, without Gemini.
- **Before:** PRs created 01.06-16.07. **After:** 22.07-15.09. The gap 17-21.07 is excluded. PRs from update bots are excluded.
- **Sample:** up to 6 random PRs per repository and period.
- **Outcome:** lines of the PR fixed within 30 days after the merge (`fix_outcome.py`; defects among the fixes found are 62-66% by blind labelling by three models, and whether `git blame` linked the fix to the PR correctly was not checked). The search is incomplete: the 8 largest files of the PR are checked, the last 40 commits per file and the first 5 fixes; only deleted and changed lines are visible. 34.7% of PRs have more than 8 files, 17.0% have more than 5 fixes. The calculation without such PRs is in 3.2.
- **Main analysis:** difference in differences (after x treatment), GEE with clustering by repository, adjusted for PR size.
- **Groups after the event:** no AI reviewer / another AI reviewer / Gemini stayed (enterprise version).
- **Hypotheses.** H1: without a reviewer the share of PRs that get fixed rises. H2: with a switch to another reviewer it does not rise. **Refutation of H1:** the interval for the difference in differences includes 0 or the effect is negative.
- **Second outcome:** the share of merged PRs with no reviewer at all, and time to merge.

### Deviations from the plan, written 16.12.2026 before looking at the outcomes

- Outcomes are collected in two passes: first 3 random PRs per repository and period, then 3 more if there is time. The order is set by a hash of the PR address and does not depend on the outcome. The reason is the GitHub API limit. For precision the number of repositories matters more than the number of PRs within one.
- The control is sampled by a separate process (`reviewer_exit_control.py`) with the same rules, so that both groups grow at the same time.
- If sampling has to stop before the target (180 + 90 repositories), the analysis is done on those collected so far: the order of repositories is random.
- Search returns at most 100 PRs per repository and period, so for the most active repositories this is not the whole period.
- Boundaries of the "after" groups (not set in the plan): Gemini stayed - a Gemini review on half of the "after" PRs or more; replacement - otherwise, if any AI reviewer is present on half or more; no AI - the rest. Script: `pilot/reviewer_exit_analyze.py`.
- **Collection failure, 16.12 from 16:23.** The GitHub API limit ran out, and the script took the error for an empty response: repositories looked "without PRs", outcomes "not fixed". Everything recorded after 16:21 was deleted (`pilot/clean_damage.py`, originals in `pilot/raw/damaged_1620/`), the function was fixed, and collection resumed from the point before the failure. I had not looked at outcomes by group before this. The second pass (PRs 4-6) was cancelled because of the limit; those of them already computed before the failure remain.
- Repositories that GitHub does not return even at 2 PRs per request are skipped, with a record in `pilot/reviewer_exit_sample.log`. For heavy ones the page size was reduced. Control sampling is finished: 90 repositories.

### Written 17.12.2026 after review, results already known

- **What counts as an AI reviewer.** At first any bot message was enough. But the shut-down Gemini itself wrote "the consumer version is closed", and such PRs counted as reviewed by Gemini. The texts of all AI messages in 26,168 PRs were collected (`reviewer_exit_bodies.py`); a review is only what is not a service message (`notices.py`). The group boundaries are unchanged: half of the "after" PRs.
- **The outcome when the base branch has been deleted** is unknown; earlier it counted as "not fixed". 33 PRs excluded.
- **Round 2.** The service-message rule was widened: "connect your account", "a paid plan is needed", "I don't review bot PRs", "task accepted". The plan's "before" condition was sampled on any bot messages; with real reviews 6 of 180 Gemini repositories and 16 of 90 control ones do not meet it. I did not change the sample; the calculation without them is in 3.2. Silent approvals by reaction were collected separately (`pilot/reactions_collect.py`); the calculation with them is also in 3.2.
  
- **Round 3** (`round3_exit.py`). What was clarified: AI reviews count at any time, including after the merge (this is the case for 876 of 9,563 PRs with a Gemini review, 9.2%); a calculation with only reviews before the merge was added to 3.2; "silent approval" is now only 👍 before the merge. Earlier it included ❤️ from RecurseML (136 of 193 PRs with a reaction in the "no AI" group), and that is not a review: it is set 5 seconds after the PR is opened.

## 3. Result (recomputed 17.12.2026 after review rounds 1-4)

**In short: harm from the disappearance of the AI reviewer is not shown.** On the planned outcome, fixes become more frequent relative to the control where most PRs were left without an AI review, but this is borderline significant. When only fixes labelled as defects are counted, no rise is seen. This does not mean there is none: the interval is wide.

Data: 180 repositories where Gemini was on at least half of the PRs before the shutdown (in 16 of them it stayed), and 90 control repositories. The analysis includes 178 and 87: the rest have computed PRs in only one period. 1,911 PRs. Scripts: `pilot/reviewer_exit_analyze.py` (plan), `reviewer_exit_checks.py`, `reviewer_exit_labels.py`, `reviewer_exit_external.py`, `reviewer_exit_round2.py`, `round3_exit.py`, `round4_experiments.py`, `round4_experiments2.py` (after the plan), outputs in `*.out`.

### 3.1. By plan: PR lines fixed within 30 days

| Group after the shutdown | Repositories: sampled / in model | Before | After | Difference in differences vs control, OR (95%) | p |
| --- | --- | --- | --- | --- | --- |
| Control (CodeRabbit) | 90 / 87 | 23.4% | 16.7% | - | - |
| **All that had Gemini (main analysis)** | 180 / 178 | 20.9% | 19.4% | 1.41 (0.85-2.34) | 0.18 |
| No real AI review on most PRs | 88 / 88 | 21.0% | 21.9% | 1.77 (1.00-3.13) | 0.049 |
| Another AI reviewer present (56 of 76 had it before the shutdown too) | 76 / 74 | 21.3% | 17.4% | 1.14 (0.59-2.20) | 0.71 |
| Gemini stayed | 16 / 16 | 18.5% | 15.6% | 1.18 (0.48-2.89) | 0.72 |

By the written rule the main analysis **did not confirm H1**: the interval includes 1. It estimates the event as a whole, while H1 itself is about repositories without a reviewer. There the answer depends on the scale: on the odds ratio the lower bound is 1.002 (this is with the independence working correlation, the statsmodels default, which I did not specify in the plan; with exchangeable 1.74 (0.99-3.04), p = 0.055, and for a logit with clustering 1.77 (0.999-3.14), p = 0.050), while the difference in percentage points, +8.2 (from -0.2 to +16.7), includes 0. The plan says "the interval for the difference in differences includes 0", so by the literal rule H1 is not confirmed here either.

**H2 (a replacement protects) cannot be tested on these data.** The "another AI reviewer present" group is mostly not a replacement: in 56 of 76 repositories other AIs together reviewed at least half of the PRs even before the shutdown (at least one such review was in 74). 20 repositories crossed the half-of-PRs line, 19 entered the model: OR 0.54 (0.20-1.49) versus 1.51 (0.72-3.14) for the 55 where a second reviewer was already present. This counts all reviewers together, not one at a time: an entirely new reviewer took at least half of the PRs in 6 of these 19 and in 7 of the 55. In the "no AI" group a second reviewer was present earlier in 16 of 88; after the shutdown other AIs reviewed 10 to 49% of their PRs, and in 15 of 16 at least one of the earlier ones remained. Without them OR 2.10 (1.17-3.76), on defects 1.23 (0.61-2.50).

**What the corrections changed.**

| Rule | No AI | Other AI | Gemini stayed | OR "no AI" |
| --- | --- | --- | --- | --- |
| Any bot message (first version) | 57 | 88 | 35 | 2.46 (1.33-4.53) |
| Without service messages (round 1) | 77 | 87 | 16 | 2.07 (1.17-3.67) |
| The same, wider rule (round 2) | 88 | 76 | 16 | 1.77 (1.00-3.13) |

The stricter the definition of a real review, the weaker the result. The repositories that moved from "other AI" to "no AI" were not left with no reviews at all: real reviews are there, but on fewer than half of the PRs, and earlier service messages pushed them over the threshold. The earlier sentence "12 replacements turned out to be only limit messages" is wrong.

### 3.2. Checks outside the plan

| Check for the "no AI" group | OR (95%) | p |
| --- | --- | --- |
| Only the first 3 PRs of each repository and period | 1.73 (0.92-3.25) | 0.09 |
| Against those with another AI | 1.49 (0.81-2.75) | 0.20 |
| Active PRs (activity includes the fixes themselves, i.e. it partly selects on the outcome) | 1.80 (1.02-3.16) | 0.043 |
| Adjusted for stars and people | 1.83 (1.03-3.25) | 0.039 |
| Without the largest 10% of PRs | 2.25 (1.23-4.12) | 0.008 |
| "Before" condition on real reviews (245 repositories, 1,759 PRs for all groups) | 1.99 (1.08-3.67) | 0.027 |
| 👍 before the merge counts as a review (group of 84 instead of 88) | 1.66 (0.94-2.93) | 0.083 |
| Both last conditions together | 1.87 (1.01-3.44) | 0.046 |
| Groups only by reviews before the merge (93 / 71 / 16) | 1.75 (0.99-3.08) | 0.053 |
| The same plus the "before" condition on reviews before the merge (not met by 23 of 180 and 16 of 90) | 1.86 (0.98-3.53) | 0.057 |
| Control only where CodeRabbit also reviewed at least half of the PRs after (63 of 90) | 1.92 (1.04-3.53) | 0.037 |
| PRs with no more than 8 files (805 PRs) | 2.34 (1.03-5.31) | 0.042 |
| Without three repositories where, after the shutdown, reviews were written by bots not on my list | 1.89 (1.07-3.35) | 0.029 |

- **Main analysis** with the "before" condition on real reviews: 1.61 (0.93-2.80), same conclusion; counting only reviews before the merge - 1.56 (0.88-2.74). On defects the OR of the "no AI" group in the calculations with the other "before" condition, with 👍 and with reviews before the merge ranges from 0.99 to 1.28; all intervals include 1.
- **Where the fix search is not truncated (round 4).** On PRs with no more than 8 files, the main analysis gives 2.05 (0.98-4.30), p = 0.057, defects 1.35 (0.60-3.03). If PRs with more than 5 fixes are also removed - 4.22 (1.37-13.04), on defects 2.56 (0.72-9.10). The second selection is partly on the outcome, and few fixes remain in the control there (12.5% -> 3.2%), so I do not draw a conclusion from it. But it shows that "the main analysis did not confirm H1" also depends on the incomplete search. On defects the intervals include 1 here too.
- **The "no AI" group is defined by a list of bots, and the list is incomplete.** In the saved snapshots (3 PRs per repository and period) reviewer bots not on the list appear in 8 of 321 PRs of this group after the shutdown, in three repositories: pullfrog, indent, gitar, codacy. Without them 1.89 (1.07-3.35), on defects 1.05 (0.53-2.07).
- A false date of 27.06 gives no effect: 0.82 (0.31-2.14), but the interval is wide.
- **Did not hold: the per-repository count.** Comparing mean changes per repository, the difference is 6.3 pp, a permutation test gives p = 0.19, and the 95% interval is from -3.1 to 15.2 pp.
- **The difference comes from the control, not from a rise without Gemini.** Within the no-AI repositories there is no rise: conditional OR 0.98 (0.63-1.51). In the control the share of fixes fell from 23.4% to 16.7%, conditional OR within repositories 0.52 (0.33-0.82). The conditional OR is computed on the 58 repositories of each group where the outcome changed, so their ratio is not equal to 1.77. In the GEE model itself the same comparisons give 1.05 (0.72-1.54) and 0.60 (0.39-0.91). A similar but non-significant drop is seen in "another AI present" (0.69, 0.44-1.10) and "Gemini stayed" (0.67, 0.23-1.93). The control's drop is only in fixes that are not defects: 11.6% -> 5.2%; defects 11.9% -> 11.4%. I do not know why; "repositories with CodeRabbit would have changed the same way" is an assumption, not a fact.
- **The control also lost its reviewer (round 4).** In 27 of 90 control repositories CodeRabbit reviewed fewer than half of the PRs after Gemini's exit; in 21, any AI did. I had not checked this before. Without these 27: main analysis 1.53 (0.89-2.65), "no AI" 1.92 (1.04-3.53), on defects 1.04 (0.49-2.20). Same conclusion. The drop is there both where CodeRabbit stayed (23.1% -> 15.7%) and where it became rare (24.2% -> 19.1%).
- **Not seen on defects.** All 389 collected PRs with a fix were labelled without knowledge of the group and period: 258 with a defect, 131 without. One label per PR: if there are several fixes (117 PRs, 549 "PR and fix" pairs in total), a defect counts when it is in at least one title. The sheet had up to 3 titles per PR, each up to 95 characters: for 6 PRs not all titles were included, for 38 (including them) at least one was missing or cut. Because of this at least one defect was missed (`DelegoLabs/Delego#74`). If all 10 such PRs with a different label are counted as defects, "no AI" 1.10 (0.55-2.18), same conclusion. The analysis includes 384 PRs, 254 with a defect.
- 2 PRs have an observation window shorter than 30 days; without them the main OR is 1.42 instead of 1.41, and the subgroup numbers are the same.

| Outcome | No AI: before / after | Control: before / after | OR (95%) | p |
| --- | --- | --- | --- | --- |
| Defect, rater Claude | 15.5% / 14.1% | 11.9% / 11.4% | 0.99 (0.50-1.96) | 0.98 |
| Defect, rater GPT-6.3-Astra | 14.2% / 12.9% | 12.5% / 11.4% | 1.06 (0.53-2.12) | 0.87 |
| Defect, rater Gemini 4 Neon | 15.2% / 13.2% | 13.5% / 11.4% | 1.10 (0.56-2.18) | 0.78 |
| Not a defect (CI, documentation, tests, style, interface, unclear) | 5.5% / 7.7% | 11.6% / 5.2% | 3.61 (1.34-9.72) | 0.011 |

External raters were added 17.12.2026; the rule was written before their labels: the conclusion holds if the interval includes 1 for both. It holds. Agreement of rater pairs on "defect or not" on the 384 analysis cases is 87, 89 and 94%; kappa on all 389 is 0.71-0.87. Claude is most often the one left alone: in 36 of 389 cases GPT and Gemini agree against it. By majority vote OR 1.06 (0.53-2.11).

### 3.3. Second outcome by plan

| Group | PRs without a reviewer: before / after | Reviewed by a human: before / after | Hours to merge: before / after |
| --- | --- | --- | --- |
| Control | 21.4% / 23.5% | 28.4% / 27.3% | 1.4 / 2.6 |
| No AI | 9.2% / 71.0% | 17.1% / 17.7% | 0.4 / 0.4 |
| Another AI present | 3.7% / 13.3% | 13.9% / 14.0% | 0.9 / 1.1 |
| Gemini stayed | 3.3% / 1.1% | 76.0% / 74.6% | 14.1 / 19.4 |

Over all collected PRs, not only the 1,911 with an outcome. Shares are means over repositories, time is the median of repository medians. "Reviewer" here is a human with a review or an AI with a real review. The rise from 9.2% to 71.0% **partly follows from the definition**: the "no AI" group gets the repositories where a real AI review is on fewer than half of the PRs. Also, "before" is understated: reviews after the merge also count. If only AI reviews before the merge are kept, in the same 88 repositories 24.1% of PRs were without a reviewer before and 72.0% after (the time of human reviews was not collected). If reviews and 👍 before the merge are counted, 84 repositories remain in the group, and the share without a reviewer after is 70.6%. Two other numbers are substantive: there are 88 such repositories of 180 (49%), and the share of PRs reviewed by a human did not change in them.

### 3.4. What can and cannot be claimed

- Can say: after the shutdown, in 88 of 180 repositories (84 if 👍 before the merge is counted; 93 if only reviews before the merge are counted) most PRs were left without an AI review, and people did not make up for it: a human reviewed 17% of PRs before and 18% after. The change is +0.6 pp, 95% bootstrap over repositories -2.2...+3.8, in the control -1.2 (-4.1...+1.7); computed on 18.12.2026, after the analysis (`pilot/reviewer_exit_human_ci.out`).
- Cannot say: "without an AI reviewer there were more defects" or "the AI reviewer is useless". The interval 0.50-1.96 allows both.
- Cannot say: "replacing the reviewer protects" or "does not protect": only 19 repositories in the model crossed the half-of-PRs line, and not all of them changed reviewer.
- The "after" groups are the teams' decision, not a lottery. Labels were assigned from titles.
- A lesson for method: the outcome "a commit with the word fix" can itself create a significant result. For a third of the PRs with a match (131 of 389) it is not a defect or is an unclear case, and these are unevenly distributed. The same applies to the numbers in [fix-outcomes.md](fix-outcomes.md).
