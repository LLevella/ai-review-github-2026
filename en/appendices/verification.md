# Checking the conclusions: evidence and refutations

12.12.2026, recalculated twice and corrected 17.12.2026 (what changed - section 5). Each conclusion of two early documents (not published) I tried to refute with a separate check. Scripts and data are in pilot/ (not published; the published tables are in data/). Recalculation of 17.12: `team_recheck.py`, `team_code_recheck.py`, `black_recheck.py`, `black_ci_recheck.py`, `round3_early.py`, `round4_early.py`, output - in the `.out` files of the same names.

## 1. Summary

| Conclusion | Check | Verdict |
| --- | --- | --- |
| `authorAssociation` leaks from the future | Searched for the authors' merged PRs before the sample window | **Confirmed**: for 154 of 159 authors no earlier merge was found |
| 84% of agent PRs are "solo" - an effect of agents | Human PRs in the same repositories | **Refuted.** These are mostly one-person projects |
| In team projects, PRs from agent accounts are less often approved by an outside person | Paired comparison by repository, adjustment for size, search for who gave the agent the task | **Confirmed, but weaker than it seemed.** Approval by a person who did not open the PR, did not ask for it and did not write its commits: 19% vs 43% of PRs, OR 0.29 (0.14-0.58); averaged over projects 35% vs 49%, p = 0.06; without Devin, no difference is seen across projects. The earlier gap of 9.6% vs 38.1% mostly reflects who merges (section 2.2) |
| PRs were merged onto a moved base | Recalculation by CI time | **Confirmed**: 45% after the CI start, with the same files 33% |
| A moved base breaks main | Share of red main with and without a moved base | **Not confirmed**: by CI time 2 of 24 vs 6 of 49, p = 1.0; on a larger group with a rough measure 11.2% vs 14.3%, p = 0.45 |
| For 18 PRs the merged patch differs from the PR patch | Comparison without context lines | **Refuted**: 16 of 18 are a `patch-id` artifact |
| "Green PR, red main" - the PR did not check everything that main checks | Own push runs, the build matrix at the time of the merge | **Confirmed for builds**: 49 of 392. In 22 a wheel build failed that the PR did not have; in 14 - tests on `windows-11-arm`, in 13 - other |
| For newcomers CI runs only after approval | First attempt of each run, the author's earlier merges | **Confirmed**: CI waited for approval for 29 of 30 PRs by authors who had no merges in the data by the CI start, and for 1 of 43 others. Counting at the time the PR was opened, 29 of 32 and 1 of 41 |
| The agent detector catches junk | Read all 25 "weak" matches | **Refuted**: 24 of 25 are explicit statements about AI |
| Agents weaken tests and CI | Signals in diffs, agent vs human | **No differences found**, the intervals are wide. Weakening of checks: 4.4% vs 3.4% of PRs (p = 0.78); counting additions beyond removals, 9 of 226 and 2 of 116, no conclusion (section 3) |

## 2. Details

### 2.1 `authorAssociation` (psf/black)

- **Check.** 206 PRs labelled CONTRIBUTOR from 159 authors who had no earlier merge in the window. For each author I searched for merged PRs in black before their first PR in the window.
- **Result.** Such a merge was found for only 5 of 159 authors (6 of 206 PRs). For the other 154 no earlier merges were found, so they most likely got the CONTRIBUTOR label later. One exception is one author (2 PRs): this author has no merged PRs at all, yet has the label.
- **Size of the distortion.** On the same 452 PRs: by label, 7.8% merged (NONE) vs 92.3% (CONTRIBUTOR); by merges before the PR was opened, 61.8% vs 92.3%. The gap of 84.5 pp shrinks to 30.5. On all 510 human PRs: 62.3% vs 94.6%, a gap of 32.3 pp.
- **Caveat.** 9 merged PRs from 8 authors stayed with NONE, although for 7 of 8 the squash commit is linked to the account. So the field does not reduce to the rule "was a PR merged": GitHub's mechanism is opaque.
- Data: `pilot/contrib_prior_merges.txt`.

### 2.2 "Their own maintainer" - the main correction

