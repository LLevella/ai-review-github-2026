# Research log

Single entry point: all research, including negative, refuted and unfinished results. Started 16.12.2026; earlier steps were reconstructed from documents, data and correspondence. Details are in the linked documents, raw data and scripts are in pilot/, reports on sources are in sources/ (these folders are not published; the published tables are in data/).

Notation: **C** - confirmed by a separate check, **P** - preliminary (one sample, no independent check), **R** - refuted, **U** - not checked or not decided.

Where the scripts and data are and what is missing: [data description](../../data/README.md). Everything together, with appendices: `FULL-REPORT.ru.md` and `FULL-REPORT.ru.pdf` (built by `report/build_report.py`; not published).

## 1. Research map

| # | Date | Question | Document | Status |
| --- | --- | --- | --- | --- |
| 1 | 11.12 | Literature of the REBELs group (S. McIntosh) | search report, not published | Done |
| 2 | 11.12 | Which layers of PR data are hidden (psf/black) | early plan (not published) | Done, partly refined in # 4 |
| 3 | 12.12 | Where the hidden finding is: who checked what landed in main | early plan (not published) | Done, partly refuted in # 4 |
| 4 | 12.12 | Checking and refuting my own conclusions | [verification.md](verification.md) | Done, recalculated 17.12 |
| 5 | 12.12 | AI authors and AI reviewers in 2026, by month | [ai-authors-reviewers-2026.md](ai-authors-reviewers-2026.md) | Done, corrections 16.12 and 17.12 |
| 6 | 12.12 | Is AI code fixed later, same vendor vs other vendor | [fix-outcomes.md](fix-outcomes.md) | Done, recalculated 16.12 and 17.12 |
| 7 | 16.12 | "Noticed but did not block" vs "missed" | [noticed-or-missed.md](noticed-or-missed.md) | Done, corrections 17.12 |
| 8 | 16.12 | Is there a process anywhere like the one in the author's orchestrator | [orchestrator-analogues.md](orchestrator-analogues.md) | Done |
| 9 | 16.12 | Natural experiment: the shutdown of Gemini Code Assist in July | [reviewer-exit.md](reviewer-exit.md) | Done: harm not shown |
| 10 | 16.12 | The "author x reviewer" grid and defect classes | [vendor-grid.md](vendor-grid.md) | Done, recalculated 17.12. Main outcome: OR 1.14 (0.92-1.41), no noticeable harm from the same vendor. Codex x Codex: more defects (2.26), a hypothesis; whether the effect remains for unnamed defects is not decided |
| 11 | 16.12 | How the orchestrator logs relate to GitHub | [runs-vs-github.md](runs-vs-github.md) | Done, corrections 17.12 |
| 12 | 17.12 | Check of all documents, data and labels by other models | reviews/README.ru.md (not published) | In progress |

## 2. Results by study

Current numbers are as of 17.12.2026, after data cleaning. Earlier numbers are in section 4 and in the "Corrections" sections of the documents themselves.

### # 1. Literature

- C. AntiDiffamine (Sun, Randrianaina et al., ASE 2026). 935,011 PRs from 1,445 projects, force-push in 26% of PRs, 37.1% of revision pairs mix the author's change with a base update; the method separates 98.1% of such pairs. In Kubernetes, 11.5% of such "break - fix" pairs were fixed by the rebase, not by the author.
- C. "Curating GitHub..." and "Impact of Class Rebalancing" are not McIntosh's papers.
- U. The venue of the paper by Nakashima et al. (arXiv 2602.04226).
- Found by the reviewers, abstracts checked by me: Rahman, Begoug, Shihab (arXiv 2611.21784): conclusions about the fate of agent code after the merge depend on the choice of measure, and keyword search for fixes agrees poorly with humans (kappa 0.38 vs 0.69-0.72 for models). This confirms that the "word fix" outcome needs labelling. Chowdhury et al. (arXiv 2604.03196): PRs reviewed only by an AI reviewer are merged less often (45% vs 68%).
- The other papers with numbers and the list of datasets on Zenodo are in the report file.

### # 2. Hidden layers, psf/black, 600 closed PRs (510 from humans)

- C. `authorAssociation` is computed at query time: the merged share for NONE / CONTRIBUTOR is naively 7.8% / 92.3%, with the status at PR time 61.8% / 92.3% on the same 452 PRs (62.3% / 94.6% on all 510).
- C. Traces of AI agents in 99 of 510 human PRs (121 with a broader search); share by quarter 23, 16, 14, 24%, no steady growth. In the squash commit in main the trace remained in 39 of 80 merged PRs. Label `spam / ai`: 21 PRs, 0 merged.
- C. Force-push 23.3% (119 of 510).
- P. 70.5% of all 600 PRs had no formal review (66.9% for humans); one maintainer merged 343 of 377 PRs; 57 PRs without CI (5 merged); 81 PRs (12%) are open and were not included in the sample.

