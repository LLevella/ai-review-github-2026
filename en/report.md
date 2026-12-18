# Who actually checks the code that AI writes

Full report on all lines of the research, 11-17.12.2026. The research is by [Llevella](https://www.linkedin.com/in/irina-karaatay-709099167/); the calculations, labelling and text were done with Claude. On 17.12.2026 the report, data and labels were checked by other models (GPT, DeepSeek, Gemini, a separate Claude). Confirmed errors are fixed, numbers recalculated (part 12).

**How to read.** Part 1 - conclusions on one page. Parts 2-10 - each line of work: question, data, result, how we tried to refute it. Parts 11-13 - data traps, limitations, next steps. Appendices - the source documents in full, with plans, deviations and errors. Early appendices contain conclusions that were later refuted. If numbers differ, the numbers in the main part are correct.

**Notation.** PR - pull request, a request to merge code. OR - odds ratio: 1 means "no difference", the 95% interval is in brackets; if it includes 1, the effect is not shown. "Same vendor" - the code and the review were made by models of one company. "Fixed later" - a fix commit changed the PR's lines within 30 days after the merge.

## 1. Main findings

The overall question: **can GitHub data show who checked what before the merge, and what an AI reviewer misses?**

| Line of work | Question | Answer | Reliability |
| --- | --- | --- | --- |
| Hidden layers (part 3) | Can GitHub fields be trusted? | Not always. The "newcomer vs insider" gap shrinks from 84.5 to 30.5 pp if status is counted at the time of the PR | Checked, one project |
| Independent review (part 4) | Is an agent's PR approved by a person who did not take part in it? | Less often than human PRs: 19% vs 43% of PRs, OR 0.29 (0.14-0.58); averaged over projects 35% vs 49% (p = 0.06) | 32 projects. By project the difference is borderline, without Devin it is not visible; the PR requester is identified approximately |
| Scale in 2026 (part 5) | Who writes and who reviews? | PRs with the Claude Code signature: 1.8% of all PRs in January, 20.2% in November. Most AI code in the samples is merged without a visible reviewer | Preliminary |
| Noticed or not (part 6) | Why did a defect get through AI review? | In 31% of cases there was no AI review before the merge. If there was, the AI named the defect in at least 6% of cases, partly in another 6% | Preliminary |
| Gemini's exit (part 7) | Did things get worse without the AI reviewer? | Not shown: OR 1.41 (0.85-2.34). In 88 of 180 projects most PRs were left without AI review, and humans did not make up for it: the share of PRs a person reviewed changed by +0.6 pp (-2.2...+3.8) | Per a plan written in advance |
| Same vendor (part 8) | Is a reviewer from the same vendor harmful? | No noticeable harm: OR 1.14 (0.92-1.41). On defects only the Codex x Codex pair stands out | Main outcome per plan, Codex post hoc. The "defect" labels are preliminary |
| The author's orchestrator (parts 9-10) | Are there analogues and the same patterns? | No full analogue found. As on GitHub, the reviewer almost never wrote into its review what it missed | Preliminary, one project |

**Three conclusions that link all lines of work:**

1. **A record of a review and the review itself are different things.** "There is AI review" includes reviews after the merge and messages about limits: in the first wave (1,081 PRs) a real review before the merge was present in 65%.
2. **The outcome "fixed later" is more dangerous than it looks.** In 34-47% of PRs with a found fix it is not a behaviour defect or is an unclear case (three datasets, one strict rule; a PR counts as having a defect if at least one fix repaired a defect). In the Gemini story the increase is visible only in some projects and only on all fixes; on defects it is absent. Some real defects were named by the reviewer, but they were fixed only after the merge.
3. **The question "which vendor is better" is weak.** On GitHub no overall noticeable harm from the same vendor is visible. A stronger question is what the reviewer had in hand: only reading the code, or running the tests.

## 2. How the research went and what data were collected

First there was a pilot on one project, then a check of my own conclusions (some of them did not hold), then the scale of all of GitHub and three lines of work: noticed or not, the reviewer's exit, the vendor grid. The last two were done per plans written before data collection.

| Dataset | Size | Used for |
| --- | --- | --- |
| psf/black | 600 closed PRs, of them 510 by humans; 450 merged PRs with git history | Hidden layers, base shift, CI |
| Agent PRs and humans in the same projects | 399 agent PRs; 5,728 PRs for comparison, of them 924 in 32 team projects | Independent review |
| 2026 slice | 3,874 agent PRs from 2,329 repositories, 1,823 commits of six model families, monthly GitHub volumes | Who writes, who reviews |
| Fixes, first wave | 1,138 PRs of the natural sample and 596 PRs of the targeted sample | Vendors, benefit of review |
| Defects with AI review | 205 defects from 151 PRs | Noticed or not |
| Gemini's exit | 180 repositories and 90 control ones (178 and 87 in the analysis), 1,911 PRs | Before and after the shutdown |
| Author x reviewer grid | 2,444 PRs from 1,992 repositories, control 1,155 PRs; after removing PRs with AI reactions, PRs of the Codex column from 6 October and reviews found by hand - 652 | Same vendor vs other vendor |
| Orchestrator runs | 595 runs, 02.11-16.12.2026, of them 467 development runs on 412 tasks; aggregates only | Comparison with GitHub |

**How the outcome was found.** For each merged PR, commits with the words fix, bug, revert and similar within 30 days after the merge were taken. `git blame` was used to check whether they change lines of this PR. The first labelling of 40 cases showed a precision of 62% strictly and 75% counting partial ones (the labels themselves were not kept), so in the last two studies every fix is labelled: defect or not. If the PR's target branch was deleted or less than 30 days had passed since the merge, the outcome is unknown and such PRs are excluded (except 2 PRs in part 7; without them the conclusions are the same). Also excluded are PRs where none of the checked files is suitable (34 in the grid) or the merge data could not be read (4). Whether `git blame` linked the fix to the PR correctly was not checked separately.

**How the effect is estimated.** A GEE logistic model with clustering by repository and adjustment for PR size. In parts 7 and 8 the fix titles were labelled blind: the rater did not see the author, the reviewer or the group (though the title itself sometimes named the vendor). The grid was labelled by four raters (two Claude, GPT, Gemini), the Gemini study by three. In parts 6 and 10 there was no blind labelling.

## 3. Hidden layers: which GitHub fields cannot be trusted

Pilot on psf/black. Question: do the conclusions change if we restore what is not visible in the data? Details: the early plan (not published), verification: [appendix C](appendices/verification.md).

- **The author's status comes from the future.** GitHub returns `authorAssociation` as of the time of the request. By it, the share of merged PRs is 7.8% for NONE and 92.3% for CONTRIBUTOR. If for the same 452 PRs merges before the PR was opened are counted, it is 61.8% and 92.3%. Of 159 authors labelled CONTRIBUTOR who had no earlier merge in the sample, only 5 had one in the full history: the rest most likely got the label later.
- **Agents are invisible.** 99 of 510 human PRs carry traces of AI agents, though the author is recorded as a human (121 with a broader search). This is a lower bound. In the main history after squash, the trace is visible for only half of these PRs.
- **History is rewritten.** 23.3% of human PRs had a force-push (119 of 510). The McIntosh group (Sun, Randrianaina et al., ASE 2026) found 26% on 935 thousand PRs.
- **A CI re-run is often not a repeat.** In 30 of 34 PRs with `run_attempt > 1` it is a maintainer approving CI, not a restart after a failure. CI waited for approval in 29 of 30 PRs by authors without earlier merges and in 1 of 43 others.
- **CI checked the wrong tree.** In 45% of PRs (33 of 73 random ones), other people's commits landed in main after the CI run and before the merge. No harm from this is visible: if the base moved in the same files, main was red in 2 of 24 cases, otherwise in 6 of 49 (p = 1.0). There are few data. On a larger group the shift is known only from the commit date, and this measure is crude: 11.1% vs 14.4%, p = 0.37.
- **CI did not check everything that main checks.** After 49 of 392 green PRs, main turned red (52 counting failures hidden by a re-run). In 22 cases a build failed that had not been run in the PR: until 01.11.2026 main built all variants of the package, and PRs built two or three. After the project aligned the matrices, there were 0 such cases out of 93. Another 14 are tests on `windows-11-arm`, 13 are other; their causes were not analysed from the logs.

Refuted along the way: "the merged patch differs from the PR patch" (16 of 18 cases are a quirk of `git patch-id`).

## 4. Independent review of PRs from agents

The first finding looked loud: in 84% of merged agent PRs at most one human is visible. The check showed that this is a property of personal projects: in 96 of 124 repositories human PRs have the same share.

**What survived.** In 32 team repositories I counted whether an outsider approved the PR: a person who did not open it, did not write its commits and, as far as can be seen, did not ask for it. Agents here are the Copilot, Claude, Devin and Cursor accounts. 19% of PRs from agent accounts (43 of 226) and 43% of PRs from human accounts (301 of 698) were approved this way. Adjusted for size, OR 0.29 (0.14-0.58). Averaged over projects, 35% and 49%, and here the difference is borderline: p = 0.06. Capy and SonarQube Agent (39 PRs) were not in the agent list. With them, 22% vs 43%, OR 0.35 (0.16-0.76), by project 33% and 49%, p = 0.048.

**Who then approves an agent's PR.** Often the requester, but GitHub does not show this directly:

| How the requester is known | PR | Merged by the requester | Approved only by the requester | Approved by an outsider |
| --- | --- | --- | --- | --- |
| Named in the description (all are Devin PRs) | 59 | 49 | 49 | 0 |
| Inferred from the commit author | 121 | 60 | 29 | 19 |
| Not found | 46 | - | - | 24 |

This is an approximation, but not a bad one: where both signs are present, they matched in all 49 PRs. If the requester is not found, the approval counts as an outsider's, even if the requester approved it. Among PRs with a known requester only, the gap is larger: 11% vs 49%, averaged over projects 23% and 52%, p = 0.002.

**Why the number became more modest.** Earlier this place said "9.6% vs 38.1%", under the rule "not the author and not the one who merged". People usually merge their own PRs (476 of 698), while an agent's PR is almost always merged by someone else (225 of 226), and that person's approval did not count under this rule. Among PRs merged by someone other than the author, there is no difference under this rule: 10.4% and 8.1%.

**What this does not mean:**

- **Agent PRs are not left entirely without a human.** 56% of agent PRs and 45% of human PRs get at least some approval; the difference is not shown (OR 1.53, 0.71-3.29) and rests on one agent: without Devin OR 0.84 (0.43-1.67). Outsider approval without Devin: OR 0.39 (0.16-0.92), but averaged over projects 32% and 37%, no difference is visible (p = 0.38). If Capy and SonarQube Agent are added, it is not visible across all PRs either: 0.54 (0.20-1.48).
- **Whether it is about the account or about the agent's code itself cannot be said.** 47% of human PRs in these projects carry traces of an AI agent (49% if Capy is counted too). An outsider approved 41% of such PRs and 45% of the rest. No difference was found, but the interval is wide: OR 0.86 (0.43-1.74).
- **There is no conclusion about code quality.** Tests are touched by 50% of agent PRs and 58% of human PRs (OR 0.81, 0.43-1.53). The intervals are wide. Weakening of checks (`noqa`, `@ts-ignore` and similar) is present in 10 of 226 agent PRs and in 4 of 116 human PRs without agent traces. There is no reliable conclusion: the answer depends on the model, OR from 1.30 (0.63-2.66) to 3.23 (1.02-10.21). If PRs where more such lines were added than removed are counted, there are 9 and 2, and agents are higher: OR 2.36 (1.03-5.45) without size adjustment, 7.55 (1.79-31.84) with it. But these are 11 cases, and a simple test finds no difference (p = 0.35). This is a hypothesis for a larger sample.

**What is already known without us.** Peralta et al. (arXiv 2605.22534) found that 79% of 364 merged agent PRs have no visible comment cycle. Agarwal et al. (arXiv 2607.07980) compared agents and humans on independent review: the answer depends on whether the person who launched the agent counts as independent. Duma et al. (arXiv 2605.02273) compared agents and humans in the same projects: agent PRs have some review no less often (71% vs 65%), human review is missing almost equally often (69.9% and 69.2%), but only 8% of agent PRs with a review were reviewed by humans only, vs 25% for humans. Canelas dos Santos et al. (MSR 2026): agent PRs are more often merged automatically. Manji (arXiv 2610.28683): in one startup 27% of merges rested only on an approval that an agent submitted through the tech lead's account. In these works I did not find two things that are here: agent PRs from the agent's own account are separated from human PRs with agent traces, and whether the requester approved such a PR is counted separately. Agarwal et al. have a close measure: PRs in whose discussion the only human was the author - 40% for agents and 22% for humans. In the first sample, 100 of 396 PRs were merged by the agent account itself.

Details: the early plan (not published), verification: [appendix C](appendices/verification.md).

## 5. Who writes and who reviews in 2026

- **The main flow of AI code comes from human accounts.** PRs with the Claude Code signature: 161 thousand in January, 7.56 million in November. Agents with their own accounts gave 1.6% of this number in November, and 182% in January. In January agent accounts had almost twice as many PRs as those with the Claude Code signature, in November 60 times fewer. A dataset collected only from agent accounts now misses almost all of this flow.
- **Codex also writes from human accounts.** PRs with a `codex/` branch: 232 thousand in January, up to 1.17 million in November; in the sample 99.5% were opened by ordinary accounts. This is an upper estimate: the word "codex" is in the description of 99.7% of such PRs in January and of only 9.3% in November. The idea itself is not new: the AIDev dataset already finds Claude Code by signature and Codex by branch. What is new here is the month-by-month course up to November 2026.
- **Most often there are no traces of a reviewer.** From 51% (OpenAI code) to 82% (DeepSeek; 79% without 18 commits that name the tool `DeepSeek Harness` rather than the model) of PRs are merged without a single reviewer. These are shares of the sample; a review after the merge also counts here.
- **Copilot and Codex advise rather than decide.** In other people's PRs, their 357 reviews contain not a single formal approval and not a single rejection. For Copilot this is the default setting: the right to approve is turned on by the owner or an administrator, since 01.09.2026. Codex approves differently, with a 👍 reaction: in this slice it is on 54 of 3,841 other people's PRs, on 21 before the merge (reactions were collected for 99% of the slice). For 34 of these 54 no other AI reviewer is recorded, i.e. the slice slightly undercounts AI review. CodeRabbit approves in 21% of reviews and requests changes in 28%.
- **On GitHub, PRs of the Copilot agent are reviewed almost only by Copilot.** Copilot review is on 27.9% of Copilot agent PRs, any other AI reviewer on no more than 1%. But before the merge Copilot gives a real review in only a third of such cases (43 of 130 in the sample).
- **The reviewer becomes an author.** Until September, "co-author Gemini" is mostly the bot reviewer Gemini Code Assist. 62% of such PRs had no human reviewers, but some of them had another AI reviewer.
- **About half of later fixes are made with AI, and this is the normal level.** The AI label is on 51% of fixing commits and on 55% of other commits to the same files (53% across the whole sample).

Details, with tables by month and by model: [appendix D](appendices/ai-authors-reviewers-2026.md).

## 6. Fixes after the merge: does AI review help and what did it miss

### 6.1. First wave: PRs with and without AI review

PRs with AI review are later fixed more often than PRs without it: OR 1.60 (1.14-2.24). This is an association, not harm from the review: the bot is probably installed where bugs are looked for and fixed. Checking this on PRs where the review came too late was not possible: a late review can itself lead to a fix.

The "same vendor vs other vendor" comparison showed no difference: OR 0.96 (0.52-1.77) on 525 PRs reviewed before the merge. The sample was small, so the question moved to the grid (part 8). Details: [appendix E](appendices/fix-outcomes.md).

### 6.2. Noticed, missed or too late

We took 205 defects that were fixed after the merge of PRs with an AI reviewer. These include 35 build fixes and 29 interface fixes; there are 141 behaviour defects in the strict sense. In 35 cases the fix touched only the PR's tests, documentation, comments or generated files; without them the shares are almost the same. Labelled by one rater (Claude).

![What the AI reviewer did with 205 defects](../figures/en/fig1_noticed.png)

- **31% of defects were not looked at by any AI before the merge:** in 18.0% the review came after the merge, in 13.2% the bot reported a limit, a skip or a failure.
- **Of the 141 defects that the AI looked at before the merge** (the number coincides with the previous one by chance; this is a different set), the AI named the defect in 6.4%, partly in 5.7%. In 69.5% there were comments, but no match with the defect was found; in 18.4% there were no line comments. This is a lower bound: comments far from the fixed lines were read only partly.
- **The AI did not see the latest version.** In 63 of 103 checked PRs there were more commits after its last review.
- **Across all 1,081 PRs with an AI reviewer**, a real review before the merge was present in 65.0%.

This is not the reviewer's recall: defects found and fixed before the merge are not in the sample. One cannot write "AI misses 94% of defects". Details: [appendix F](appendices/noticed-or-missed.md).

## 7. Natural experiment: the exit of Gemini Code Assist

On 17.07.2026 Google closed the consumer version of the reviewer. Within a week its reviews fell from 36,580 to 3,721 PRs. The decision was made by the vendor, not by the teams, so selection interferes less than usual. The plan was written before data collection: 180 repositories where before the shutdown Gemini was on at least half of PRs, vs 90 with CodeRabbit, before and after.

![Fixes after Gemini's exit, difference in differences](../figures/en/fig2_exit.png)

- **The main analysis did not confirm harm:** OR 1.41 (0.85-2.34). If only repositories where the "before" condition holds on real reviews are kept, 1.61 (0.93-2.80).
- **Where AI review remained on less than half of PRs** (the group boundary was set after the plan; reviews after the merge also count), there are more fixes relative to the control: OR 1.77 (1.00-3.13), p = 0.049. This is borderline, and there is no stable conclusion here. If only reviews before the merge are counted, 1.75 (0.99-3.08); if a 👍 before the merge counts as a review, 1.66 (0.94-2.93). Within these projects themselves there is no increase: 1.05 (0.72-1.54) in the same model. The difference comes from a drop in the control group, 0.60 (0.39-0.91). Only the fixes that are not defects fell (from 11.6% to 5.2%); I do not know why. The control is not ideal either: in 27 of its 90 repositories CodeRabbit looked at less than half of PRs after the shutdown of Gemini. Without them 1.92 (1.04-3.53), on defects 1.04 (0.49-2.20), main analysis 1.53 (0.89-2.65).
- **On labelled defects there is no effect:** 0.99 (0.50-1.96), with GPT and Gemini as raters 1.06 and 1.10. In 131 of 389 PRs with a fix it is not a defect: CI, documentation, tests, style, interface or an unclear case.
- **What changed for certain.** In 88 of 180 repositories most PRs were left without a real AI review, 16 kept Gemini, 76 have another AI reviewer. Humans did not pick it up: in the 88 projects they looked at 17% of PRs on average before and 18% after, a change of +0.6 pp, 95% interval -2.2...+3.8 (bootstrap over repositories, computed after the analysis); in the control -1.2 (-4.1...+1.7). If people made up for the lost AI review at all, it was by no more than 4 pp, although PRs with no reviewer at all rose from 9% to 71%. The measure is whether a PR had a person with a review, not the number of their comments.

**Whether replacing the reviewer helped cannot be known:** in 56 of these 76 repositories other AI reviewers already looked at no less than half of PRs before the shutdown. 20 crossed this boundary, 19 entered the model. And it is not always a replacement: a completely new reviewer took half of PRs in only 6 of 19, and in 7 more it appeared where another one was already present.

One also cannot say "without an AI reviewer defects did not increase": the interval allows the odds to almost double. Details: [appendix G](appendices/reviewer-exit.md).

## 8. The author x reviewer grid: is a same-vendor reviewer harmful

Three authors (Claude Code - by the signature in the description, Codex - only by the `codex/` branch, the Copilot agent - by account), three reviewers (Claude, Codex, Copilot), 8 cells, after cleaning 259-320 PRs in each, only with a real review before the merge. The plan and the refutation rule were written in advance: if the upper bound of the interval is below 1.5, there is no noticeable harm.

![Same vendor and Codex x Codex: odds ratios](../figures/en/fig3_grid.png)

**Main outcome: no noticeable harm is visible,** OR 1.14 (0.92-1.41). The margin to the boundary is small: in PRs without human reviewers the upper bound is 1.49, and if the Claude Code author is removed, 1.28 (0.97-1.70), the Codex author - 1.09 (0.63-1.91). These two checks outside the plan have less data, and they give no answer. The outcome is measured with error, and such error usually pulls the OR toward 1. In 5.9% of PRs another reviewer from the list showed up before the merge; without them 1.13 (0.91-1.40).

The "defect" labels are preliminary: agreement with a human on 50 PRs is 66%, kappa 0.35. The check continues.

**On labelled defects there is one exception.** The "same vendor" OR is 1.41 (1.09-1.83), but it comes mostly from one cell. Without it, OR 0.90 (0.50-1.60):

| Share of PRs with a defect | Reviewer Claude | Reviewer Codex | Reviewer Copilot |
| --- | --- | --- | --- |
| Author Claude Code | 14.4% | 12.2% | 10.5% |
| Author Codex | 12.0% | **20.1%** | 9.8% |
| Author Copilot agent | no data | 13.1% | 11.1% |

Checked explanations of the Codex x Codex pair:

| Explanation | Check | Result |
| --- | --- | --- |
| Errors of one rater | Four blind raters: two Claude, GPT, Gemini. OR from 2.12 to 2.32 | Not confirmed. But all of them saw only titles, and without labelling the cell does not stand out: 1.40 (0.92-2.15) |
| The projects are just like that | PRs of the same projects without AI review. But 73% of the "unreviewed" PRs in the Codex column are marked with its 👍 (42% before the merge), and from the start of October it almost stopped giving it. Another 90 of 1,321 control PRs turned out on reading to have AI review. Without all of them, the Codex x Codex cell keeps 29 PRs and 6 defects, the difference from the grid 2.37 (0.56-10.00), p = 0.24 | **Not checked:** too few clean PRs. With the full control it was p = 0.015; this argument is withdrawn |
| The reviewer found it, but it was fixed after the merge | Fixes and comments in the same file were read for 263 PRs by Claude, GPT and Gemini | Not resolved. For named defects the excess is present in all calculations (OR 3.2-10.9), for not named ones OR 1.41-1.90 (1.37-1.91 if one model assigns both the class and "named"); the lower bound is above 1 in only 2 calculations of 12, both by Gemini. Defects without a comment in the same file (about a third) were counted as not named without reading |

The excess is visible in the first day after the merge (by the earliest fix): OR 3.11 (1.60-6.04), later 1.32 (0.63-2.78). But it cannot be shown that these two numbers differ: their ratio is 2.35 (0.83-6.66), p = 0.11; for the other raters p is from 0.10 to 0.25.

The Codex author is identified only by the branch name, and after the spring it is unreliable (part 5): Codex is named in the description, title or commits for 43% of PRs of this author and for 53% of PRs of the Codex x Codex pair. If only these are kept, OR 1.98 (1.04-3.77); if only the rest, 2.40 (1.26-4.55). The effect does not depend on this marker, but whose code is in half of the PRs is not known for certain.

**Can say:** no overall noticeable harm from a same-vendor reviewer is visible. **Cannot say:** "Codex is blind to Codex's errors". The effect was found post hoc, in one cell of eight; it is a hypothesis. Details: [appendix H](appendices/vendor-grid.md).

## 9. Does anyone have a process like the one in the author's orchestrator

Such a process as a whole was not found in published systems. Separately, almost all of its parts already exist elsewhere: roles from different vendors, cycle limits, stopping on failure, a log. These parts are not new.

No independent checker that is required to make a new attack was found within the search. A marker that the check has become weaker partly exists elsewhere, for example in ARIS, SathiaAI and tagteam. Whether anyone checks that a repeated objection is the same thing in other words is not established: there was no proper search for this feature. The closest work in idea is Ali, arXiv 2611.05390: a decision can be reversed only with verifiable evidence. Such a rule has a cost: it also blocks useful fixes.

Details: [appendix I](appendices/orchestrator-analogues.md).

## 10. Orchestrator runs vs GitHub

595 runs by one owner, mostly one project. Only aggregates here.

| Question | GitHub | Runs |
| --- | --- | --- |
| The reviewer named the problem it let through | 6.4%, partly 5.7% of 141 (test fixes are not counted as defects); production code only: 7.4% and 5.7% of 122 | 4.2%, partly 4.2% of 118; production code only: 4 and 2 of 33 |
| Reviewer unavailable (the units differ) | 14% of PRs | 9.5% of attempts, at least once in 32% of runs |
| What next | The PR is merged | A replacement is assigned; no continuing without a review |
| The AI reviewer stops a change | 0 formal decisions in 357 Copilot and Codex reviews | Codex rejects 50% of steps |

- **The reviewer almost never wrote the missed problem into its review.** This holds in both datasets. Whether it saw the problem cannot be told from the text.
- **The second reviewer, who by assignment runs the tests itself, rejected 122 changes accepted by the first.** Of these, 85 are edits only to tests and reference files (the default class), 33 to production code; in 4 of these the defect is not named in the report. How many such cases reading caught was not measured.
- **A weak model is not a check.** Haiku 4.5 rejected nothing in 54 steps. On 04-08.12, with the same second reviewer, it missed production code defects in 11 of 31 cases, Codex in 0 of 20 (p = 0.004). Before 04.12 no difference is visible: 2 of 21 vs 6 of 223 (p = 0.14). Vendor and model strength are not separated here. The comparison of Fable 5.2 with Codex is not resolved (p = 0.58, Codex has 8 cases).
- **One reviewer sees about half** of what four see. In panels, 45% of important comments were raised by only one. Something similar is already published: 56.8% of 294 defects are seen by exactly one model (Stone, Zenodo 21328807).
- **The name is not the model.** Since 08.12.2026, Fable 5.2 worked under the name `claude_haiku`.

Details: [appendix J](appendices/runs-vs-github.md).

## 11. Traps that change conclusions

This is the most transferable part of the work: each trap can be checked in any PR dataset.

| Trap | Confirmed by | What to do |
| --- | --- | --- |
| "There is AI review" is taken as "reviewed" | Review before the merge in 65.0% of 1,081 PRs | Compare the review time with the merge, read the text |
| The word fix is taken as a defect | In 131 of 389 and in 236 of 552 PRs the fix is not a defect or is unclear; in the same group OR 1.77 on all fixes and 0.99 on defects | Label fixes blind |
| "Fixed later" is taken as "missed" | Of the grid defects the reviewer named 11-15%, with partial ones 13-23% | Split the outcome into "named" and "not named" |
| A comment next to a fix is taken as a hit | 33% of defects have one nearby, 11-15% are named in the text | Match meaning, not lines |
| `authorAssociation` is taken as the status at the time of the PR | The 84.5 pp gap turns into 30.5 | Count the author's earlier merges |
| A green PR is taken as "everything main checks has passed" | In 22 of 49 cases main failed on a build that was not in the PR | Compare the CI matrices in the PR and in main on the merge date |
| `run_attempt > 1` is taken as a restart | 30 of 34 are a maintainer approving CI | Look at the outcome of the first attempt |
| `timelineItems.totalCount` is taken as the number of the needed events | Force-push "in 100%" instead of 23.3% | Use `filteredCount` |
| Agents are searched for by accounts | In November this is 1.6% of the Claude Code flow | Search for signatures and trailers |
| A deleted branch is taken as "not fixed" | 57 grid PRs, 33 Gemini, 64 first wave | Count the outcome as unknown |
| A bot is taken for a human | 60 bots among the "humans" in the whole sample, 30 of them in team projects: GraphQL returns the login without `[bot]` | Use the account type; 5 of the 60 are humans by type, they are visible only by name |
| A bot's service message is taken as a review | 96 grid PRs: "review disabled", "paused" | One rule for service messages in all calculations |
| A silent approval is taken as no review | Codex without comments often gave only a 👍: this is so for 381 of 523 "unreviewed" PRs (73%, before the merge 42%) in the Codex column. Since October 2026 there are almost no reactions, and the silence became invisible | Collect reactions too, not only reviews and comments |
| AI review is searched for by a list of known bots | For 90 of 1,321 "unreviewed" PRs the AI review came from `github-actions`, a home-made app or a human account | Search the text of messages and read what is found |
| A bot's reaction is taken as a review | RecurseML puts ❤️ right after the PR is opened (median 5 seconds, 265 of 266 within the first 15), it leaves no reviews | Compare the reaction time with the PR opening |
| The share of AI fixes is given without a baseline | 51% of fixes, but also 53-55% of other commits | Compute the same share on all commits |
| An API limit looks like an empty response | Part of the data on 16.12 had to be collected again | Stop on an error, watch the share of empty responses |

Full list: [appendix K](appendices/research-log.md), section 3.

## 12. Limitations

- **All labels were assigned by models.** Labelling everything by hand is impossible because of the volume: 1,424 PRs (575 in the grid, 195 in the control, 389 in the Gemini study and 265 on the "named or not" sheet, where a PR has up to 5 fixes and up to 20 reviewer comments), and every item was labelled by three or four models. So a human checks a random sample. In the grid these are two Claude, GPT and Gemini; in the Gemini study, Claude, GPT and Gemini. The "defect" labels are preliminary: agreement with a human on 50 PRs is 66%, kappa 0.35. The check continues. In parts 7 and 8 the fix class was determined only from commit titles; in part 6.2, for about 90 fixes the commit message was also read; in part 10, the second reviewer's report. "Named or not" is judged from truncated texts of the comment and the fix. The sheet for the human check, `LABEL-CHECK-50.xlsx`, was filled in on 18.12.2026 (appendix L). Labelling rules: [appendix L](appendices/labelling-rules.md).
- **Models also assess models of their own vendor.** In the grid, labels were assigned blind and matched in pairs of raters in 87-95% of cases, across all three vendors at once in 84%. Blinding is incomplete: in 28 of 575 rows the title itself named the vendor. The "named or not" sheet is not blind to the reviewer: the Codex comment format remained in 118 of its 120 PRs, and long comments are truncated in 44% of PRs with Claude review and in none with Codex. In part 6.2 and in the orchestrator runs only Claude labelled, and not blind.
- **The samples are not random.** GitHub search returns results in its own ordering. Review outside GitHub is not visible.
- **30 days is a short window, and the fix search is not complete.** Fixes that only add lines are not visible, nor are some fixes of PRs merged by rebase from several commits. At most 8 files per PR, 40 commits per file and 5 fixes were checked, so the share of fixed PRs is undercounted, and differently for different vendor pairs. On PRs where nothing is truncated, the effects are larger, but so are the intervals: in the grid all fixes 1.29 (0.87-1.90), defects 2.03 (1.22-3.38); for the Gemini shutdown the main OR on PRs of up to 8 files is 2.05 (0.98-4.30). So "no noticeable harm is visible" refers to what this search is able to see.
- **Codex almost never leaves reviews without line comments** (0.6% vs 25% for Claude and 31% for Copilot). If only PRs with such comments are taken, the grid conclusions are the same: 1.16 (0.93-1.45) on all fixes, 2.43 (1.41-4.20) on defects for Codex x Codex.
- **Associations, not causes.** The Gemini experiment is closest to a causal conclusion, but there too the teams chose the replacement themselves.
- **The Codex x Codex pair was found post hoc**, and the Codex author is identified by the branch name; a new sample is needed.
- **"Exactly one reviewer" in the grid was checked against the list of known bots.** I searched for reviews via `github-actions` and from human accounts only in the control; in the grid itself they may have remained.
- **Orchestrator runs** - one owner; the reviewer replacement was triggered by a quota, not by lot.

**Reproducibility.** Full raw GitHub responses are saved for 6,511 of the 6,524 PRs that were in the analysis before cleaning. Of the recomputed outcomes, 2,658 can be compared (for the rest the target branch was deleted or there are no data), and 2,657 matched; the only discrepancy is a fix made after the collection.

**Review by other models, 17.12.2026.** The report, documents, data and labels were checked by GPT, Claude and DeepSeek; Gemini consolidated the comments. I checked each comment against the data and edited the documents only if it was confirmed. Data errors were found (deleted branches, service messages, bots instead of humans, 28 days instead of a month), as well as conclusions that were too strong. The main conclusions held; withdrawn: "agent code is not worse", "placebo", "AI fixes AI". What changed is recorded in the "Corrections 17.12.2026" sections of the appendices; the course of the review is not part of this repository.

## 13. What to do next

1. **Label another 100 PRs by hand.** 50 labels were checked on 18.12.2026. The "defect" labels are preliminary: agreement with a human on 50 PRs is 66%, kappa 0.35. The check continues: by the rule written in advance (appendix L), a human labels another 100 PRs. The main outcomes in the plan do not depend on the labels.
2. **Check Codex x Codex on new data:** only Codex x Codex and Codex x Copilot, together with PRs where Codex gave only a 👍 (i.e. PRs before October 2026; later it gives almost no reactions), full texts, labelling by the code rather than by the title, the outcome "defect not named" set in advance.
3. **Change the question from vendor to evidence:** do PRs where CI passed before the merge differ from PRs where the code was only read by AI.
4. **Close the gap in the literature, if it is confirmed:** does the reviewer see the author's rationale, and is it from the same vendor. Works that cross both factors were not found with one search.

