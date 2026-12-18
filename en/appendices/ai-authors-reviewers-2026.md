# AI authors and AI reviewers on GitHub, 2026: who writes, who checks, how it changed month by month

> Corrected on 16.12.2026 and 17.12.2026. What changed and why - in section 9.

12.12.2026. Continues the early plan (not published) and [verification.md](verification.md). Scripts and raw responses are in pilot/ (not published): `ai_year*.py`, `ai_family*.py`, the 17.12 check - `ai_year_recheck.py`, `cursor_self_review.py`, `ai_year_codex_branch.py`, `round2_firstwave.py`, `round3_firstwave.py`.

## 0. Key points

1. **The main stream of AI code is not visible if you search for agentic PRs only by agent accounts.** PRs signed "Generated with Claude Code" almost all (712 of 719 in the sample) come from human accounts. Their number grew from 161 thousand in January to 7.56 million in November: that is 20.2% of all GitHub PRs in the month (in January it was 1.8%). The second such stream is `codex/` branches: 232 thousand in January, up to 1.17 million in November. This is an upper estimate: after April, the descriptions of such PRs less and less often contain anything from Codex (section 2). The AIDev dataset searches for both streams by signature and branches, not only by accounts, so the method itself is not new (section 8). All agents with their own accounts (Copilot, Devin, Cursor, Jules, Claude app) together give 1.6% of this volume in November (in January it was 182%, for January-November in total - 8.2%).
2. **In 2026 an AI reviewer's review is most often a comment, not a decision.** For Copilot this is the default setting: it can approve only since 01.09.2026 and only if this has been turned on. In other authors' PRs, Copilot review, Codex review, Claude app and Devin gave 371 reviews, of which one approval and not a single change request: the rest have the COMMENTED status. CodeRabbit decides more often: 21% approvals and 28% change requests (85 reviews). The PR's `reviews` counter still goes up, as it does for a review that decides.
3. **Most often there is no trace of a reviewer on GitHub.** From 51% (OpenAI) to 82% (DeepSeek) of PRs with AI code were merged without a single review, neither by a human nor by AI (in the vendor's own Qwen repository - 6%). A review after the merge also counts as a review here. The author merged it themselves in 72-93% of cases. For DeepSeek and Qwen most commits are not linked to a PR at all.
4. **"AI writes - AI checks" pairs already exist in the wild, and of two types.** Same vendor: Codex writes, Codex review checks (61% of PRs of OpenAI code with AI review); the Copilot agent and Copilot review (85%). But before the merge Copilot gave a real review in only 43 of 130 such PRs. Different vendors: Grok code is checked by Codex review, Copilot and Cursor Bugbot; Claude code - by CodeRabbit and Copilot. This is a natural experiment: same vendor vs other vendor.
5. **The reviewer becomes an author.** The most frequent "Gemini co-author" before August is `gemini-code-assist[bot]`: 155 of 169 Google commits for January-July, 185 of 322 for the whole year. These look like accepted suggestions of the AI reviewer. In 62% of such PRs (93 of 149) there was not a single human reviewer; in 38 of these 93 there was another AI reviewer.
6. **Models change every 2-3 months**, and this is visible in commit trailers for Anthropic, DeepSeek, xAI and partly Google. For OpenAI the model version is rarely in the trailer (23 of 321 commits, 15 repositories), so the evolution of GPT cannot be seen from commits.

## 1. Data and how it was collected

Two independent slices for 2026, January - 10 December:

| Slice | What | How sampled | Volume |
| --- | --- | --- | --- |
| A. Agentic PRs | PRs whose author is an agent (Copilot, Claude app, Devin, Cursor, Jules), plus PRs with the Claude Code signature (except Claude app) and with a link to a Codex task | GitHub search, each month 4 windows of 3 hours (the 4th, 11th, 18th, 25th; 02, 08, 14, 20 UTC), up to 15 PRs per source and window | 3,874 PRs, 2,329 repositories |
| B. Model families | Commits with a `Co-authored-by:` trailer for Claude, Codex, Gemini, DeepSeek, Grok, Qwen | Commit search, each month 4 days of 8 commits; for each - the PR through which it got into the branch, and the reviewers of this PR | 1,823 commits, 1,101 distinct PRs |
| C. Population volumes | Number of PRs (A) and commits (B) by month and status | `issueCount` / `total_count` of the search | all of GitHub |

Reviewers: humans - authors of reviews (not the PR author); AI - reviews and comments of known AI bots (Copilot review, CodeRabbit, Gemini Code Assist, Codex review, Claude app, Cursor Bugbot, Greptile, Sourcery, Qodo etc.). Comments of an agent in its own PR do not count as a review.

**What "has AI review" means here.** Any review or comment of an AI reviewer, including after the merge and a message about a limit. In slice B there are no review times, late ones cannot be separated. In slice A, for merged PRs of the Copilot agent, the Copilot message came before the merge in 56 cases of 130 (43%), but in 12 of them it is a refusal (quota, "could not review"), and one PR was deleted. A real review before the merge is in 43 (33%). In two other samples a real review before the merge is in 65% of PRs ([fix-outcomes.md](fix-outcomes.md), section 4a). So the "no reviewer" shares in section 3 are a lower bound. A human who left only a comment without a review does not count as a reviewer: in slice A such humans are in 248 of 2,891 PRs "without a reviewer" (8.6%).

**Funnel of slice B.** 1,823 commits -> 1,697 with the correct trailer (1,101 PRs) -> 1,458 where the co-author is a model, not a reviewer bot (929 PRs). Between the last two steps, 208 commits of reviewer bots and 31 commits of a DeepSeek model in another vendor's harness were removed (section 6.3). With these 31, the share of DeepSeek commits through a PR is 45% (109 of 240) instead of 49% (103 of 209). In the remaining 209, 18 name not a DeepSeek model but the tool `DeepSeek Harness`, in which one can also choose another vendor's model (two commits directly say `glm-5.3`). Without them 47% (89 of 191), 87 PRs, no reviewer 79%. The rule also put 14 commits with the names `Grok Bot` and `Codex Bot` among reviewer bots; if they are counted as authors, the xAI and OpenAI shares change by no more than 1.5 pp. Tables 3.2 and 4 are counted over distinct PRs: if a PR gave several commits, it is counted once.

**Quotas of slice A.** For Claude Code, in each window 12 merged and 3 closed-without-merge PRs were taken. The share of merged PRs in the sample was set by me; it cannot be carried over to GitHub.

**What slice A does not see.** Reviews with the login of the PR author are missed by construction. Such reviews exist in 258 of 699 Devin PRs, 134 of 573 Claude app PRs and 32 of 566 Cursor agent PRs. Mostly these are the agent's replies in threads, but in 9 of the 32 Cursor PRs there is a real Bugbot report among them (`pilot/cursor_self_review.out`). So the Devin, Claude app and Cursor rows in 3.1 and 4 understate AI review and self-review.

## 2. Who writes: population volumes by month (slice C, PRs)

Thousands of PRs created in the month (December - days 1-10):

| Source | Jan | Mar | Jun | Sep | Oct | Nov | Dec | Merged of closed, Jan -> Nov |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Code (signature, without Claude app) | 161 | 591 | 1,674 | 3,916 | 7,024 | 7,558 | 2,601 | 91% -> 96% |
| Copilot agent | 189 | 310 | 66 | 58 | 59 | 18.7 | 0.25 | 81% -> 82% |
| Devin | 5.2 | 11.5 | 32 | 39 | 52 | 54 | 23 | 70% -> 91% |
| Cursor agent | 0.3 | 3.2 | 26 | 31 | 28 | 27 | 11 | 56% -> 68% |
| Claude app | 0.9 | 3.7 | 4.6 | 19 | 12 | 15 | 6.8 | 50% -> 93% |
| Jules (Google), bot account only | 98 | 6.9 | 9.0 | 9.9 | 11 | 3.6 | 0 | 72% -> 69% |
| Codex, `codex/` branches (upper estimate) | 232 | 466 | 492 | 901 | 1,316 | 1,170 | - | - |
| Codex, task link in the description | 0.006 | 0.06 | 0.16 | 0.5 | 1.1 | 0.15 | 0.2 | - |
| **All GitHub PRs** | 8,791 | - | 14,648 | - | - | 37,360 | - | - |

**The "task link" row is unusable for the Codex volume.** It was added first and understates the stream by a factor of thousands. GitHub search almost never finds the link inside the description: in January it returned 6 PRs, while in a sample of 300 January PRs with a `codex/` branch the link is in 99.7%. Moreover, since May Codex almost never adds it (0% in the sample, but a search among `codex/` branches finds 20-232 such PRs per month, and across all of GitHub without the branch filter 119-1,123). The branches were collected on 17.12 (`pilot/ai_year_codex_branch.out`): in a sample of 3,300 PRs, 99.5% were opened by human accounts. **How many of these branches are really from Codex after the spring is unknown.** The word "codex" is in the description in 99.7% of the sample in January, 74% in April, 64% in May, 24% in July and 9.3% in November. Scaled to all branches, this is 231 thousand PRs in January and about 109 thousand in November. Either Codex stopped signing descriptions, or the prefix is taken by humans and other tools; 3.2% of November branches are signed by Claude Code. The authors of [arXiv 2608.21311](https://arxiv.org/abs/2608.21311) do not attribute a PR to an agent by the branch name alone. The 5-fold growth of branches cannot be called growth of Codex.

Agent accounts (Copilot, Claude app, Devin, Cursor, Jules) as a percentage of the number of Claude Code PRs (`data/ai_year_counts.csv`, added 16.12.2026):

| Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec, 1-10 | Jan-Nov |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 182% | 82% | 57% | 37% | 18% | 8.2% | 6.6% | 7.5% | 4.0% | 2.3% | 1.6% | 1.6% | 8.2% |

What is visible:

- In January agent accounts had almost twice as many PRs (182%) as the Claude Code signature, in November - about 1.6% of that stream. What share of all AI code an account-based dataset sees does not follow from this. The bias of such a dataset grows over time.
- The total number of PRs on GitHub grew 4.25-fold over the year, PRs with the Claude Code signature 47-fold, PRs with a `codex/` branch 5-fold. In January and February there were more `codex/` branches than Claude Code signatures, in November 6.5 times fewer.
- The Copilot agent had almost disappeared by December (250 PRs in 10 days), Jules completely (0). This is a change of account, not "the death of the agent": both began opening PRs under a human's name (checked by search on 17.12, round 4). **Jules:** the bot account opened 47,525 PRs on 1-15 January and 2 on 29-31 January, while human PRs with the signature "PR created automatically by Jules" reached 158,464 in February and 1.53 million for January-November (709 thousand merged). In December there are 4 such PRs: Google [announced](https://jules.google/docs/changelog) on 29.10.2026 that after 11.11 Jules works read-only, and on 31.12 it will shut down. **Copilot agent:** for 1-10 December its account has 248 PRs, humans with the `COPILOT CODING AGENT` marker in the description have 6,890 (in November 13,099). So the Jules and Copilot agent rows in account-based tables describe only the remainder of the stream.
- For the Cursor agent, since May 54-82% of PRs stay open: they are created and abandoned.
- The share of accepted PRs for Claude app grew from 50% to 93-95% over the year.

## 3. Who checks: "author x reviewer" groups

### 3.1 Agentic PRs (slice A), share of PRs

| Author | No reviewer | AI only | Human only | AI + human | n |
| --- | --- | --- | --- | --- | --- |
| Claude app | 83% | 5% | 10% | 2% | 573 |
| Claude Code | 78% | 14% | 6% | 2% | 719 |
| Devin | 83% | 6% | 8% | 2% | 699 |
| Jules, bot account only | 75% | 15% | 8% | 2% | 619 |
| Cursor agent | 67% | 27% | 4% | 2% | 566 |
| Copilot agent | 62% | 17% | 13% | 8% | 665 |
| Codex cloud | 48% | 52% | 0% | 0% | 33 |

### 3.2 Code by model family (slice B, only PRs where the model is a co-author, without reviewer suggestions)

| Family | Commits through a PR | No reviewer | AI only | Has a human | Merged by the author | PRs |
| --- | --- | --- | --- | --- | --- | --- |
| Anthropic (Claude) | 83% | 75% | 12% | 12% | 91% | 279 |
| OpenAI (Codex) | 81% | 51% | 37% | 12% | 92% | 257 |
| Google (Gemini) | 69% | 66% | 24% | 9% | 90% | 86 |
| xAI (Grok) | 66% | 70% | 27% | 4% | 79% | 112 |
| DeepSeek | 49% | 82% | 1% | 17% | 72% | 101 |
| Qwen, without the vendor's repository | 23% | 78% | 22% | 0% | 93% | 46 |
| Qwen, repository `QwenLM/qwen-code` | 100% | 6% | 4% | 90% | 85% | 48 |

"Commits through a PR" is the share of commits for which GitHub shows a PR. **"Without a PR" does not mean "direct push".** Many such commits have a title ending in `(#N)`, i.e. there most likely was a PR, but the link is not visible: Anthropic 44 of 57, OpenAI 39 of 61, Google 8 of 42, Qwen 28 of 171, xAI 7 of 62, DeepSeek 0 of 106. If repositories are counted with equal weight, the "no reviewer" share is: Anthropic 78%, DeepSeek 84%, Qwen 78%, xAI 71%, Google 63%, OpenAI 48%. The order is almost the same.

Qwen shows why the vendor must be separated: in Qwen Code's own repository 90% of PRs (43 of 48) are reviewed by humans, and in 32 of 48 the vendor's own AI bot `qwen-code-review-bot` also works. Before round 4 I counted it as a human: the account has the type `User`. And in the 46 PRs outside there was never a human reviewer (one of them is in `QwenLM/qwen-code-docs`, also a vendor repository).

### 3.3 Verdicts of AI reviewers (slice A, other authors' PRs only)

| AI reviewer | Reviews | Approved | Requested changes | Comment only |
| --- | --- | --- | --- | --- |
| Copilot review | 316 | 0 | 0 | 100% |
| CodeRabbit | 85 | 18 (21%) | 24 (28%) | 49% |
| Codex review | 41 | 0 | 0 | 100% |
| Greptile | 38 | 1 | 0 | 97% |
| Sourcery | 31 | 4 | 0 | 87% |
| Cursor Bugbot | 14 | 3 | 0 | 79% |
| Claude app | 8 | 1 | 0 | 88% |
| Devin | 6 | 0 | 0 | 100% |
| For comparison: humans | 721 | 439 (61%) | 48 (7%) | 32% |

One CodeRabbit review and five human reviews were later dismissed (DISMISSED).

Earlier the table also included the agent's reviews in its own PRs: 727 for Devin, 223 for Claude app, 49 for Copilot, 45 for Cursor, 26 for Jules, all with the COMMENTED status. These are mostly replies in discussion threads (inspection of 12 PRs of each: 16 of 38 for Devin and 7 of 41 for Claude app look like a review). An author cannot approve their own PR on GitHub anyway, so they say nothing about reviewer behaviour. They are now excluded.

For Copilot this is not behaviour but a setting: according to the [GitHub documentation](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review) by default it leaves only a comment, approval has to be turned on. Codex, when it has no comments, puts a 👍 reaction, not a review status, so its approvals are not visible in the table. In other authors' PRs of slice A such a reaction is on 54 of 3,841, on 21 before the merge; on 34 of the 54 no other AI reviewer is recorded (`ai_year_reactions.out`, reactions collected for 3,835 of the 3,874 PRs of the slice). There are few reviews by Codex itself (41). Claude app and Devin have almost no other authors' PRs. Only CodeRabbit can be compared with humans: it has enough reviews, and only it requested changes. Sourcery, Bugbot, Greptile and Claude app have from 1 to 4 approvals.

## 4. AI writes, AI checks: same vendor or different

| Author (family) | Slice | PRs with AI review | Reviewer of the same vendor | Of another vendor | Main reviewers |
| --- | --- | --- | --- | --- | --- |
| Copilot agent | A | 168 | 85% | 26% | Copilot review 142, Codex review 18, CodeRabbit 13 |
| Cursor agent | A | 163 | not visible by construction | 100% | CodeRabbit 105, Copilot 23, Sourcery 18 |
| OpenAI (Codex) | B | 106 | 61% | 63% | Codex review 65, CodeRabbit 42, Copilot 14 |
| Anthropic (Claude) | B | 40 | 18% | 83% | CodeRabbit 17, Copilot 10, Claude app 7 |
| xAI (Grok) | B | 31 | 0% | 100% | Codex review 20, Copilot 12, Cursor Bugbot 10 |
| Google (Gemini) | B | 24 | 8% | 96% | Copilot 8, CodeRabbit 6, cubic 4 |
| Qwen, without the vendor's repository | B | 10 | 0% | 100% | Sourcery 6, Copilot 2 |
| DeepSeek | B | 4 | 0% | 100% | CodeRabbit 2 |

"Same vendor" means a reviewer from the same provider as the author (Copilot - GitHub, Codex - OpenAI, Claude - Anthropic, Gemini/Jules - Google). Rows sum to more than 100% when a PR had several AI reviewers.

**Self-review by one vendor is visible in at least three ecosystems**: Copilot (agent + review), OpenAI (Codex + Codex review) and Cursor (agent + Bugbot: a Bugbot report is in 7 of 148 merged PRs of slice A, 4.7%; 17 more have only replies under the same login, [fix-outcomes.md](fix-outcomes.md), section 1). Devin and Claude app also write reviews in their own PRs, but some of them are replies, not reviews. For code by Claude models, Grok, DeepSeek and Qwen in these samples, AI review is mostly from another vendor.

**The link with acceptance is only an association.** Share merged (closed PRs, slice A) "AI review only" vs "human only": Claude app 80% vs 96%, Cursor 59% vs 95%, Jules 43% vs 90%, Devin 82% vs 94%, Copilot 94% vs 93%. AI review is present where it was turned on, and those are different repositories; there is no causality here.

## 5. Model development by month (slice B, model name from the trailer)

| Month | Anthropic | xAI (Grok) | DeepSeek | Google (Gemini) |
| --- | --- | --- | --- | --- |
| January | Opus 4.5 | - | - | almost only reviewer suggestions |
| February | Opus 4.6, Opus 4.5, Sonnet 4.6 | a handful | R1, Chat V3 (8 commits) | almost only reviewer suggestions |
| March | Opus 4.6, Sonnet 4.6 | - | V3.2 (10 commits) | almost only reviewer suggestions |
| April | Opus 4.6, Sonnet 4.6, first Opus 4.7 | a handful | V4 Pro | almost only reviewer suggestions |
| May | Sonnet 4.6, Opus 4.7 | Grok, 4.3 | V4 Pro / Flash | almost only reviewer suggestions |
| June | Opus 4.8, Fable 5 | Grok, 4.3 | V4 Flash, V4 Pro | 3.5 Flash |
| July | Fable 5, Opus 4.8 | 4.5 | V4 Pro / Flash | Gemini |
| August | Fable 5 | 4.5, 4.6 | V4 Pro / Flash | Gemini |
| September | Opus 5, Fable 5.1, Opus 5.5 | 4.6 | V4.1 Flash | Gemini, Gemini CLI |
| October | Opus 5.5, Sonnet 5.5 | 4.7 | V4.1 Flash | Gemini 4 Argon |
| November | Opus 5.5, Sonnet 5.5 | 4.7 | V4.1 Flash | Gemini 4 Hydrogen, 3.8 Flash |
| December | Opus 5.5, Sonnet 5.5 | 4.7 | V4.1 Flash | Gemini 4 Neon, Hydrogen |

Slice A (Claude app PRs, a larger sample) gives the same sequence: Opus 4.6 and Sonnet 4.6 (February-June), Opus 4.7-4.8 (May-July), Fable 5 and Opus 5 (July-October), Opus 5.5 (from September) and Sonnet 5.5 (from October). For OpenAI the trailer is almost always just "Codex", for Qwen - "Qwen-Coder". Versions are rare: GPT is named in 23 of 321 OpenAI commits (from GPT-5 to GPT-6), Qwen 3.6 - in 5 of 269. Earlier I wrote that there were no versions: the trailer parsing threw away the text in brackets. Before May there are only a handful of Grok trailers: 20-41 commits per month across all of GitHub. "Gemini 4 Argon / Hydrogen / Neon" is what the trailers say; what these variants are cannot be established from the data.

## 6. Traps found along the way

1. **Search by text in the description returns almost only open PRs.** The first Claude Code sample was 97% open (from February - 100%), although across all of GitHub 2-3% are open. Explicit filters `is:merged` and `is:closed is:unmerged` and a check against population volumes help.
2. **An "AI co-author" is not always the author.** `Co-authored-by: gemini-code-assist[bot]`, `codex[bot]`, Copilot - these are probably often accepted reviewer suggestions. The method itself (button or by hand) is not visible in the data.
3. **Model and harness are different things.** 31 commits with a DeepSeek trailer have an `anthropic.com` email or a similar one: the DeepSeek model runs in the Claude Code harness. Classification by email or by tool will get the vendor wrong.
4. **Trailer volumes cannot be compared across families.** Claude Code adds the trailer by default, for other tools it depends on the settings. 34.6 million Claude commits vs 58 thousand DeepSeek in November - this is a difference in default settings, not only in use.
5. **One repository can make a trend.** The spike of AI review for the Cursor agent in Q4 (64%) is 76 PRs from one repository. Shares must be counted both by PR and by repository.
6. **GitHub secondary limits.** Commit search gets blocked under frequent requests; retries extend the block. Collection runs with 12-second pauses.

## 7. Limitations

- The samples are not random: GitHub search returns the first results of a window by its own sort order.
- Reviews and comments were taken up to 20 per PR. Review outside GitHub (chat, call, IDE) is not visible.
- Trailers are voluntary and depend on the tool, so AI code without a trailer is not visible.
- Commit search sees only main branches, so "without a PR" is a direct push, a local merge or a PR whose link GitHub does not show (see 3.2).
- The "AI review - acceptance" link is not causal.

## 8. What this gives the research

- **The hidden finding is visible in broad samples too.** In the samples most AI code is merged without a visible reviewer, and Copilot and Codex review in this sample give no formal decisions (Copilot - by setting, Codex puts 👍 instead of an approval). The review coverage metric (`reviews > 0`) counts a review that neither approves nor blocks anything.
- **A natural experiment.** There are same-vendor pairs (Codex and Codex review, Copilot and Copilot review) and different-vendor pairs (Grok and Codex review, Claude and CodeRabbit). Next step: for these pairs find fixes made later in the same lines, and compare the misses of a same-vendor and an other-vendor AI reviewer. This is the question of the reviewer's relation to the author on natural data, without seeding defects.
- **Relation to AIDev (Nakashima et al. 2026).** Nakashima et al. 2026 study rejected PRs from AIDev. AIDev [collects](https://huggingface.co/datasets/hao-li/AIDev) Claude Code by signatures in the description (including the same one as here) and Codex by `codex/` branches, so "AIDev does not see this stream" is wrong. It searches for Jules only by the bot account and writes that the stream did not move anywhere; by my search it moved to humans (section 2). The current version ends on 31.03.2026: 3.84 million Codex PRs and 1.57 million Claude Code PRs. What is new here is only what happened after March: from April to November the Claude Code signature grew from 0.7 to 7.6 million PRs per month.
- **Related work.** Selvanayagam, Ghaleb, "AI-to-AI Code Reviews of GitHub Pull Requests" ([arXiv 2608.21311](https://arxiv.org/abs/2608.21311), ESEM 2026): 248,641 AI PRs with AI review, in 208,145 the reviewer is from the same product, in 45,269 from another. They compare the number and kind of comments. They name the link with later commits and reverts as future work (section 8); this is exactly my question.

## Commit volumes by family (slice C, commits)

Thousands of commits in main branches with a `Co-authored-by:` trailer of the given family, by commit month (`data/ai_family_counts.csv`; December - days 1-10):

| Month | Claude | Codex | Gemini (trailer) | "Gemini CLI" | DeepSeek | Grok | Qwen |
| --- | --- | --- | --- | --- | --- | --- | --- |
| January | 2,707 | 4.0 | 28.2 | 27.4 | 0 | 0 | 6.0 |
| February | 3,242 | 33.3 | 31.6 | 24.0 | 0.1 | 0 | 14.8 |
| March | 4,502 | 58.5 | 22.2 | 43.2 | 0.4 | 0 | 38.2 |
| April | 4,660 | 75.2 | 21.4 | 38.0 | 0.4 | 0 | 31.1 |
| May | 5,628 | 92.7 | 21.8 | 39.7 | 4.9 | 0.3 | 4.1 |
| June | 8,949 | 165.7 | 13.9 | 30.6 | 4.2 | 0.7 | 3.6 |
| July | 7,346 | 104.6 | 9.7 | 14.8 | 3.1 | 4.3 | 4.9 |
| August | 10,283 | 103.5 | 4.4 | 14.2 | 6.2 | 10.2 | 6.6 |
| September | 10,792 | 129.6 | 5.8 | 16.0 | 11.3 | 13.8 | 5.7 |
| October | 19,322 | 265.9 | 10.9 | 25.7 | 36.8 | 20.3 | 5.4 |
| November | 34,597 | 353.1 | 36.3 | 22.6 | 58.1 | 24.7 | 9.7 |
| December, 1-10 | 17,096 | 87.9 | 32.1 | 9.6 | 8.8 | 3.9 | 3.5 |

How to read:

- Growth over the year (January -> November): Claude 13-fold, Codex 88-fold; DeepSeek and Grok - from zero to tens of thousands, with a sharp jump in October-November.
- The Gemini trailer before September is mostly the trailer of the reviewer bot Gemini Code Assist (section 6.2), so the growth in November-December is already Gemini as a code author.
- Qwen has a spike in March-April (38 thousand), then 4-10 thousand.
- These are trailer volumes, not model use (section 6.4). The search `total_count` fluctuates by a few percent on repeat: January for Claude once gave 2.82 million, another time 2.71 million. These are estimates.

## 9. Corrections

**16.12.2026.** (1) The share of agent accounts "less than 2%" is true only for November-December; in January they had 1.8 times more than Claude Code PRs (section 2). (2) Part of the Devin and Claude app "reviews" are the agent's replies in threads of its own PRs.

**17.12.2026.** Found by a check of the document by other models; I confirmed each one against the data (`pilot/ai_year_recheck.out`).

| Was | Now | Why |
| --- | --- | --- |
| all GitHub PRs: January 7.95 million, November 34.7 million; Claude Code share 2.0% -> 21.8% | 8.79 and 37.4 million; 1.8% -> 20.2% | the old totals were for 28 days, while Claude Code was for the full month |
| 1,355 reviews by four bots, one approval | 371 reviews in other authors' PRs, one approval | in its own PR an agent can neither approve nor block |
| CodeRabbit 17% / 22% | 21% / 28% | same: only other authors' PRs in slice A remain |
| families: 280, 260, 95, 123, 103, 50 PRs | 279, 257, 86, 112, 101, 46 | one PR was counted several times |
| Google "no reviewer" 60%, Qwen 72% | 66%, 78% | same |
| self-review "in two ecosystems" | in at least three | reviews with the author's login were missed |
| "without a PR is a direct push" | not necessarily | `(#N)` titles |
| "nobody checked it", "with one click" | withdrawn | in 38 of 93 PRs there was another AI reviewer; the method of acceptance is not visible |

**17.12.2026, second round** (`pilot/round2_firstwave.out`, `pilot/ai_year_codex_branch.out`).

| Was | Now | Why |
| --- | --- | --- |
| Codex: from 6 to 1,123 PRs per month | `codex/` branches: 232 thousand - 1.3 million | search almost never finds the task link, and since May it is rarely added |
| the stream is "invisible to datasets", an addition to AIDev | AIDev searches by the same signature; what is new is the months after March | AIDev queries were read |
| "human accounts" for Claude Code | 712 of 719, the rest are bots | the query does not select humans |
| `(#N)` titles: Google 43 of 80 and others | 8 of 42 and others | they were counted over all 1,823 commits, not over the table rows |
| Cursor + Bugbot 18.6% | 4.7% in slice A | the agent itself also writes under the `cursor` login |
| Copilot "does not decide" as behaviour | default setting | GitHub documentation |
| "before August 185 of 322", "31 million", "Grok only from May" | 155 of 169, 34.6 million, a handful before May | typos |

**17.12.2026, third round** (`pilot/round3_firstwave.out`).

| Was | Now | Why |
| --- | --- | --- |
| `codex/` branches grew 5-fold | upper estimate; with the word "codex" in the description 231 thousand -> about 109 thousand | after April there is nothing to confirm that they belong to Codex |
| "since May there is no task link" | almost none: 20-232 PRs per month | contradicted my own count |
| "has AI review" without timing | including after the merge; for the Copilot agent, before the merge in 56 of 130 | timing checked |
| DeepSeek 82% without a reviewer | 82%, without records of one tool 79% | 18 commits name `DeepSeek Harness`, not the model |
| OpenAI and Qwen have no versions | they are rare: 23 of 321 and 5 of 269 | the parsing threw away text in brackets |

**17.12.2026, fourth round** (`pilot/ai_year_reactions.out`).

| Was | Now | Why |
| --- | --- | --- |
| Codex 👍 on 23 other authors' PRs, on 14 before the merge (main report) | on 54 and 21 | reactions had been collected only for the 863 PRs that were also in other samples; I collected them across the whole slice |
| Copilot before the merge: 56 of 130 | a message in 56, a real review in 43 | 12 refusal messages were counted as reviews (`pilot/round4_firstwave.out`; 5 missing texts were read on GitHub, one PR was deleted) |
| the reason for the drop of Jules and the Copilot agent is unknown | PRs are opened under a human's name; Jules is being shut down | checked by search and from announcements |
| `QwenLM/qwen-code`: 94% with a human, 0% AI only | 90% and 4%, the vendor's own AI bot in 32 of 48 | a bot with type `User` was counted as a human |
| Codex link: 20-232 PRs per month across all of GitHub | that is among `codex/` branches; across all of GitHub 119-1,123 | wrong label for the number |