### # 3 and # 4. The hidden finding and its check

- R. "84% of agent PRs are solo" as an agent effect: in 96 of 124 repositories the share is the same for humans (almost always personal projects).
- C. In 32 team repositories an outsider (did not open the PR, did not write commits and, as far as can be seen, did not ask for it) approved 19% of PRs from agent accounts and 43% from human accounts: OR 0.29 (0.14-0.58); averaged over projects 35% and 49%, p = 0.06. With the missed agents Capy and SonarQube Agent added, 22% vs 43%, OR 0.35 (0.16-0.76); averaged over projects 33% and 49%, p = 0.048. The requester is named in 59 PRs, inferred in 121, not found in 46; there 24 of 43 approvals are counted as outsider approvals by default. Only with a known requester, 11% vs 49%, OR 0.11 (0.05-0.27), by project p = 0.002.
- P. The requester is visible for 180 of 226 agent PRs: they merged 109 themselves and were the only approver in 78.
- R. The earlier main conclusion "independent approval 9.6% vs 38.1%, OR 0.08": the rule "not the author and not the one who merged" depends on who merges. Among PRs merged by someone other than the author, 10.4% and 8.1%, no difference. With the missed agent Capy, OR 0.19 (0.05-0.73).
- Prior work: a comparison within the same repositories already exists in Duma et al. (arXiv 2605.02273), the share without a comment cycle in Peralta et al. (2605.22534), independence in Agarwal et al. (2607.07980). Automatic merge is in Canelas dos Santos et al. (MSR 2026), agent approvals through a human account in Manji (2610.28683). New here: the account type and the requester's approval.
- U. Any human approval: 56% for agents vs 45%, OR 1.53 (0.71-3.29), but this rests on Devin; without it 0.84 (0.43-1.67). Outsider approval without Devin: OR 0.39 (0.16-0.92), averaged over projects no difference is visible (p = 0.38); with Capy and SonarQube Agent 0.54 (0.20-1.48).
- Negative result: for human PRs with agent traces (47%), no difference in outsider approval was found: 41% and 45%, OR 0.86 (0.43-1.74). These data do not separate the agent account from the agent code. Within the same authors there is almost nothing to compare: 20 of 172 people.
- C. The base moved after CI started in 45% of black PRs (the first estimate was 54%). Negative result: no harm is visible, red main 2 of 24 vs 6 of 49 by CI time (p = 1.0), 11.2% vs 14.3% by commit date (p = 0.45).
- R. "The merged patch differs from the PR patch": 16 of 18 are a `git patch-id` artifact.
- C. "Green PR, red main": 49 of 392 by main's own runs. In 22, the wheel build failed, which the PR did not run (the PR and main matrices differed until 01.11.2026, after that 0 of 93); 14 - tests on `windows-11-arm`, 13 - other, not analysed from the logs.
- R. "An episode of unstable arm machines" as the explanation: 14.3% in the episode vs 18.2% before it, p = 0.43.
- C. `run_attempt > 1`: for 30 of 34 PRs this is a CI approval, not a rerun. CI waited for 29 of 30 PRs from authors with no earlier merges and for 1 of 43 others.
- U. Agents weaken tests and CI: no differences found, but the intervals are wide (tests OR 0.81, 0.43-1.53; weakened checks 1.68, 0.63-4.48). Versus human PRs without agent traces, 4.4% and 3.4% (p = 0.78); OR 3.23 appeared only with an adjustment for size. By the count "more added than removed", 9 of 226 and 2 of 116, OR 2.36-7.55, but this is 11 cases: no conclusion.
- U. "A dormant project with a million lines": there was no pilot, there is only an indirect fact (56% of agent PRs are in repositories with 0 stars).

### # 5. Authors and reviewers, 2026

3,874 agent PRs (2,329 repositories), 1,823 commits from six model families, monthly volumes for all of GitHub.

