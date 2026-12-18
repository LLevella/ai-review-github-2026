# Orchestrator logs versus GitHub: what matched and what did not

16.12.2026, corrected 17.12.2026 (what changed - section 8). Question: how do the 595 runs of the author's orchestrator relate to the results on open PRs ([fix-outcomes.md](fix-outcomes.md), [noticed-or-missed.md](noticed-or-missed.md)). Scripts (not published): `runs-analysis/`, the checks of 17.12 - `runs-analysis/recheck.py`, `round3.py`, `panel.py`, outputs in `.out` files. Only aggregates here: no project or file names, no task texts, no code. The folder `runs-analysis/private/` contains the texts of the runs; it must not be published.

## 0. In short

"Correlation" here means matching patterns. A coefficient cannot be computed: the two datasets share no units (PRs or tasks).

| Question | GitHub | Runs | Matched? |
| --- | --- | --- | --- |
| Did the reviewer name the problem it let through | named 6.4%, partly 5.7% (of 141 defects) | named 4.2%, partly 4.2% (of 118); production code only: 4 and 2 of 33 | **Yes in direction**: in both cases almost never |
| Reviewer unavailable (limit, skip) | 13% of defects, 14% of PRs | 9.5% of review attempts, but at least one failure in 32% of runs | Cannot compare: different units |
| Review after the merge | 21% of PRs | 0, forbidden by design | No |
| AI reviewer stops a change | Copilot and Codex: 0 formal decisions on 357 reviews (Codex approves with a 👍 reaction) | Codex rejects 50% of steps | No |
| Same vendor versus other vendor | no difference seen, OR 0.97 (0.51-1.82), in the grid 1.14 (0.92-1.41); there, on defects, one pair Codex x Codex stands out, this is a hypothesis ([vendor-grid.md](vendor-grid.md)) | Fable versus Codex unresolved (p = 0.58); Haiku let through more (p = 0.004) | **Unresolved**: for Haiku, vendor and model strength are not separated |

Main point: **in both worlds the AI reviewer almost never wrote down in its review the problem it let through. The difference is in what happens next.** (On GitHub this is any AI reviewer before the merge, in the orchestrator - the first reviewer.) On GitHub there is often nothing after it. In the orchestrator there is a second reviewer, who is instructed to run tests. It rejected 122 changes accepted by the first, in 105 runs. Whether the reviewer on GitHub ran anything, I did not collect; in the orchestrator the first reviewer only reads.

## 1. Data

- 595 runs, 02.11-16.12.2026: development 467, architecture 68, review 28, mrreview 27, implreview 5.
- Development, by run: 365 ready for a human, 87 stopped and handed to a human, 14 waiting for an answer, 1 without a status: it was still running when I took the data (16.12, 12:21 UTC).
- Development, by task: 55 runs are continuations of stopped ones. If the chains are joined, there are 412 tasks: 365 ready, 45 stopped, 1 waiting, 1 without a status.
- The code is always written by Claude. The first reviewer (Architect) reads the diff; it is not supposed to run tests. The second (Tech Lead) must run tests itself: this requirement has been in its instructions since 04.10.2026. By its own reports, the command and the result are named in 452 of 505 (`round3.py`), and 21 of them also say that some checks could not be run. Tool calls are not recorded in the logs, so this is its own word, not an independent record. Not all of them had a command line: Gemini and Opus had one (444 of 494 steps, 112 of 122 rejections), the fallbacks DeepSeek (a chat without tools until 15.12) and Fable (command execution disabled) did not (50 steps, 10 rejections, `round4.py`). The public README says "reviewers only analyse": this sentence dates from 26.08 and is out of date.
- At least one reviewer rejected the first draft in 55.8% of the 387 runs where the first iteration took place in the run itself (9 continuations among them; without them 54.8% of 378). Before acceptance the median is 2 iterations, the maximum 10.

