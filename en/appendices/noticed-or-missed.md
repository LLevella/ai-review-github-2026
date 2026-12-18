# Noticed, missed or too late: what the AI reviewer did with defects that were fixed later

16.12.2026, corrected 17.12.2026 (section 6). Direction 2 from [fix-outcomes.md](fix-outcomes.md). Scripts: `pilot/noticed_collect.py`, `noticed_analyze.py`, `noticed_labels.py` (labelling by a model), `noticed_stats.py`, `noticed_nocomment.py`, `noticed_late.py`, `first_wave_recheck.py`. Output: `pilot/noticed_stats.out`, `first_wave_recheck.out`, `round2_firstwave.out`, `round3_firstwave.out`. `noticed_labels.out` still has the numbers from before the PRs with an incomplete window were dropped (209 defects).

## 1. In brief

1. **For 31% of defects the "reviewed" PR was in fact not checked before the merge.** In 18% the AI review came after the merge, in 13% the bot wrote only "limit exhausted" or "review skipped". The metric "has an AI review" counts both.
2. **When the review was in time, the AI named the future defect in 6% of cases (9 of 141), and in another 6% (8) - partly.** These places were not fixed before the merge. In 70% there were comments, but no match with the defect was found; in 18% there were no line comments. This is a lower bound: of the 98 such cases, in 74 the comments are far from the fixed lines (40 in the same file, 34 in another), and only some of them were read. Besides, in 63 of the 103 checked PRs there were more commits after the last AI review: some defects it may simply not have seen.
3. **The AI named 5 more defects correctly, but after the merge.**
4. **That comments gravitate towards defects is not shown.** 15.2% of fixed lines and 9.9% of random lines of the same PR are near an AI comment. This is the mean over 82 PRs with equal weight. The difference is 5.3 pp, bootstrap interval from 0.0 to 10.8, rank test p = 0.41: the lower bound is at zero, the tests disagree. Random lines were taken only if longer than three characters, fixed lines of any length. With the same rule, 14.9% and 9.9%, interval from -0.2 to 10.5, p = 0.55. If all lines are pooled, 10.6% (156 of 1,476) and 9.1% (285 of 3,121).

## 2. Data

197 PRs with an AI reviewer and a full 30-day window whose lines were fixed within 30 days, 285 fixes. By title, 205 look like defect fixes (logic 94, build and configuration 35, reliability 32, interface 29, security 15). The other 80: improvements 34, tests and lint 29, documentation 8, unclear 9. The table is for the 205 defects from 151 PRs; the intervals are bootstrap by PR.

| What the AI reviewer did | Defects | Share | 95% CI | Among those checked before the merge (141) | 95% CI |
| --- | --- | --- | --- | --- | --- |
| There were comments, no match found | 98 | 47.8% | 40-56% | 69.5% | 61-78% |
| The review came after the merge | 37 | 18.0% | 11-25% | - | - |
| Limit or skip instead of a review | 27 | 13.2% | 7-20% | - | - |
| No line comments | 26 | 12.7% | 8-18% | 18.4% | 11-27% |
| **Named this defect** | 9 | 4.4% | 2-7% | **6.4%** | 3-11% |
| **Named it partly** | 8 | 3.9% | 1-7% | **5.7%** | 2-10% |

Of the 37 late ones, 5 were named correctly and 2 partly, but only after the merge.

**The link between the PR and the defect was not checked by hand.** A "defect" here is a pair "PR and fixing commit" (205 pairs, 203 distinct commits): the title says it fixes a defect, and the commit changed lines of this PR. But the lines it changed may be unrelated to the defect. Example: `fix(io): harden HDF5 reads` changed only four lines of the PR's `CLAUDE.md` about version numbers. In 35 of the 205 pairs there is not a single line of production code among the changed lines: only tests (14), documentation (8), comments and blank lines (6), generated files (6), tests with comments (1). If these are removed, 170 pairs from 128 PRs remain. 122 were checked before the merge: named 9 (7.4%), partly 7 (5.7%), not checked before the merge 28.2%. The conclusions are the same. One defect (`mctlhq/seerrsense` #60, a timeout check) was fixed by two commits in a row, and among the 8 "partly" it is counted twice; in the count by production code it is counted once.

**What counts as a defect.** Here the defects include build and interface. Under the stricter rule of the vendor grid ([vendor-grid.md](vendor-grid.md): only logic, reliability, security), 141 defects from 104 PRs remain, of which 96 were checked before the merge: named 6 (6%), partly 7 (7%). The picture is the same.

**The AI did not see the last version.** In 63 of the 103 checked PRs there were more commits after the last AI review and before the merge. Some "missed" defects may have appeared only after the review. I did not check how many.