- **Check.** For all 197 repositories from the agent sample I collected merged PRs created 15.10-10.12.2026 (some merged on 11.12), from agents and from humans. I compared within one repository. On 17.12 I took the type of each account from GitHub again: earlier, 60 bots (Greptile, Prow, Mergify and others) were counted as humans, because GraphQL returns the login without `[bot]`.
- **Refutation.** The "solo" share for agents and for humans is the same in 96 of the 124 repositories that have PRs of both kinds (in 93 it is 100% for both). "Solo" here means no more than one person. These are mostly personal projects (90 of 96; the other 6 are team projects). The 84% figure describes repositories, not agents. If we count PRs with exactly one person, the share is the same in 64 of 124 repositories, higher for agents in 25 and lower in 35 (the human author also counts).
- **What survived.** 42 repositories had at least two human authors; 32 of them also had agent PRs. These 32 team repositories are what I compare:

| Whose account | PR | Independent approval (not the author and not the one who merged) | Any human approval before the merge | A person took part, other than the one who opened and the one who merged |
| --- | --- | --- | --- | --- |
| Agent | 226 | 4.0% | 56.2% | 10.2% |
| Human | 698 | 32.5% | 44.6% | 34.1% |

  Before round 4 the last column was called "a third person took part", and that is wrong: for an agent PR the one who opened it is not a person. At least two people are visible in 4.4% of agent PRs and in 51.7% of human PRs, at least three in none and in 7.9%. By repository, each with equal weight: independent approval 9.6% vs 38.1%, Wilcoxon p = 0.001, n = 32. With adjustment for PR size and clustering by repository (GEE), OR = 0.08, 95% CI 0.03-0.22.
- **This gap mostly describes who merges (round 3).** Humans merged 476 of their own 698 PRs themselves, the agent account merged 1 of 226. If a person merges their own PR, then anyone who approved is already "not the author and not the one who merged". If someone else merges the PR, that person's own approval does not count under this rule. Among PRs merged by someone other than the author, no difference is seen: on average over 28 repositories 10.4% for agents and 8.1% for humans, p = 0.95, OR 0.55 (0.17-1.77).
- **Who gave the agent the task.** The fairer question is whether someone outside approved the PR. For 180 of 226 agent PRs the requester is visible: named in the description ("Requested by", 59 PRs) or listed as the commit author (121). The requester merged the PR in 109 cases. Only the requester approved in 78, someone else in 25 (14%).

| Approved by an outside person | Agents | Humans | Averaged over repositories | OR adjusted for size |
| --- | --- | --- | --- | --- |
| Did not open the PR, did not ask for it and did not write its commits; all PRs | 43 of 226 (19.0%) | 301 of 698 (43.1%) | 35.0% and 49.1%, p = 0.06 | 0.29 (0.14-0.58) |
| Same, only PRs with a known requester | 19 of 180 (10.6%) | 273 of 556 (49.1%) | 22.6% and 51.5%, p = 0.002 | 0.11 (0.05-0.27) |
| Same, all PRs, without Devin | 23 of 132 (17.4%) | 177 of 549 (32.2%) | 32.2% and 36.6%, p = 0.38 | 0.39 (0.16-0.92) |

  The table rows cover 32, 26 and 23 repositories: those with PRs of both kinds are taken. Unlike the earlier rule, here an approval by the one who merged the PR also counts, if that person is an outsider: for agents the only outside approver was the one who merged in 36 of 43 cases, for humans in 79 of 301. Where the requester is not visible, the one who merged could have been the requester, so 19% is an upper estimate.

  **How reliable this is (round 4).** The requester is named in the description in only 59 PRs, and all of them are from Devin: the requester merged 49 personally, was the only approver of 49, and there are no outside approvals. In another 121 I took the commit author (60, 29 and 19). In 46 PRs the requester is not visible, and 24 approvals there are counted as outside ones, although the requester could have given them. If the missed agents are added: with Capy 55 of 244 (22.5%), OR 0.36 (0.16-0.80); with Capy and SonarQube Agent 59 of 265 (22.3%), OR 0.35 (0.16-0.76), by repository 33.1% and 49.1%, p = 0.048. Without Devin, with them, 0.57 (0.20-1.63) and 0.54 (0.20-1.48): no difference is seen. Over all PRs together the gap is there in all three table rows; averaged over projects it is solid only with a known requester. The commit author is not always the requester, but where both signs are present, they matched in all 49 PRs. In another 10 PRs with a named requester the commits have only the agent account. At first I counted 40 matches of 59: the script took the agent accounts `devin-ai-keycard` and `cursor-agent` (type `User`) for humans. In another 5 Claude PRs the requester is named by a Slack name, without a login; they stayed in "not visible".