**Who is behind the name `claude_haiku`.** The agent name is not the model. According to the orchestrator's git history (commit `5efb7dd`, 08.12.2026 14:15 UTC) `claude_haiku` and `claude_sonnet` run on Fable 5.2 from that point on; only the name is left of Haiku. Before the commit the configuration had the real `claude-haiku-4-5-20251001`. Token prices independently give the same boundary: the last step at Haiku prices finished on 08.12 at 14:48 UTC, the first at Fable prices at 15:07 UTC. In total, under the name `claude_haiku` in the first-reviewer role, Haiku 4.5 did 54 steps and Fable 5.2 did 138 (in all roles 55 and 144). Below, models are given, not names.

## 2. The first reviewer of Claude's code

| Reviewer | Vendor | Steps | Rejected | Passed on | Of these, rejected by Tech Lead | Of these, production-code defect |
| --- | --- | --- | --- | --- | --- | --- |
| Codex | other | 650 | 50.0% | 307 | 23.1% | 8 (2.6%) |
| Fable 5.2 | same, strong | 138 | 14.5% | 116 | 26.7% | 11 (9.5%) |
| Haiku 4.5 | same, weak | 54 | 0% | 52 | 36.5% | 13 (25.0%) |

"Passed on" - approved changes for which there is a Tech Lead decision. For Haiku there is none in two cases: one draft was stopped before the check, one run broke off. For Codex this includes 14 steps with the verdict "not applicable" (`NOT_APPLICABLE`); Tech Lead accepted all of them. Without them 24.2% of 293 and defects 2.7%, same conclusions. **A third verdict.** In 20 steps (18 Codex, 2 Fable) the first reviewer neither approved nor rejected, but passed the question to Tech Lead. They are included in "Steps", but not in "Rejected" or "Passed on": the reviewer itself reported a doubt. Tech Lead decided on 17 of them and rejected 6, all after Codex. Without them Codex rejected 51.4%.

A production-code defect means the fix requires changes not only in tests, reference values and manifests. Of the 122 cases (118 returned for rework, 3 handed to a human, in 1 the review was revised) there are 33 such cases, tests and reference values only - 85, no defect in the report - 4. One of the 33 was let through by Opus 5.5 (3 steps in total); it is not in the table. "Tests only" is the default class: I assigned it if no changes to production code were visible. This split has no independent check. 110 of 122 rejections refer to failed tests (`panel.out`), but among them are also 23 of the 33 cases with a code defect: the reference shows how Tech Lead found the problem, not where it lies.

**The overall table mixes different periods.** On 04.12 the Gemini Tech Lead changed model (3.8 flash to 4 neon), on 08.12 the developer moved from Opus 5 to Opus 5.5. Within periods, only cases where Tech Lead is Gemini:

| Period | Codex: production-code defects among those passed on | Claude reviewer | p (Fisher) | By run, p |
| --- | --- | --- | --- | --- |
| before 04.12 | 6 of 223 | Haiku 4.5: 2 of 21 | 0.14 | 0.17 (2 of 18 versus 6 of 173) |
| 04.12-08.12 | 0 of 20 | Haiku 4.5: 11 of 31 | **0.004** | **0.001** (9 of 16 versus 0 of 15) |
| from 08.12 | 0 of 8 | Fable 5.2: 9 of 68 | 0.58 | 0.58 |

When Tech Lead is Claude, from 08.12: Codex 0 of 16, Fable 1 of 41.

- **Haiku 4.5 was not a check:** 0 rejections in 54 steps. The difference from Codex is significant only in the 04.12-08.12 period, with the same developer and the same Tech Lead; before 04.12 it is not significant. This is one short period and one project.
- **Fable versus Codex is unresolved.** Codex has only 8 cases with a Gemini Tech Lead in this period. Without splitting by period it is 9.5% versus 2.6%, but this comparison is mixed with the change of the developer's model.
- **Strictness differs within a period too:** from 08.12 Codex rejects 60%, Fable 14.5%. How many of Codex's rejections are justified is unknown.
- "Same vendor" and "weak model" cannot be separated for Haiku: it is both. So this is not an argument for a reviewer from another vendor.