- P. PRs with a Claude Code signature: 1.8% of all GitHub PRs in January, 20.2% in November.
- P. `codex/` branches: 232 thousand PRs in January, up to 1.17 million in November, 99.5% of the sample from human accounts. Upper estimate: the word "codex" is in the description in 99.7% in January and 9.3% in November. Search by a link to a Codex task underestimates the flow thousands of times.
- R. "This flow is invisible to datasets": AIDev searches both for the Claude Code signature and for `codex/` branches. Only the months after 31.03.2026 are new.
- C. Agent accounts vs Claude Code: 182% in January, 1.6% in November. The earlier undated "less than 2%" was inaccurate.
- P. No visible reviewer: from 51% (OpenAI) to 82% (DeepSeek; 79% without the records of one tool).
- C. "Has AI review" in these tables includes reviews after the merge: Copilot really reviewed before the merge 43 of 130 merged PRs of the Copilot agent (a message arrived in 56, 12 of them refusals).
- C. Copilot review and Codex review only comment (357 reviews in other people's PRs, 0 decisions); for Copilot this is the default setting. CodeRabbit approves 21%, requests changes in 28%.
- P. Before September, "co-author Gemini" is mostly the Gemini Code Assist review bot; in 62% of such PRs (93 of 149) there are no human reviewers, in 38 of 93 there was another AI reviewer.
- P. Self-review by one vendor is seen in at least three ecosystems: Copilot, OpenAI, Cursor.
- The precision of the trailer search is 81-100% depending on the family (previously this was only in correspondence).

### # 6. Later fixes

1,138 PRs in the natural sample, 596 in the targeted one, 30-day window.

- Negative result: same vendor vs other vendor - Claude Code 20.8% / 21.7% (p = 1.0), Copilot agent 18.2% / 23.2% (p = 0.54). Only a difference of about 2 times would have been visible.
- Only those reviewed before the merge: Claude Code 14.0% / 18.5% (p = 0.65), Copilot agent 3.7% / 15.0% (p = 0.19, 1 PR of 27 in the cell); together OR 0.96 (0.52-1.77), 525 PRs. Among PRs whose files were later changed, 18.2 / 23.5% and 4.5 / 20.8%, OR 0.97 (0.51-1.82), 418 PRs. The negative result held.
- P. PRs with AI review are fixed more often: OR 1.60 (1.14-2.24) vs PRs without AI review (1.57 if review and a silent 👍 are counted; before round 3 it was 1.72: the activity adjustment included the fixes themselves); the likely cause is selection. Within repositories OR 3.84, CI 0.72-20.
- R. "Placebo": a late review can itself cause a fix, so it does not serve as a control. Reviewed vs unreviewed: OR 1.48 (0.79-2.76) and 0.72 (0.40-1.29), no difference visible.
- R. "AI fixes AI" as a distinctive feature: the AI label is on 51% of fixing commits, on 53% of the other commits in the sample and on 55.5% of the other commits in the same files; within a file the difference is +2.0 pp (from -3.5 to +7.4).
- C. The `review:none` filter does not mean "nobody approved": 13 of 47 such Copilot agent PRs have a human approval.
- The outcome precision is 62% strict, 75% with partial ones. This is my labelling of 40 cases from the titles only; the labels themselves were not kept.

### # 7. Noticed, missed or too late

205 defects from 151 PRs with an AI reviewer; in 35 cases the fix touched non-production code of the PR; without them, 170 defects and the same shares (7.4% and 5.7%). Labelling by one rater (Claude), so everything is P.

- P. 31% of defects passed without review before the merge: the review was late (18.0%) or a "limit / skip" came instead of it (13.2%).
- P. Among the 141 reviewed before the merge, the AI named the defect in 6.4%, partly in 5.7% (lower bound); in 69.5% there were comments but no match was found. This is not the reviewer's recall.
- U. Comments at defects and at random lines: 15.2% vs 9.9% (interval of the difference from 0.0 to 10.8 pp, p = 0.41 by ranks). This replaces the interim figure 10.2% vs 10.1% (first 100 PRs, together with non-defects).
- P. On all 1,081 PRs with an AI reviewer: a review before the merge in 65.0%, only a limit / skip in 14.3%, only after the merge in 20.6%.
- P. In 63 of 103 reviewed PRs there were more commits after the last AI review: the AI did not see the final version.

### # 8. Orchestrator analogues

- P. No system that combines all the features was found. Separately, almost all features already exist.
- P. Not found: a Verifier with a mandatory new attack (4 searches: 1 in code, 1 in repositories, 2 on the web).
- R. "Nobody marks a lost guarantee": `agent-foundry` has a direct analogue (the flag `fallback_relaxed`, when one vendor is left after substitutions), partial ones are in ARIS, SathiaAI, `wwind123` and `tagteam`.
- U. An arbiter from another family only at a deadlock: 3 searches, no exact match. The combination of all six processes was not searched for.
- U. Checking whether an objection is repeated by meaning: there was no proper search.
- P. The closest works to auditing the final reviewer: Ali, arXiv 2611.05390 (a decision is overturned only with evidence), Qiu and Gill, arXiv 2608.18167 (the critic objects to the reviewer only with a code quote), `SathiaAI` (a comment can be withdrawn only with a reproducible argument and the agreement of a reviewer from another family). There was no separate search for this.
- C. The lploc94 benchmark: no difference between a same-vendor and an other-vendor reviewer in fix cycles (87-95%). This resembles the negative result of # 6, but there it is a ceiling effect.
- P. Works were found with the same conclusion as our panels: one reviewer sees about half (Stone, Zenodo 21328807), and models from different families err together more often than under independence (Agrawal, NeurIPS 2026 workshop).

### # 9. The shutdown of Gemini Code Assist (first fact)

- C. A cliff, not a decline: 36,580 PRs with its review in 15-21.07, 3,721 in 22-28.07; the cause is Google closing the consumer version. The earlier wording "disappeared in August" is inaccurate: those were monthly shares, the event happened in July.
- Main analysis per the plan (178 + 87 repositories, 1,911 PRs): OR 1.41 (0.85-2.34), H1 not confirmed.
- U. "Where most PRs were left without an AI review, there are more fixes" (OR 1.77, 1.00-3.13; counting only reviews before the merge, 1.75, 0.99-3.08): borderline, not visible on labelled defects (0.99, 0.50-1.96; with GPT 1.06, with Gemini 1.10). The difference comes from a drop in the control; within the repositories themselves there is no increase (0.98). The stricter the "real review" rule, the weaker the effect: 2.46 -> 2.07 -> 1.77.
- P. Most PRs were left without a real AI review in 88 of 180 repositories (84 if a 👍 before the merge is counted; 93 if only reviews before the merge are counted); humans did not take over (17% and 18% of PRs).
- U. "Replacing the reviewer protects": cannot be checked. In 56 of 76 repositories other AIs already reviewed at least half of the PRs before the shutdown; 20 crossed this threshold, 19 are in the model (OR 0.54, 0.20-1.49), and in only 6 of them a completely new reviewer took half of the PRs.
- U. The control also lost a reviewer: in 27 of 90, CodeRabbit reviewed less than half of the PRs after the shutdown. Without them, the main analysis is 1.53 (0.89-2.65), "no AI" 1.92 (1.04-3.53), on defects 1.04 (0.49-2.20). The drop in the control is only in fixes that are not defects.
- C. The "keyword fix" outcome is one third non-defects or unclear (131 of 389 PRs) and can itself create a significant effect.

### # 10. The "author x reviewer" grid

2,444 PRs, 8 cells, 552 fixes, 316 defects. Control: 1,155 PRs from the same projects, 652 of them with no AI review traces found. Four raters: two Claude, GPT, Gemini.

- Main outcome per the plan: same vendor OR 1.14 (0.92-1.41), no noticeable harm.
- P. Codex x Codex: more defects are fixed later (20.1% vs 9.8-14.4%; OR 2.26, 1.35-3.78; with GPT 2.12, with Gemini 2.20). It is visible in the first day after the merge, but a difference from later fixes is not shown (ratio 2.35, 0.83-6.66). Found post hoc. Codex as the author was identified by the branch; with a Codex mention 1.98 (1.04-3.77), without it 2.40 (1.26-4.55). Across all fixes it does not stand out: 1.40 (0.92-2.15).
- U. "It is the projects": not checked. In the Codex column of the control, it silently approved 73% of PRs with a 👍 reaction. Since early October it almost never gives a 👍, so later PRs without a reaction are not clean either. In addition, 90 of 1,321 control PRs had an AI review through `github-actions`, a custom app or a human account. Without all of them 29 PRs remain, difference 2.37 (0.56-10.00), p = 0.24; on exact pairs 4.03 (0.68-23.84). The earlier "the control did not support this" is withdrawn.
- C. The 👍 reaction from Codex almost disappeared: in the Codex column of the control, 381 of 497 PRs before 06.10.2026 and 0 of 26 after (openai/codex, issue 55511). The cause is unknown.
- C. Silent approval by Codex: 381 of 523 "unreviewed" PRs in its column, 4-6% in the others (reactions collected for 35,374 PRs).
- U. "The reviewer found everything, it was fixed after the merge": third sheet; for unnamed defects OR from 1.41 to 1.90 across three raters (1.37-1.91 if the class and "named" are assigned by one model), lower bound above 1 in 2 cases of 12 (only Gemini); by the written rule, not decided. For named defects OR from 3.2 to 10.9, lower bound above 1 in all 24 calculations.
- R. "It is the labels of one rater": four raters give the same OR. What remains common to all of them: they saw only the titles.
- P (18.12). The "defect" labels are preliminary: agreement with a human on 50 PRs is 66%, kappa 0.35. The models call noticeably more things a defect than the human does. The check continues, see section 4.
- C. A comment no more than 10 lines from the fixed PR lines exists for 33% of defects (40% if the whole fixing commit is taken), but by the text the reviewer named 11-15%.

### # 11. Orchestrator runs vs GitHub

595 runs, 02.11-16.12.2026. Aggregates only.

- P. "The reviewer named the missed problem": 4.2% and partly 4.2% in the runs (production code only: 4 and 2 of 33, 12% and 6%), 6.4% and 5.7% on GitHub, where tests are not counted as defects. What was missed is almost never written in the review.
- P. Unavailable reviewer: 9.5% of attempts, at least one failure in 32% of runs; on GitHub 14% of PRs. The units differ. The orchestrator puts in a substitute, GitHub merges.
- P. Haiku 4.5 as the first reviewer: 0 rejections in 54 steps; on 04-08.12, with the same Tech Lead, it missed production-code defects in 11 of 31 vs 0 of 20 for Codex (p = 0.004). Before 04.12 no difference is visible: 2 of 21 vs 6 of 223 (p = 0.14).
- P. The Tech Lead runs the tests itself: this is in its task, and the command and result are named in 452 of its 505 reports (in 21 of them it says that something could not be run). These are its own words; tool calls are not recorded in the logs. The agents that gave 112 of the 122 rejections had a command line.
- U. "Fable misses more defects than Codex": within the period and Tech Lead, 9 of 68 vs 0 of 8, p = 0.58. Too little data.
- P. 467 development runs are 412 tasks: 365 done, 45 stopped.
- P. In a panel of four reviewers, 45% of the important comments were raised by only one.
- P. Both reviewers are Claude, like the author, in 33 of 360 accepted runs.
- C. The name `claude_haiku` since 08.12.2026 14:15 UTC means Fable 5.2 (commit `5efb7dd`, independently confirmed by the price).

### # 12. Check by other models

Three reviewers (GPT, Claude, DeepSeek) and the arbiter Gemini checked all documents, data and labels. I checked every comment myself against the data before making a change. Progress, decisions and rejected comments: reviews/README.ru.md (not published).

## 3. Data and tool traps

| Trap | What to do |
| --- | --- |
| GraphQL `timelineItems(itemTypes).totalCount` ignores the filter (force-push "in 100%") | Use `filteredCount` |
| `authorAssociation` is the status at query time | Count the author's merges before the PR |
| The CI status of a commit in main includes other runs (only 275 of 564 from push) | Filter by event |
| `git patch-id` takes context into account | Compare `diff -U0` |
| PR search by description text returns almost only open PRs (97%) | Add `is:merged`, `is:closed is:unmerged` |
| `review:none` does not see AI comments | Use `reviewed-by:app/<bot>` |
| Commit search: secondary limits, `total_count` drifts (Claude commits for November: 31.0 and 34.6 million in two queries) | Pause 12 s; write "estimate" |
| "Has AI review" includes reviews after the merge and limit messages | Compare the review time with the merge, read the text |
| The agent's replies in the threads of its own PR look like a review | Read the text, separate the author |
| The agent name in the logs is not the model (`claude_haiku` ran on Fable 5.2) | Take the model from the configuration history, check it against the price |
| A fix of PR lines after the merge does not mean the reviewer missed the defect: it could have been named and fixed later | Read the comments before the merge, split the outcome into "named" and "not named" |
| A comment within 10 lines of a fix does not mean it is about the same thing (33% vs 11-15% by text) | Check by the text |
| Silent approval: Codex with no comments only gives a 👍, it is not in reviews or comments | Collect reactions; "PRs without AI review" in projects with Codex are wrong without this |
| A fixing commit also changes other people's lines | Measure the distance only to lines that belong to the PR by blame |
| The second reviewer's decision is in the resumed run | Join steps along the `resumed_from` chain, not within one run |
| The reviewer has two more verdicts (escalate; not applicable), they drop out of "approved / rejected" | List all verdicts and check the sum against the number of steps |
| Exclusion by formal reviews misses reviewers who write an ordinary comment | Check comments too |
| AI review comes from `github-actions`, a custom app or a human account; the list of known bots does not find it (90 of 1,321 control PRs) | Search the message text and read what is found |
| A bot reaction is not always a review: RecurseML gives ❤️ 5 seconds after the PR is opened | Compare the reaction time with the PR opening, check whether the bot writes reviews |
| "Replaced the reviewer" is counted from the period after, but the second reviewer may have been there before (56 of 76) | Look at the set of reviewers in both periods |
| After exclusions, part of the control loses its pair | Match again after each filtering step |
| A change of the author's or the second reviewer's model in the middle of collection | Compare within periods with the same models |
| Deleted target branch: GitHub returns nothing, and this reads as "not fixed" | Treat the outcome as unknown, exclude the PR |
| A "review disabled / paused / balance ran out" message looks like a review | One rule for service messages in all calculations (`pilot/notices.py`) |
| CodeRabbit appends "limit" to the same comment that already has a finished review | Count such a comment as a review |
| GraphQL returns the bot login without `[bot]`, the bot looks like a human | Use the account type (`__typename`) |
| Resuming a stopped run counts as a new run | Join chains by `resumed_from` |
| Numerator for a full month, denominator for 28 days | Check the period boundaries of both parts of the fraction |
| A review after the merge can itself cause a fix | Do not use late reviews as a placebo |
| A share "X done by AI" without a background | Compute the same share on all other commits of the same files |
| The interval includes 1, and this reads as "no effect" | Write "not found" and give the interval |
| The bot stopped leaving a trace (👍 from Codex since October 2026), and "no trace" reads as "no review" | Plot the frequency of the trace by week before treating its absence as a fact |
| The CI matrix in the PR is narrower than in main, and a green PR reads as "everything checked" | Compare the workflow files as of the merge date, not as of today |
| GitHub search almost never finds a link inside a PR description | Test the query on a PR where the feature is known to be present |
| An empty answer about CI runs reads as "did not fail" | GitHub deletes old runs: treat the outcome as unknown |
| At the rate limit, GraphQL answers HTTP 200 with a `RATE_LIMIT` or `RATE_LIMITED` error, and an empty answer looks like "no data" | Wait for the reset, on failure stop with an error; watch the share of empty answers during collection |

## 4. What was corrected in the documents

- **18.12. Gemini's exit: an interval for "people did not take over" (after the analysis, not in the plan).** In the 88 repositories where most PRs were left without an AI review, the share of PRs a person reviewed went from 17.1% to 17.7%: a change of +0.6 pp, 95% bootstrap over repositories -2.2...+3.8. In the control -1.2 (-4.1...+1.7), the difference from the control +1.8 (-2.2...+6.1). Meanwhile the share of PRs with no reviewer in the same group rose from 9.2% to 71.0%. So if people made up for the lost AI review at all, it was by no more than 4 pp. The measure is "was there a person with a review", not the number of comments. `pilot/reviewer_exit_human_ci.py`, `.out`.

- **18.12. Human check of 50 grid labels.** Llevella labelled all 50 rows from the title (2 from the code). Llevella has 18 defects, 16 "not a defect", 16 "unclear"; the first rater, Claude, called 29 rows defects, the other models 36-39. Agreement with the first rater is 33 of 50 = 66% (Wilson 52-78%), kappa 0.35; for the second Claude, GPT and Gemini 50-56%, kappa 0.14-0.22. By the written rule (appendix L) the "defect" labels are preliminary; labelling of another 100 PRs by a human is planned. Without the rows where Llevella answered "unclear": 25 of 34 = 74%, kappa 0.46 (this is not the rule but a sensitivity check). Of the first rater's 29 "defects", Llevella confirmed 15; the models missed 2-3 of Llevella's defects. So the models agree with each other (kappa 0.72-0.89), but together they call more things a defect than the human does. Calculation: `pilot/human_check_score.out`; a copy of the filled-in sheet as of 18.12 - `LABEL-CHECK-50.xlsx`.

- **17.12. Fourth round of checks by other models.** Main changes (round 3 -> round 4):
  - \# 4: the "outsider approved" measure recalculated with Capy and SonarQube Agent; the requester described as an approximate feature; the comparison of human PRs with agent traces moved to the same measure; "weakened checks: no differences" -> "no conclusion";
  - \# 5: Codex reactions collected over the whole slice: 23 and 14 -> 54 and 21 PRs;
  - \# 9: the control checked: 27 of 90 repositories also almost lost CodeRabbit; "no more than 19 transitions" refined; labels counted per PR, not per fix;
  - \# 10: "concentrated in the first day" withdrawn; added checks of Codex as the author, of shared repositories, of models without one author. The main numbers did not change;
  - \# 9 and # 10: the limits of the fix search recorded (8 files, 5 fixes per PR). On PRs within these thresholds the effects are larger and the intervals wider: Gemini's exit 2.05 (0.98-4.30) on PRs of up to 8 files, grid 1.29 (0.87-1.90) and defects 2.03 (1.22-3.38). So "no harm visible" holds only for what this search sees;
  - \# 9: p = 0.049 for "no AI" depends on the working correlation of the model (0.055 with exchangeable).
  - \# 4: two agent accounts were counted as human requesters. With a known requester 12.9% -> 10.6% (OR 0.14 -> 0.11), requester known for 186 -> 180 PRs, agreement of the features 40 of 59 -> 49 of 49. The "third person" column was misnamed: three people are seen in 0% and 7.9% of PRs;
  - \# 5: PRs of Jules and of the Copilot agent did not disappear but are opened under human names (Jules: 1.53 million for January-November vs 98 thousand merged from the bot). The bot `qwen-code-review-bot` was counted as a human: in `QwenLM/qwen-code` 94% -> 90% of PRs with a human. A real Copilot review before the merge in 43 of 130 PRs, not 56;
  - \# 6: the fixed shares were counted only over PRs whose files were later changed; over all PRs 14.0 / 18.5% and 3.7 / 15.0%, OR 0.96 (0.52-1.77). Activity removed from the remaining models. The conclusions are the same;
  - \# 8: the "one vendor left" flag already exists in `agent-foundry`; Qiu and Gill and `SathiaAI` added to auditing the final reviewer;
  - \# 11: in 10 of 122 rejections the Tech Lead could not run commands;
  - \# 10, labels: truncated comments in 44%, not 46%, of PRs with a Claude review; titles shortened in 20, not 10 PRs (without them Codex x Codex 2.17-2.36); the limits of the third sheet described (5 fixes, 20 comments, 1,500 characters). The human-check rule can also trigger at 40 of 50; the script now says itself whether it triggered. The conclusions are the same;
  - data: `team_requesters.csv` with logins removed from git (it remains in the history); `clean_outcomes.py` and `raw_backfill_compare.py` work again on the full archive.
- **17.12. Third round of checks by other models, six runs.** No critical comments. Main changes (round 2 -> round 3):
  - \# 4, independent check: "9.6% vs 38.1%, OR 0.08" withdrawn as the main conclusion: the number depended on who merges. The new measure is whether an outsider approved: 19% vs 43% of PRs, OR 0.29 (0.14-0.58), averaged over projects p = 0.06. For the first time the requester of an agent PR was identified (then 186 of 226, after round 4 - 180): in 76 (78) cases only they approved;
  - \# 4: Capy was missing from the list of agents, the gap recalculated with it; "agents weaken checks more often" (OR 3.23) withdrawn: 4.4% vs 3.4%;
  - \# 2: the agent trace remains in main in 39 of 80 PRs, not "is almost never lost"; with a broader search, traces in 121 of 510 PRs;
  - \# 6: AI review vs the rest OR 1.72 -> 1.60 (1.14-2.24): the activity adjustment included the fixes themselves. The separate groups, except "AI of both types", do not clearly differ from "no review". The AI share in the background computed in the same files: 55.5%;
  - \# 5: `codex/` branches called an upper estimate; Copilot makes it before the merge in 56 of 130 Copilot agent PRs; DeepSeek without the records of one tool 79%;
  - \# 7: in 35 of 205 cases the fix touched non-production code of the PR; without them the shares are almost the same;
  - \# 9: added calculations only on reviews before the merge (groups 93 / 71 / 16, "no AI" 1.75, 0.99-3.08) and accounting for earlier reviewers; silent approval - only a 👍 before the merge. The conclusion "not shown" is unchanged;
  - \# 10: the control had 90 PRs that AI reviewed through `github-actions`, custom apps or human accounts (beyond the reviewers' comments, I read them myself). Clean control 713 -> 652 PRs, Codex x Codex 2.58 -> 2.37 (0.56-10.00). The conclusion "not checked" is unchanged;
  - \# 10: the labelling protocol described more precisely: tools were disabled by a flag only for Claude, the third sheet is not blind to the Codex reviewer;
  - \# 11: the check "the Tech Lead ran the tests" is based on its own reports; 108 -> 110 of 122 second-reviewer rejections were confirmed by the text.
- **17.12. Second round, runs D, E, B.** No critical comments. Main changes:
  - "green PR, red main": not arm machines but builds that the PR did not have (22 of 49); "episode" withdrawn; 50 of 399 -> 49 of 392;
  - agent traces in human PRs: 53% -> 47%, OR 1.21 -> 1.09; the phrases "no difference" and "not less often" withdrawn;
  - clean control of the grid: 739 -> 713 PRs, Codex x Codex 3.14 -> 2.58 (p = 0.18), because since October Codex almost never gives a 👍;
  - "did the reviewer name the defect": the sheet redone for the third time, 12-17% -> 11-15%, the verdict "not decided" is the same;
  - `codex/` branches added (1.17 million PRs in November); the novelty claim against AIDev and against Duma et al. narrowed;
  - first-wave vendor comparison 0.97 -> 0.96;
  - my error, found on recalculation: `grid_extra.out` was left over from an old distance calculation, 5.50 and 1.13 -> 5.23 and 1.41.

- **17.12. Second round of checks by other models.** No critical comments. Main changes (round 1 -> round 2):
  - grid: 2,457 -> 2,444 PRs (incomplete 30-day window), OR 1.14 and 2.26 the same; the argument "the control did not support the project composition" withdrawn because of Codex's silent approvals;
  - the distance to a comment was measured to other people's lines: 40% -> 33%, OR near 5.82 -> 5.58, far 1.03 -> 1.29;
  - Gemini: "no AI" 77 -> 88 repositories, OR 2.07 -> 1.77, on defects 1.17 -> 0.99;
  - first wave: a real review before the merge 66.4% -> 65.0%, reviewed defects 143 -> 141;
  - runs: 121 rejections in 103 runs -> 122 in 105, because decisions in resumed runs were lost; the third verdict described;
  - analogues: "a lost-guarantee marker" moved to "partly exists in others"; two of my inaccuracies from the first round in the quotes of Ali and lploc94 corrected.

- **17.12. First round of checks by other models.** All studies from # 4 to # 11 recalculated. Main changes (before -> after):
  - grid: 2,602 -> 2,457 PRs; main OR 1.13 -> 1.14; defects 1.35 -> 1.41; Codex x Codex 2.11 -> 2.26. The conclusions are the same, "unnamed defects" -> not decided;
  - Gemini: 1.42 -> 1.41; "no AI" 57 -> 77 repositories, OR 2.46 -> 2.07; on defects 1.31 -> 1.17. The conclusions are the same;
  - independent approval: 13.6 / 40.2% -> 9.6 / 38.1%; "without a second person 3 times more often" and "the code is no worse" withdrawn;
  - "green PR, red main": refuted -> partly explained;
  - Claude Code share: 2.0 / 21.8% -> 1.8 / 20.2%; verdicts: 385 -> 357 reviews, CodeRabbit 17 / 22% -> 21 / 28%;
  - first wave: 1,178 -> 1,138 PRs, 209 -> 205 defects; "placebo" and "AI fixes AI" withdrawn;
  - runs: "the unavailability rate matched" and "model strength matters more than the vendor" withdrawn. Details are in the "Corrections 17.12.2026" sections of each document.

- 17.12. The combined report assembled. A sheet of 50 random grid labels prepared for a human check (`LABEL-CHECK-50.xlsx`); filled in on 18.12, the result is at the start of this section.
- 17.12. REVIEWER-EXIT: clarified that of the 90 control repositories, 89 are in the analysis (87 after excluding deleted branches).
- 17.12. Raw data backfilled. 2,740 old outcomes recalculated, 2,739 matched; the discrepancy is a new commit after collection (after cleaning out deleted branches: 2,657 of 2,658). See [data description](../../data/README.md).
- 16.12. # 10: the interim conclusion "the Codex x Codex effect is entirely where the reviewer left a comment" relied on the proximity of lines. By the text it holds only partly ([vendor-grid.md](vendor-grid.md), item 3.3).
- 16.12. # 10: the explanation "it is the project composition" was not supported by the negative control.
- 16.12. # 10: in the first message about the grid, the first rater's labels were named as a possible cause. The second rater did not confirm this (kappa 0.79, the same OR).
- 16.12. Collection failure from 16:23: the # 9 and # 10 data after 16:21 deleted and being collected again, see [reviewer-exit.md](reviewer-exit.md). The 12.12 data are intact: a recalculation of 300 random PRs (206 from the 12.12 samples) gave the same outcome in 293 of 293 comparable cases (`pilot/raw_backfill_check.log`).
- 16.12. FIX-OUTCOMES: item 4a added, the "AI review" groups cleaned of PRs without a review before the merge.
- 16.12. Date of the disappearance of Gemini Code Assist: not August but 17-22 July.
- 16.12. FIX-OUTCOMES, item 4: it said "662 PRs with a full window", correct is 620 (662 - the processed ones).
- 16.12. AI-AUTHORS, items 0, 2, 3.3, 8: the share of agent accounts dated; the "reviews" of Devin and Claude app called responses.
- 12.12. Early plan (not published): a correction at the start of the document after # 4.