- **The agent list was incomplete.** It did not include Capy: 18 PRs in one of the 32 projects, 12 of which the earlier rule counts as independently approved. But all 18 were merged by Capy itself, and in these 12 exactly one person is visible, the same one who approved: perhaps that person also gave the task. With Capy the earlier measure gives 8.6% vs 32.5%, OR 0.19 (0.05-0.73), and without Devin it is no longer significant: 0.34 (0.07-1.61). Another 13 human PRs are signed by Capy as co-author; then 341 of 698 PRs have agent traces.
- **What this does not mean.** Some human approval is not rarer for agent PRs in this sample (56% vs 45%), but the difference is not shown: OR 1.53 (0.71-3.29). Besides, it comes from Devin: 94 of 226 PRs, 89% approved. Without Devin, OR 0.84 (0.43-1.67). Usually the same person approves and merges, and often it is the requester. This matters: according to Agarwal et al. ([arXiv 2607.07980](https://arxiv.org/abs/2607.07980)), whether the person who launched the agent is counted as independent decides whether the share of independent review comes out higher or lower than for humans.
- **Agent account or agent code: they cannot be separated.** 328 of 698 human PRs (47%) have visible agent traces. An outsider approved 135 of them (41.2%) and 166 of 370 without traces (44.9%): OR 0.86 (0.43-1.74); together with the 13 PRs signed by Capy, 40.5% and 45.7%, OR 0.81 (0.39-1.65). Under the earlier rule: 33.5% of such PRs were independently approved and 31.6% without traces: OR 1.09 (0.54-2.23). No difference found, but the interval allows a twofold difference in either direction. This is not a comparison of the same people: only 20 of 172 authors have PRs of both kinds. For 19 of them, in the same repository, 15 of 70 PRs with traces and 40 of 135 without them were independently approved. There are few data.
- **Conclusion.** In team projects, PRs opened by an agent account are less often approved by a person who did not take part in that change. Often the only approval is from the one who gave the agent the task. The earlier phrase about "without a second person 3 times more often" is removed.
- **What is already known.** Duma et al. ([arXiv 2605.02273](https://arxiv.org/abs/2605.02273)) compared the review of agent PRs and human PRs within the same repositories: some review exists for 71% of agent PRs and 65% of human PRs, and human review is missing almost equally often: 69.9% and 69.2%. The composition differs: among PRs with review, 8% of agent PRs and 25% of human PRs were checked only by humans. Agent PRs with no review at all predominate (61%) in another, broader sample. Peralta et al. ([arXiv 2605.22534](https://arxiv.org/abs/2605.22534)): 79% of 364 merged agent PRs have no visible comment cycle. Canelas dos Santos et al. (MSR 2026, [artifact](https://zenodo.org/records/18341679)): agent PRs are merged automatically more often than human PRs. Manji ([arXiv 2610.28683](https://arxiv.org/abs/2610.28683)), one startup: 71 of 263 merges (27%) rested only on an approval that the agent sent through the tech lead's account. What is new here is narrower: a paired comparison within 32 team repositories, the agent account and the human account with agent traces taken separately, and the requester's approval taken separately.
- **Limitations.** Search returns up to 40 PRs per repository; in 28 of 32 repositories the sample hit this limit, so 48% of the PRs were created on 08-10.12. The gap is there both for fast merges (within 6 hours, an outsider approved 15.8% vs 30.3%) and for the rest (25.7% vs 63.2%). Review outside GitHub is not visible.
- Data: `pilot/raw_solo_control.json`, `pilot/team_recheck.csv`, `pilot/team_recheck.out`.

### 2.3 Moved base and "diff overlay noise" (psf/black)

- **Moved base.** 73 of 80 random PRs that still have CI runs of the final commit. Other commits landed in main after the run was created in 48% of PRs (in the same files 37%), after its actual start in 45% (33%), after the last start in 37% (27%). The first estimate (54% and 39%, from the commit date) was inflated, but the conclusion holds.
- **No harm found.** By the time of the actual CI start, 73 PRs: main was red in 2 of 24 cases after a moved base in the same files and in 6 of 49 without it, Fisher p = 1.0. On all PRs with a known outcome, the moved base can be determined only by the commit date (this measure is inflated): 18 of 160 (11.2%) and 34 of 238 (14.3%), p = 0.45 (before round 4 this included two PRs where the same files changed before the last commit). Without builds that the PR did not have, 12 of 162 and 18 of 236, p = 1.0.
- **Diverging patches are a tool artifact.** `git patch-id` takes context lines into account. A comparison of only the changed lines (`diff -U0`) showed: 16 of 18 match, only the context differed. In the remaining two (#5134, #5118) part of the PR's change was already in main by another path (for example, the version update `v2.3.0 -> v2.3.1`). So this is duplicated work, not an edit during the merge.
- Data: `data/black_moved_base_recheck.csv`, `pilot/black_merge_gap.csv`.

### 2.4 CI in psf/black

- **"Green PR, red main".** By the combined commit status there are 62 such cases. By its own push runs on main - 49 of the 392 PRs for which these runs were kept. Of the other 13, in three only a foreign run is red, and 10 have no own runs on main, so nothing can be said about them. Among green PRs, 36 have no runs on main, and 27 of them were merged in March (among all 450 merged - 52 and 29): it seems GitHub deleted the old runs. Another 6 of these 36 (11 of 52) were merged into a branch other than main. This is the result of the last attempt. For three more PRs (#5080, #5129, #5257) the main run failed and passed after a rerun; with them, 52 of 392.
- **What was checked is not what was merged.** From February to 31.10.2026 a push to main built all wheel variants, while a PR built only two or three (`pypi_upload.yml` at the merge commit). In 22 of 49 cases what failed was exactly a build that the PR did not have, and nothing else. Such failures occur every month from March to October. On 01.11.2026 the project (#5616) started to build in main the same short matrix as in PRs, and since then there have been no red mains: 0 of 93 vs 49 of 299. The same PR also changed the tests (Python 3.10 removed), so this zero alone does not prove that the matrix is the cause; the proof is the 22 examined builds. It does not follow from this that the PR itself introduced a defect: the build could have failed for an external reason. But the PR is green not because everything was checked.
- **Tests on `windows-11-arm`.** Another 14 cases, all in September and October. The PR ran the same test matrix, so this is a candidate for flaky runners; I did not examine the logs. No "episode" is seen in the overall share: 22.09-30.10 14.3% (20 of 140), before 22.09 18.2% (29 of 159), p = 0.43.
- **The other 13:** tests on other platforms, docker, fuzz, diff-shades, an unknown job.
- **Attribution trap.** Confirmed: in 40 examined PRs (39 red SHAs in main) there are 564 runs, of which only 275 were triggered by the push itself. The rest are `workflow_run`, schedule, dependabot.
- **Merge queue** is not used in black: none of the 13 workflows runs on `merge_group`.
- Data: `pilot/black_main_own_runs.csv`, `pilot/black_recheck.out`.

### 2.5 Agent detector (psf/black)

- 75 human PRs with strict traces (`Co-authored-by: <agent>`, "Generated with Claude", `codex/` branches). Another 25 have only "weak" words. I read all 25: 24 are explicit statements ("AI disclosure: OpenAI Codex assisted with..."), one (#5100) just mentions tools. In total 99 of 510 human PRs.
- **Broader search (round 3).** The words "AI assistance", "Made-with" and other tools found another 23 PRs. I read all of them: 22 say directly that AI helped. In total 121 of 510, by quarter 25.5%, 18.1%, 16.4%, 30.3%. No steady growth is seen this way either, but the share depends on which words are searched for.
- **In the main history the traces almost vanish.** Of 80 merged PRs with traces (first detector), the trace remained in the squash commit for 39: of 47 traces in commits, 39 survived; of 25 in the description and 8 in the branch name, none. An analysis of main alone will see about half.
- By quarter 23%, 16%, 14%, 24% (11 of 47, 13 of 83, 21 of 152, 54 of 228): no growth of the share over the year is seen; the number of PRs grows.
- There is no AI disclosure policy in the black repository or in `psf/.github`. Disclosure is voluntary, so 99 is a **lower bound**.

## 3. New findings

1. **`run_attempt > 1` in GitHub Actions is most often not a rerun.** 34 of 73 PRs in black had runs with an attempt number greater than 1. In 30 of 34 the first attempt is `action_required`, and all workflows were repeated at once: CI was waiting for maintainer approval. A rerun after a failure happened in 5 PRs, in one of them (#5433) after the approval. This is an almost exact sign of a newcomer: CI waited for 29 of 30 PRs by authors without earlier merges in the data and for 1 of 43 others (without bots, 1 of 35). GitHub does not show outsiders the exact repository setting. Anyone who repeats the group's work on rechecks (Maipradit et al. ASE 2023, Brus et al. ASE 2025) on GitHub Actions data via `run_attempt` risks taking approvals for rechecks. By author label, CI waited for approval for COLLABORATOR in 0 of 7 PRs, for CONTRIBUTOR (the label itself comes from the future) in 28 of 64, for NONE in 2 of 2. Another 4 CONTRIBUTOR PRs had only a rerun after a failure.
2. **"Agent reviews agent" - a single claim.** In black PR #5732 the author writes that "another Codex agent reviewed the diff". The review itself is not in the data. Real pairs of "agent and reviewer from the same vendor" are in [ai-authors-reviewers-2026.md](ai-authors-reviewers-2026.md).
3. **The independent review signal is a property of the team, not of the platform.** In personal repositories "solo" is about 100% for everyone, and comparing agent with human there makes no sense. A study of agent PRs must stratify the sample by team size, otherwise it averages two different populations.
4. **No differences in the handling of tests were found, but there are few data.** 32 team repositories, 226 PRs from agent accounts and 215 from humans (from a random sample of 300 PRs). Touch tests: 50% for agents, 58% for humans, OR 0.81 (0.43-1.53). Change source code without tests: OR 1.43 (0.78-2.63). Touch CI: 0.50 (0.22-1.14). Weakening of checks (`continue-on-error`, `noqa`, `@ts-ignore`...) is added by 10 of 226 agent PRs (4.4%) and 4 of 116 human PRs without agent traces (3.4%), p = 0.78. Earlier I highlighted OR 3.23 (1.02-10.21), but it appears only with the size adjustment: without it 1.30 (0.63-2.66), with a different model structure 2.34 (0.56-9.85), without the PRs signed by Capy 3.15 (0.99-10.09). 7 of the 14 cases are from one repository. **If we count only PRs where more such lines were added than removed** (9 of 226 and 2 of 116, p = 0.35), agents are higher in three models computed outside the plan: 2.36 (1.03-5.45) without size, 6.01 (1.24-29.25) with a different structure, 7.55 (1.79-31.84) with size. In round 3 I computed this but did not put it into the text. There are only 11 events; with so few, these intervals are unreliable. Bottom line: no conclusion, but "no differences" cannot be written either. Removing asserts and adding skips are too rare for a conclusion. For 49 of 441 PRs the patch is truncated, equally for agents and humans; 85 PRs of the old sample were not included (projects without agent PRs, or a machine account). These data do not allow saying "agents are no worse in code".

## 4. What this changes

- **The hidden finding remains, but narrower.** Not "agent code is not checked", but "the only approval of an agent PR is often given by the one who gave the agent the task". The next step is the same: link this to later fixes and reverts (RQ2 of the early plan).
- **"What was checked is not what was merged" is a confirmed mechanism,** but not because of a moved base; it is because of the different CI matrix in PRs and in main.
- **"Diff overlay noise" has weakened as a topic.** A moved base is frequent, but no harm is seen in black, and the patch divergences turned out to be an artifact. This is still a good example of a tool trap (`patch-id` and context), not a finding.

## 5. Corrections of 17.12.2026

Found by a review of the document by other models; I confirmed each one against the data.

| Before | After | Why |
| --- | --- | --- |
| independent approval 13.6% vs 40.2%, OR 0.10 | 9.6% vs 38.1%, OR 0.08 | bots were counted as humans; approvals after the merge were counted too |
| "without a second person 3 times more often" | removed | for human PRs the author was not counted, so the comparison was unequal |
| "a change written by an agent" | "a PR from an agent account" | agent code under a human account is approved like any other |
| "solo" is the same in 101 of 126 repositories | 96 of 124 | same; 2 repositories were deleted from GitHub |
| moved base 47% and 37% | 45% and 33% | the time of the actual CI start, not of the run's creation |
| red main 13.2% vs 16.9% | 10.7% vs 14.5% | only its own push runs |
| "green PR, red main" refuted | partly explained | 20 of 50 failures are not arm |
| `run_attempt`: 32 of 36 | 30 of 34 | the old count was not saved; the new one is in `black_first_attempts.csv` |
| 100 PRs with agent traces | 99 | one false match |
| "agents are no worse in code" | no difference found | the intervals are wide |

**Second review round** (`pilot/black_recheck.out`, `pilot/team_recheck.out`).

| Before | After | Why |
| --- | --- | --- |
| 30 failures - flaky arm machines, an "episode" | 22 - builds that the PR did not have; 14 - tests on arm | I checked the matrix from the file as of today, but before 01.11 it was different |
| 50 of 399; 12 foreign runs | 49 of 392; 3 foreign, 10 unknown | runs of other branches were counted, and an empty response was counted as "did not fail" |
| 53% of human PRs have agent traces, OR 1.21 | 47%, OR 1.09 (0.54-2.23) | the `CURSOR_SUMMARY` block is written by the Bugbot reviewer; it is not a trace of an agent author |
| "no difference", "the same check", "not rarer" | no difference found | wide intervals; almost no authors appear on both sides |
| 32 repositories "with two human authors" | 32 of 42: agent PRs are also required | imprecise definition |
| harm of a moved base 10.7% / 14.5% | 2 of 24 / 6 of 49 by CI time | the old measure remained in the calculation |
| newcomers: 30 of 34 | 29 of 30 vs 1 of 43 | 30 of 34 is the share among repeats, not among newcomers |
| rerun after a failure - 4 | 5 | the middle attempt was not read |
| quarters 23, 17, 14, 24 | 23, 16, 14, 24 | the false #5100 remained |

**Third review round** (`pilot/round3_early.out`).

| Before | After | Why |
| --- | --- | --- |
| independent approval 9.6% vs 38.1%, OR 0.08 - the main conclusion | an outsider approved 19% vs 43% of PRs, OR 0.29 (0.14-0.58) | the earlier rule depended on who merges; humans merge their own PRs |
| "whether that person launched the agent was not checked" | the requester is known for 186 of 226 PRs; only the requester approved 76 | the requester is named in the description or in the commits |
| five agent accounts | gap recalculated with Capy | a documented agent fell into "bots" |
| "agents weaken checks more often", OR 3.23 | 4.4% vs 3.4%, no conclusion | the number appeared only with the size adjustment |
| exactly one person: higher in 30, lower in 30 | 25 and 35 | the human author was lost if a bot merged the PR |
| the agent trace is almost never lost on squash | it remains in 39 of 80 PRs | the check was narrower than the detector |
| Duma et al.: "most agent PRs get no review" | this is about the broad sample; within the same projects 71% vs 65%, without human review 69.9% and 69.2% | table 1 and section 6.2 were read |

**Fourth review round** (`pilot/round4_early.out`).

| Before | After | Why |
| --- | --- | --- |
| the requester is known for 186 of 226 PRs | named in 59, assumed in 121, not found in 46 | these are different signs; two agent accounts of type `User` were counted as humans |
| only with a known requester 12.9%, OR 0.14 | 10.6%, OR 0.11 (0.05-0.27) | same (`pilot/round4_early2.out`) |
| "a third person took part" 10.2% and 34.1% | this is a person other than the one who opened and the one who merged; three or more - 0% and 7.9% | wrong column name |
| the new measure without Capy and SonarQube Agent | added: OR 0.35 (0.16-0.76), without Devin 0.54 (0.20-1.48) | earlier only the old measure was recalculated with them |
| agent traces and approval: 33.5% and 31.6% | by the new measure 41.2% and 44.9%, OR 0.86 | the comparison used the removed rule |
| weakening of checks: "no differences" | no conclusion; counting additions beyond removals, agents are higher, 11 cases | this number was in the script output but not in the text |