## 3. Noticed but did not block

For the 118 changes with a real problem that the first reviewer let through and Tech Lead rejected:

- the reviewer itself wrote down the same problem as an optional comment or a deliberate trade-off - 5 (4.2%), one of several problems - another 5 (4.2%);
- in the remaining 108 (92%) it did not mention it. In several of them it examined exactly this spot and approved it.

By location of the defect: in production code it named 4 and partly 2 of 33, in tests and reference values 1 and 3 of 85.

This is similar to GitHub: 6.4% and 5.7%. There tests and lint are not counted as defects, so the production-code line is closer to it: 12% and 6%, but these are 4 and 2 cases. Both figures are a lower bound, both were labelled by a single Claude, without a second rater. The conclusion is the same: **the reviewer almost never wrote the problem it let through into the review**. Whether it saw the problem and stayed silent cannot be told from the text. Making comments blocking is not enough.

## 4. Four reviewers on one change

19 `mrreview` panels with four participants (of 27: the rest were not parsed by the template, repeat the diff, or have fewer participants; identical comments were merged by the moderator), 218 comments, 78 of them important (MAJOR and above):

- 67% of all comments and 45% of the important ones were raised by only one of the four;
- one reviewer seat raised on average 37-53% of a panel's important comments: Codex 53%, Gemini 51%, Claude 48%, DeepSeek 37%. This is the share of one agent, not of all agents of a vendor: in 7 panels there was more than one Claude agent;
- overlap of important comments in a pair (Jaccard): two Claude agents 0.35 (9 pairs from 7 panels), different vendors 0.30 (97 pairs). The pairs are pooled, including before and after model changes. There are too few same-vendor pairs for a conclusion.

So one reviewer sees about half of the important things that four see. This does not measure true completeness: nobody checked whether the comments were valid. A similar result has already been published: Stone (Zenodo 21328807, 07.2026), on 294 confirmed defects, found that 56.8% of them are seen by exactly one model, with a median Jaccard between families of 0.29, and that a second reviewer raises coverage from 47% to 72%. Neither Stone's data nor the run data allow proving that the second reviewer must be from another vendor.

## 5. Unavailable reviewer

- In the runs 167 of 1,761 review attempts failed (9.5%), 155 of them because of quota. These are the four check steps in development and architecture; together with the review and mrreview reviewers 197 of 1,955 (10.1%), and if the arbiters and the semantic gates of architecture are added, 208 of 2,064 (also 10.1%). At least one failure occurred in 155 of the 486 runs that had these steps (31.9%). On GitHub a limit or skip message instead of a review was on 14% of PRs. These are shares of different units; they cannot be compared directly.
- On GitHub the PR gets merged anyway, and search counts it as reviewed. The orchestrator puts in a substitute and does not go on without a review.
- The price of the substitute is a loss of independence. Of 360 accepted runs (in 5 more the first-reviewer step was carried over from an earlier run) the first reviewer was Claude in 121, and **both reviewers were Claude in 33 (9%)**. For 08-12.12 there were 31 such runs of 103. In all 33 the Claude Tech Lead was assigned from the start, while the Claude first reviewer came in place of the assigned Codex. In the final `STATUS` file none of the 33 has a note that the check became single-vendor; who worked is visible only in `run.json` and `events.jsonl`. The orchestrator does have a note about a lost guarantee, but for one role in another process (architecture), and in these runs it was never needed: all 312 steps were done by the assigned reviewer.

## 6. What this gives the research

