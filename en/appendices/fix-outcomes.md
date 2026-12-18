# What AI reviewers miss: later fixes of code by AI authors

> First wave. The outcome here is not cleaned of non-defects; the larger sample by vendor is in appendix H.

12.12.2026, corrected 17.12.2026 (what changed - section 8). Continuation of [ai-authors-reviewers-2026.md](ai-authors-reviewers-2026.md). Scripts: `pilot/pairing_matrix.py`, `pilot/targeted_sample.py`, `pilot/fix_outcome.py`, `pilot/fix_analyze.py`, `pilot/clean_outcomes.py`, `pilot/notices.py`, `pilot/review_timing_rebuild.py`, `pilot/vendor_recompute.py`, `pilot/first_wave_extra.py`, `pilot/first_wave_recheck.py`, `pilot/round2_firstwave.py`, `pilot/round3_firstwave.py`. Output: `.out` files with the same names.

## 0. In short

1. **For the Copilot agent, Devin, Claude app and Cursor, only the same-vendor review is noticeable.** Across all of GitHub (January-November 2026, merged PRs): Copilot review is on 27.9% of Copilot agent PRs, and any other AI reviewer on no more than 1%. These are reviews at any time: fewer than half arrive before the merge (section 1). For Devin, Devin "review" is 36%, for the Cursor agent the login `cursor` is 19%, but this includes replies by the agents themselves (section 1). For Jules (only PRs from the bot account; since February 2026 almost all Jules PRs are opened in people's names) it is the other way round: Copilot review 2.9%, its own Gemini 0.5%. Only for Claude Code, which works from people's accounts, are AI reviewers diverse: Copilot 3.2%, Codex 2.3%, CodeRabbit 2.1%, Claude app 0.5%.
2. **GitHub itself does not count an AI comment as a review.** The filter `review:none` gives 95% for merged Claude Code PRs and 96% for the Copilot agent, even though 28% of the latter have a Copilot review. But it also misses some human approvals (section 4).
3. **No difference found between a same-vendor reviewer and an other-vendor reviewer.** The share of PRs whose lines were fixed within 30 days, among PRs with a real review before the merge: Claude Code 14.0% vs 18.5%; Copilot agent 3.7% (1 PR of 27) vs 15.0%. Counting only PRs whose files were changed later: 18.2% vs 23.5% and 4.5% vs 20.8% (section 4a). The sample can only detect a difference of about 2 times. Conclusion: "no difference detected", not "there is no difference".
4. **PRs with AI review are fixed later more often than PRs without it**: OR 1.60 (1.14-2.24) vs PRs with no review or only a human. These data do not show the cause. The simplest explanation is selection: AI reviewers are set up where bugs are looked for and fixed. Within the same repositories the direction is the same, but there are few data (OR 3.8, CI 0.7-20). Counting reviews and the silent 👍 approval, OR 1.57 (1.12-2.21). Without the 128 PRs where the checked files were only documentation, 1.53 (1.08-2.16).
5. **About half of the fixes of AI code are marked as AI, but this is the usual level.** The AI mark is on 51% of fixing commits, on 53% of the other later commits in the sample and on 55% of the other commits to the very same files. No difference is visible (section 5).

6. **Recount 16.12.2026 (section 4a).** For a third of the PRs "with AI review", the AI checked nothing before the merge. Without them the conclusion on vendors is the same: no difference is visible.

The method finds real defects (example - section 2), but the outcome is noisy. Conclusions about vendors needed a sample 4 times larger and labelling of the fixes; this is done in [vendor-grid.md](vendor-grid.md).

## 1. Who reviews whom: all of GitHub (January-November 2026)

Share of merged PRs that have a review by the given AI bot (`reviewed-by:app/...`, search `issueCount`):

| Author | Merged, thousands | Copilot review | Codex review | Claude app | CodeRabbit | Login `cursor` | Devin | Gemini Code Assist | Greptile | `review:none` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Code | 25,497 | 3.2% | 2.3% | 0.5% | 2.1% | 0.3% | 0.2% | 0.5% | 0.5% | 95.2% |
| Copilot agent | 1,082 | **27.9%** | 0.9% | 0% | 0.2% | 0.1% | 0.2% | 0.2% | 0.1% | 96.3% |
| Devin | 211 | 0.4% | 1.1% | 0.3% | 0.6% | 1.1% | **36.2%** | 0% | 1.5% | 89.3% |
| Jules (Google), bot account only | 98 | 2.9% | 0.5% | 0.1% | 0.6% | 0.2% | 0.1% | 0.5% | 0.4% | 89.1% |
| Claude app | 70 | 1.2% | 1.1% | **14.0%** | 0.3% | 0.2% | 0.1% | 0% | 0.6% | 85.6% |
| Cursor agent | 36 | 3.0% | 1.9% | 0.5% | 2.1% | **18.6%** | 0.5% | 0.1% | 1.2% | 86.4% |

Check of the qualifier on PRs created from 1 March to 15 October: for the Copilot agent 206,374 with Copilot review + 532,594 without it = 738,968, i.e. exactly all PRs for this period (the period in the table is longer); a non-existent bot gives 0; 20 of 20 PRs found really have this reviewer.

**Caveat on "self-review".** For Devin and Claude app the author and the reviewer are the same account. A look at 12 PRs of each: for Devin 16 of 38 reviews look like reviews ("Devin Review: No Issues Found" and findings), the rest are agent replies in discussion threads. For Claude app 7 of 41 look like reviews ("LGTM - ..."). So in these two rows real self-review is lower than in the table. The same for Cursor: Bugbot and the agent write under one login. In slice A a `cursor` review is on 24 of 148 merged PRs (16.2%), and a Bugbot report only on 7 (4.7%). Reviews can be separated from replies in the same-vendor cell only for Copilot: the agent and the reviewer there are different accounts.

**Caveat on timing.** The table counts reviews left at any time. In slice A Copilot review is on 130 of 501 merged Copilot agent PRs, but a message arrived before the merge only in 56 (43%), and 12 of them are refusals (quota, "could not review"); one more PR was deleted. A real review before the merge is in 43 (33%). In the targeted sample, in 27 of 71. So the share of Copilot agent PRs that Copilot reviewed before the merge is about 9% (43 of 501), not 28%.

**By month** (`data/pairing_matrix.csv`):

- Copilot review on Copilot agent PRs - 27-29% every month. I did not find out why the share is constant. GitHub [enabled](https://github.blog/changelog/2026-08-27-copilot-code-review-resolution-reasons-and-expanded-capabilities) full automatic review of such PRs on 27.08.2026; before that it was limited, and the share did not change.
- For Devin the share of "Devin review" jumps: 10% in January, 70% in March, 22% in summer, 70% in November. These are product changes (Devin Review).
- For Claude Code the share of any AI review falls: Copilot 8.0% -> 2.0%, CodeRabbit 4.8% -> 1.9%. Gemini Code Assist was 3.2%, since August - 0.03-0.05% (from 900 to 2,813 PRs per month). The flow of PRs grows faster than reviewers are connected.

## 2. Method: fixes of PR lines within 30 days

For each merged PR:

1. Take the PR files (up to 8 largest of the first 80, without lock files, images and builds) and the PR commits. Documentation is not filtered out: 128 of 1,138 PRs in the natural sample consist only of `.md`, `.txt` and similar files (13 fixed), and 79 of 596 in the targeted sample (3 fixed). The recount without them is in sections 3 and 4a.
2. History of these files in the target branch for 30 days after the merge (GraphQL `history`).
3. Fix commits: the title contains fix, bug, hotfix, revert, regression, crash, broken, repair, correct etc.
4. For each (up to 5) - which old lines it deleted or changed (REST patch), and `blame` on the parent of the fix (GraphQL). A match is when the fixed line was last written by this PR (the squash commit or the PR's own commits).
5. Only a full window: merge no later than 30 days before 11.12.2026.

Adjustments in the model: PR size (added lines), repository stars, author group (which agent wrote it; where it is absent, this is stated), clustering by repository (GEE).

**Activity removed from the adjustments (round 3).** Earlier the model accounted for how many times the PR files were changed within 30 days. But a fix is also a change to these files: fixed PRs have a median of 12 later commits, the rest 4, and 23% of all such commits are the fixes themselves. The activity adjustment partly selected on the outcome. Below, all numbers are without it; with it and with activity excluding fixes, they are in `pilot/round3_firstwave.out`, item 12. The conclusions are the same.

**Example of a real match.** `tempoxyz/pympp` #249 introduced rounding cents up: `cents = (int(request["amount"]) + 10 ** (decimals - 2) // 2) // 10 ** (decimals - 2)`. 14 days later commit #252 "fix(stripe): floor crypto PaymentIntent amounts" replaced this with rounding down.

**Outcome precision.** I examined 40 random matches by title. Real defect fixes (crashes, wrong calculations, broken build, reverts) - 25. Partly - 5. Not defects (lint, UI rework, threshold tuning, a feature with the word `patches`) - 10. Precision 62% strict, 75% with partial ones. The labelling was done by one model (Claude), by titles only, not blind; no human checked it. The list of 40 labels was not kept, so these percentages cannot be recomputed.

## 3. Natural sample (slices A and B, all review conditions)

1,138 PRs, 30-day window, no review - random 350 of 1,968. 1,202 PRs were selected, 64 excluded: for 40 the target branch was deleted (outcome unknown), 23 have no code files, 1 has no merge data.

| Condition | PRs | Repositories | Fixed within 30 days | 95% CI | Among active |
| --- | --- | --- | --- | --- | --- |
| No review | 335 | 286 | 16.1% | 13-20% | 18.9% |
| Human only | 299 | 212 | 16.4% | 13-21% | 20.9% |
| AI + human | 109 | 89 | 20.2% | 14-29% | 25.0% |
| Same-vendor AI | 126 | 93 | 23.0% | 17-31% | 27.9% |
| Other-vendor AI | 236 | 167 | 23.3% | 18-29% | 27.6% |
| AI of both types | 33 | 23 | 45.5% | 30-62% | 50.0% |

"Among active" - only PRs whose files were changed at least once more within 30 days.

GEE, odds ratio vs "no review", adjusted for size and stars, without author group: other-vendor AI 1.55 (1.00-2.39), same-vendor AI 1.43 (0.80-2.56), AI + human 1.40 (0.75-2.62), AI of both types 3.11 (1.41-6.84), human only 1.04 (0.62-1.73). "Other-vendor AI" is right on the borderline: p = 0.049, with author group 1.55 (0.99-2.43), p = 0.054. The other groups, except "both types", do not differ from "no review"; with author group 1.65 (0.86-3.19), 1.48 (0.78-2.83), 3.74 (1.50-9.36) and 1.04 (0.61-1.75). All PRs with AI review together - 1.60 (1.14-2.24) with author group, 1.55 (1.12-2.13) without it.

**Why this is not "AI review does harm".** The comparison is not causal. A likely explanation: AI reviewers are set up in repositories that watch quality, and so these repositories also find and fix bugs more often (detection bias). The "AI of both types" group is PRs with a median of 1,332 added lines: large and risky changes attract reviewers by themselves. Within 18 repositories that have PRs with and without AI review, the direction is the same (conditional logit OR 3.84, CI 0.72-20, p = 0.11), but there are too few data: 79 PRs, both outcomes occur only in 7 repositories, and "without AI review" is 33 PRs with a human and only 9 with no review at all.

## 4. Targeted sample: one author, one assigned AI reviewer

Merged PRs created from March to 15 October, up to 10 per month per cell. The reviewer is one of Copilot review, Codex review, Claude app, CodeRabbit, or `review:none`. Seven known bots were excluded via `-reviewed-by:`, but not all: 4 of 477 PRs have a review by one more AI, 25 have at least a message. 662 PRs of 680 were processed (18 have no code files), 620 have a full 30-day window, and of these 24 have the target branch deleted and the outcome unknown. The queries took days 1-14 and 15-28 of each month, so there are no PRs from days 29-31, and 73% of Copilot agent PRs fall on the 14th and 28th (Claude Code 10%): search returns the newest first. The table has 596 PRs. The 42 PRs cut off by the window are the PRs with the longest time to merge.

| Author | Reviewer | Relation | PRs | Fixed | Among active | Median lines |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Code | Claude app | same vendor | 67 | 16.4% | 20.8% | 39 |
| Claude Code | Codex review | other | 63 | 28.6% | 35.3% | 127 |
| Claude Code | CodeRabbit | other | 65 | 13.8% | 18.0% | 72 |
| Claude Code | Copilot review | other | 69 | 8.7% | 11.8% | 52 |
| Claude Code | `review:none` | - | 72 | 8.3% | 10.3% | 24 |
| Copilot agent | Copilot review | same vendor | 71 | 14.1% | 18.2% | 88 |
| Copilot agent | Codex review | other | 73 | 16.4% | 25.0% | 168 |
| Copilot agent | CodeRabbit | other | 69 | 15.9% | 21.6% | 157 |
| Copilot agent | `review:none` | - | 47 | 23.4% | 29.7% | 117 |

- **Same vendor vs other** (active PRs, Fisher): Claude Code 20.8% vs 21.7% (OR 0.94, p = 1.0); Copilot agent 18.2% vs 23.2% (OR 0.73, p = 0.54).
- **With adjustments** (GEE) no reviewer differs from "no review": Claude app 1.35, Codex 1.37, CodeRabbit 0.95, Copilot 0.74; all p > 0.3. The high 29% for Codex review on Claude Code code is probably related to size: the median of these PRs is 2-5 times larger than in the other cells of the same author.
- **Power.** With an outcome of about 20% and 55 vs 99 PRs, the test would detect a difference of 20% vs 39% in 67% of cases. After the recount in section 4a the groups are smaller: for Claude Code 33 and 115 PRs (53% of cases), for the Copilot agent 22 and 72 (36%). Even a twofold effect is easily missed by this sample.
- Humans also appear in "AI cells": a human reviewer is on 11-17% of Claude Code PRs and on 31-57% of Copilot agent PRs; for `review:none` - on 0% and 28%.
- **Dates.** The search took days 1-28 of each month. For the Copilot agent it returned the newest PRs of each window, so 73% of them were created on the 14th or 28th (Claude Code 10%).
- **`review:none` does not mean "nobody looked" and does not even mean "nobody approved".** 13 of 47 such Copilot agent PRs have a human approval before the merge: each time the approver was the person who also merged the PR, and GitHub apparently does not count an approval by the person who launched the agent. Without them and without one PR with a bot review (84 active instead of 95), the conclusion is the same: other vendor 1.41 (0.67-2.94), same 0.97 (0.33-2.86).

## 4a. Recount: only PRs that the AI checked before the merge (16.12.2026)

For 1,081 PRs with an AI reviewer I compared the time and text of the review with the merge (`data/review_timing.csv`, `pilot/vendor_recompute.py`).

| Sample | PRs | Real review before the merge | Before the merge only "limit / skip" | Review only after the merge |
| --- | --- | --- | --- | --- |
| Natural | 537 | 61.3% | 20.1% | 18.6% |
| Targeted | 544 | 68.8% | 8.6% | 22.6% |
| Together | 1,081 | 65.0% | 14.3% | 20.6% |
| Of these, in the fix analysis | 971 | 64.8% | 13.3% | 21.9% |

Another 110 PRs did not enter the analysis: no full window or the outcome is unknown. In the "limit" column, for 14 of 155 PRs even the limit message itself came after the merge.

Silent approvals with a 👍 reaction change almost nothing here: with them, the AI responded before the merge in 65.4% of PRs (`pilot/first_wave_extra.out`).

By reviewer in the targeted sample, the cell's own reviewer made it before the merge: CodeRabbit in 133 of 134 PRs, Claude app in 43 of 67, Codex in 77 of 136, Copilot in 63 of 140. In 13 of them there was also a review by another AI. 7 PRs have no saved data; they count as "too late". The 99% for CodeRabbit is partly a result of selection: the cell was built from formal reviews, and it writes limit messages as a comment. PRs without a review before the merge lived briefly: in the natural sample a median of 14-20 minutes vs 151 minutes for checked ones.

**Same vendor vs other, active PRs where the cell's reviewer made it before the merge** (`first_wave_recheck.out`):

| Author | Same vendor | Other | p (Fisher) | Before the recount |
| --- | --- | --- | --- | --- |
| Claude Code | 18.2% (n = 33) | 23.5% (n = 115) | 0.64 | 20.8% / 21.7% |
| Copilot agent | 4.5% (n = 22) | 20.8% (n = 72) | 0.11 | 18.2% / 23.2% |

**"Active" is selection on what happened after the merge:** the PR files were changed later. A fixed PR is always active, so this selection removes only unfixed PRs and inflates the shares. Across all PRs checked before the merge: Claude Code 14.0% (6 of 43) vs 18.5% (27 of 146), p = 0.65; Copilot agent 3.7% (1 of 27) vs 15.0% (15 of 100), p = 0.19. The conclusion is the same.

Both samples together, GEE: active PRs (418) OR 0.97, interval 0.51-1.82, p = 0.92; all checked (525) 0.96 (0.52-1.77), p = 0.89. No difference is visible, but the interval allows an almost twofold one in either direction. With a marker of which sample the PR comes from, 0.80 (0.42-1.52) and 0.82 (0.44-1.53); without documentation-only PRs 1.00 (0.53-1.87, n = 383). Before round 4 this said 0.96 (0.52-1.79): activity remained in the model. For the Copilot agent 4.5% is 1 PR of 22; no conclusion can be built on it.

**Unchecked PRs vs checked.** Active PRs, vs "no review", natural sample: other vendor 1.91 (1.13-3.23), same 2.04 (0.92-4.54), AI + human 1.63 (0.84-3.18), late review or limit without a human 1.37 (0.78-2.40, p = 0.28). Direct comparison of PRs checked before the merge with the rest: OR 1.48 (0.79-2.76) in the natural sample and 0.72 (0.40-1.29) in the targeted one. Checked PRs could not be distinguished from unchecked ones.

Earlier I called unchecked PRs a placebo: a review after the merge could not affect the PR's code. This is wrong. A late review can itself trigger a fix, and the fix is the outcome. PRs with only a limit message are a cleaner fit: vs checked, OR 0.67 (0.33-1.38) and 1.35 (0.45-4.05). The intervals are wide. These data show neither benefit, nor harm, nor their absence.

## 5. Who fixes AI code

Of the 224 fixed PRs of the natural sample, 121 (54%) have at least one fixing commit with an AI co-author trailer (Claude, Codex, Copilot etc.). By condition: no review 59%, other-vendor AI 56%, AI + human 50%, same-vendor AI 45%, human only 43%, AI of both types 87% (13 of 15).

**Comparison with the background** (`pilot/round3_firstwave.out`, item 4). The AI mark (co-author trailer, in one case the "Generated with" signature) is on 51.2% of 328 fixing commits. The background depends on what it is compared with:

| Other later commits | With AI mark |
| --- | --- |
| All files of the sample, including PRs without fixes | 52.7% of 14,835 |
| Repositories that had fixes | 54.2% of 6,181 |
| The same files that were fixed | 55.5% of 2,711 |

Within one file, averaged over 170 repositories, the difference is +2.0 pp (from -3.5 to +7.4). No difference between fixes and other work is visible. "AI fixes AI" here is a result of the fact that in these repositories AI writes half the commits, not a special loop.

## 6. Limitations

- 16.12.2026: "lines fixed later" also includes defects that the reviewer named before the merge but that were fixed after it. Comparison of vendors on a larger sample: [vendor-grid.md](vendor-grid.md).

- **Added 16.12.2026.** In [reviewer-exit.md](reviewer-exit.md) the same outcome gave a significant effect that disappeared after non-defects were filtered out. The comparisons in this document are made without filtering.
- The outcome is noisy: precision about 62-75%, and fixes that only add lines (ghost commits) are not visible.
- 30 days is a short window; some defects will be found later.
- For PRs merged via rebase with several commits, matches are undercounted: rewritten commits are not in the set of PR commits.
- The search samples are not random; the link between review conditions and the outcome is not causal.
- The labelling of outcome precision (40 matches) was done by one model (Claude) from titles; no human checked it.
- The 5 earliest fix commits per PR are checked. More than five were in 205 of 1,138 PRs (18%) of the natural sample and in 77 of 596 (13%) of the targeted one: there matches are undercounted. File history is cut at 40 commits: this happens in 361 of 11,962 histories (3%).

## 7. Where to dig next

1. **Natural experiment with a change of reviewer** (plan and progress: [reviewer-exit.md](reviewer-exit.md); clarification 16.12: the drop was on 17-22 July). Gemini Code Assist disappeared from Claude Code PRs by August (3.2% -> 0.05%). Repositories that lost or changed their AI reviewer give a "before and after" comparison within one repository, without selection bias.
2. **More data per cell.** About 330 active PRs per cell make it possible to see a 1.5-times difference (20% vs 30%) in 8 cases of 10, 250 in 7. Take "same vendor / other" cells for Codex (OpenAI code with Codex review vs Claude and Grok code with Codex review): one reviewer, different authors.
3. **Labelling of fixes.** Manually or with an LLM and human checking: defect or not, defect class. Then misses can be measured by defect class.
4. **What the reviewer said and what it did not.** For the fixed lines, check whether the AI reviewer commented on exactly those lines before the merge. "Noticed but did not block" and "did not notice" are different misses. This is possible because AI reviewers leave inline comments with line numbers.

## 8. Corrections 17.12.2026

Found by a check of the document by other models; I confirmed each one against the data.

| Before | After | Why |
| --- | --- | --- |
| 1,178 and 620 PRs | 1,138 and 596 | a deleted target branch was read as "not fixed"; the outcome of such PRs is unknown |
| shares 15.9 / 15.9 / 19.5 / 22.1 / 21.7% | 16.1 / 16.4 / 20.2 / 23.0 / 23.3% | same; the shares among active PRs did not change |
| GEE in section 3: OR 1.48-2.37 | 1.42-2.25 | two models were mixed in the text; now the numbers are from one, it is in `fix_natural_analyze.out` |
| review before the merge in 67.4% | 66.4% (round 1), 65.0% (round 2) | the rule for service messages was extended twice (`pilot/notices.py`) |
| OR 0.95 (0.52-1.73), 438 PRs | 0.93 (0.50-1.73), 430 PRs; then 0.97 (0.52-1.80), 419 PRs | same |
| "placebo", "this is selection, not an effect of review" | removed | a late review can itself trigger a fix |
| "AI fixes AI" as a finding | usual level | there was no comparison with the other commits |
| "within 19 repositories with AI review and without review" | 18, "without AI review" | the control is mostly PRs with a human |

**Second round** (`pilot/round2_firstwave.out`; the line about 418 PRs - `pilot/first_wave_recheck.out`, which is the main one: the review by the cell's reviewer is looked up in the snapshot of the PRs themselves).

| Before | After | Why |
| --- | --- | --- |
| `review:none` = no approval or rejection | 13 of 47 have a human approval | the reviews themselves were checked |
| Cursor Bugbot 18.6%, "real reviews" | login `cursor`; Bugbot on 4.7% of slice A | the agent writes under the same login |
| other vendor 22.6%, p = 0.81; 419 PRs, 0.97 | 23.5%, p = 0.64; 418 PRs, 0.96 | the table counted a review by any AI, not by the cell's reviewer |
| late or limit 1.59 (0.92-2.74) | 1.49 (0.85-2.61); AI + human 2.11 | 21 PRs that also had a human fell into the unchecked group |
| "exactly one AI reviewer" | one assigned | 25 of 477 have messages from another AI |
| background 53.4% of 15,500 | 52.7% of 14,835 | the PR's own commits got into the background |
| precision labelled by "one person" | a model, labels not kept | slip |

**Third round** (`pilot/round3_firstwave.out`).

| Before | After | Why |
| --- | --- | --- |
| AI review vs the rest 1.72 (1.22-2.43) | 1.60 (1.14-2.24) | the activity adjustment included the fixes themselves |
| by group 1.42-2.25 and 3.53 | 1.04-1.55 and 3.11 | same; "same vendor" and "AI + human" no longer differ from "no review" |
| "code files" | documentation not filtered out, recount without it | the file selection rule was read |
| 27.9% of Copilot agent PRs reviewed by Copilot | 27.9% with a review, fewer than half before the merge | the review times were checked |
| "53% of commits to the same files" | 53% across the whole sample, 55.5% in the same files | the background was collected over all PRs |
| power for 55 and 99 PRs, "250 per cell" | 33 and 115, 22 and 72; 330 | the groups after the recount are smaller |
| Gemini "since August 0%" | 0.03-0.05% | rounding |
| late or limit 1.49; AI + human 2.11 | 1.37 (0.78-2.40) and 1.63 (0.84-3.18) | activity removed from the adjustments |

**Fourth round** (`pilot/round4_firstwave.out`).

| Before | After | Why |
| --- | --- | --- |
| shares fixed 18.2 / 23.5% and 4.5 / 20.8% without a caveat | these are only PRs whose files were changed; across all 14.0 / 18.5% and 3.7 / 15.0% | selection on what happened after the merge |
| together OR 0.96 (0.52-1.79) | 0.97 (0.51-1.82) on 418 PRs, 0.96 (0.52-1.77) on all 525 | activity remained in the model, although the text said it was removed |
| "other-vendor AI" confidently does not differ | borderline: p = 0.049, with author group 0.054 | the interval bound 1.00 was rounded |
| author group not named among the adjustments | named | omission in the description |
| Copilot before the merge: 56 of 501, 11% | 43 of 501, 9% | refusals were counted as reviews |