## 3. Examples

- **Named, not fixed before the merge.** `yieldspace/imago` #362: Copilot wrote that `ureq` is built without TLS and an update over `https` will fail. Fix #395: "enable rustls feature". `tfatykhov/nous` #483: Codex suggested decoding HTML before searching for secrets, and fix #502 did exactly that.
- **Named, deliberately postponed.** `Doezer/Questarr` #1022: the comment was not forgotten but moved to a separate task. So "named" does not mean "ignored".
- **No findings.** `tempoxyz/pympp` #249: Codex - "Didn't find any major issues. You're on a roll"; 14 days later the rounding of cents in a payment was fixed.
- **Too late.** `JaredCH/socialsecure` #430: Copilot wrote, already after the merge, that the "read" mark is not saved on the server; it was fixed right after.

## 4. Late review

40 PRs in this sample went through without a single AI comment before the merge. In 35 of them the real review came later: median 3.1 minutes after the merge (the middle half from 1.7 to 4.3 minutes). In another 4 the bot wrote only about the limit or a skip, and in 1 there was a review before the merge, but it was empty. The PRs themselves lived a median of 6 minutes. These are mostly Copilot review and Codex review. GitHub search `reviewed-by:` counts such PRs as reviewed.

**Scale across all PRs with an AI reviewer** (1,081 PRs from two samples, `data/review_timing.csv`): a real review before the merge was there for 65.0%, only a limit or skip message for 14.3% (for 14 of 155 such PRs even that came after the merge), a review only after the merge for 20.6%. So **a third of the "AI-checked" PRs in these samples were checked by no AI before the merge**. This is a share of the samples, not of all of GitHub.

**Consequence for earlier results.** The vendor comparison was recalculated without such PRs: [fix-outcomes.md](fix-outcomes.md), section 4a. The conclusion did not change; no difference is seen.

## 5. Limitations

- **This is not the reviewer's recall.** The sample consists only of defects that survived until the merge. Defects that the AI found and the author fixed before the merge are not included. That side is measured by Sun et al., ["Does AI Code Review Lead to Code Changes?"](https://arxiv.org/abs/2508.18771): more than 22,000 AI comments and which of them led to changes. One cannot write "AI misses 94% of defects".
- Classes: logic, reliability, security, build, interface are defects; tests and lint, documentation, improvement, unclear are not. Two feature reverts (`Trujillofa/crypto-agent` #132, #133) fell into "unclear", although under the grid rule a revert is a defect. With them there would be 207 defects and 143 checked, and the shares named would be the same: 6.3% and 5.6%.
- The labelling was done by one model (Claude). The defect class comes from titles and commit messages; "named or not" comes from the text of the AI comment and the change in the fix. These 285 fixes have no second rater (unlike the vendor grid).
- "Named" is a lower bound. I read all 51 fixes with a comment nearby, the 47 most similar by text out of the other 182, and another 18.
- Vendors cannot be compared: after filtering, same-vendor review has 32 checked defects, of which 1 is named and 2 partly.

## 6. Corrections of 17.12.2026

Found by a review of the document by other models; I confirmed each one against the data.

| Before | After | Why |
| --- | --- | --- |
| 200 PRs, 289 fixes, 209 defects | 197, 285, 205 | for 3 PRs, 30 days had not passed by the collection date (`data/noticed_window.csv`) |
| named 10 (6.8%), partly 5.5% | 9 (6.4%), 5.7% | same: one named defect was outside the window |
| review before the merge for 67.4% | 66.4% (round 1), 65.0% (round 2) | the rule for service messages was narrow: disabled review, a pause, an exhausted balance were counted as a review (`pilot/notices.py`) |
| "comments barely gravitate towards defects", p = 0.35 | "not shown", p = 0.41 | the interval of the difference barely includes zero |
| late 41, limit 21, no comments 28, checked 143 | 37, 27, 26, 141 | round 2: the rule for service messages was widened; only a real review counts as late |
| "they were not taken into account" | "not fixed before the merge" | in #1022 the comment was deliberately postponed |
| example `cortex-gateway` #16 | removed | this is a type fix, not a defect |
| example `podman-desktop-extension-ai-lab` #4377 | removed | outside the 30-day window |
| late in 39 of 40 PRs | 35 of 40 | round 2: the old count also included service messages |
| 15.2% vs 9.9% without explanation | mean over PRs; by lines 10.6% vs 9.1% | round 2: the averaging method was not named |
| 205 defects without a caveat | 205 pairs, production code changed in 170 | round 3: the changed lines themselves were read |
| gravitation: different rules for the lines | a calculation with one rule added | round 3 |