1. The question "which vendor reviews better" is weak: in the first wave no difference is seen, in the runs Fable versus Codex is unresolved, and for Haiku vendor and model strength are not separated. On code by Codex the result depends on the definition of a defect ([vendor-grid.md](vendor-grid.md)). A stronger question is **"what evidence did the reviewer have: did it read or did it run"**. In 85 of the 118 problems stopped by the second reviewer, changes were found only in tests and reference values (the default class). Whether reading the diff catches them, I did not measure: only those that reading missed are visible.
2. A hidden layer: **who actually did the check**. On GitHub these are late and empty reviews. In the runs - the name `claude_haiku`, under which Fable worked. In both cases the visible record does not match what happened.
3. A testable hypothesis for GitHub: PRs where CI passed before the merge get fixed less often than PRs with only an AI review. Agrawal (NeurIPS 2026 workshop) points the same way: three models from different families err together in 17.0% of cases instead of the 3.0% expected under independence, and if disputed cases are given not to another model but to `pytest`, fewer wrong changes are accepted (8.5% versus 13.6%) and more correct ones (78.9% versus 45.1%).

## 7. Limitations

- One owner and mostly one project. The numbers cannot be transferred to other teams.
- Tech Lead is not the ground truth. In 4 of 122 cases there is no defect in its report, and what it also missed is not visible here.
- The substitute was triggered by quota, not by lottery. Tasks differ from day to day.
- The outcomes differ: on GitHub it is a fix within 30 days, in the runs - a rejection by the second reviewer.
- I did the labelling of the 122 cases, seeing the reviewer's name. The feature "a change outside tests" is fairly objective, but there was no blind check.
- The dates of model changes are from commits; the working copy could have changed earlier. For `claude_haiku` the boundary was checked by price, for the others it was not.

## 8. Corrections of 17.12.2026

Found by a review of the document by other models; I confirmed each one in the data (`runs-analysis/recheck.out`).

| Was | Now | Why |
| --- | --- | --- |
| "the unavailability rate matched" | cannot compare | 9.5% is a share of attempts, 14% a share of PRs (earlier 12% stood here); by run 32% |
| 87 stopped of 467 | 45 of 412 tasks | 55 runs are continuations of earlier ones |
| periods: p = 0.16 / 0.002 / 0.21 | 0.14 / 0.004 / 0.58 | the cells mixed different Tech Leads |
| "model strength matters more than vendor" | unresolved | for Haiku vendor and strength are not separated |
| "let through means did not see" | "did not write it into the review" | the text cannot tell what the model saw |
| "reading the diff almost never catches them" | not measured | those caught by reading were not counted |
| Haiku and Fable boundary 13:42 / 14:51 | 14:48 / 15:07 | earlier the start time of runs stood here, not of steps |
| Copilot and Codex: 385 reviews | 357 | only slice A of 3,874 PRs kept; there were no reviews on their own PRs among them |
| 121 rejections in 103 runs | 122 in 105 | round 2: the Tech Lead decision in a continued run used to be lost (6 decisions, one of them a rejection); 103 was a counting error |
| "8 changes without a Tech Lead decision" | 2 | the same |
| "117 of 121 refer to failed tests - an independent check" | 110 of 122, this does not check the split | the search pattern also caught phrases like "no failures" |
| 20 handoffs to Tech Lead not mentioned | described in section 2 | the first reviewer has a third verdict |
| "108 of 122" | 110 of 122 | round 3: the number did not match the saved script; negations ("no tests failed", "тесты не упали", Russian for "tests did not fail") are now dropped, this does not affect the count |
| "every vendor raised" | "one reviewer seat raised" | round 3: the share was counted by agent, not by vendor |
| "Tech Lead runs the tests" without a caveat | by its own reports, 452 of 505 | round 3: tool calls are not recorded in the logs |
| fourth verdict not mentioned | 14 `NOT_APPLICABLE` steps | round 3 |
| second reviewer "runs the tests" | it is instructed to; in 10 of 122 rejections the agent could not run commands | round 4: the agent settings were checked (`round4.out`) |
