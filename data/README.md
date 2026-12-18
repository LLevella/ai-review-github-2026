# Data

The tables on which the report and the appendices are built. One row is usually one public GitHub PR (column `url`) or one label (columns `id` and `label`/`cls`). The data was collected 11-17.12.2026 through the GitHub API; PR states are as of 12.12.2026, the PR snapshot is from 16.12.2026.

## What was removed before publication

- **Texts.** Commit headlines (`headline`), first lines of comments (`first_text`, `text`), headlines inside `hit_fixes`. PR URLs and commit hashes remain: the texts themselves can be opened on GitHub.
- **Human logins.** Tables where a PR has its author or the person who merged it listed are not published. In the remaining tables, people are replaced by groups (`claude-code`, `codex`, `copilot-agent`, `human`) and numbers (`human_reviewers`). Bot accounts (`coderabbitai[bot]` etc.) are kept: these are product names.
- **Email domains** of commit authors (`email_domain`).
- The tables `grid_blind.csv`, `grid_control_blind.csv`, `reviewer_exit_blind.csv` consisted only of the number and headlines; they are not published.
- Raw API responses (`pilot/raw/`), program outputs (`*.out`) and scripts are not published. Mentions of `pilot/*.py` and `*.out` in the documents refer to the working folder.
- Tables with human logins are not published: `team_prs.csv`, `team_recheck.csv`, `team_prs_recheck.csv`, `team_requesters.csv`, `solo_control.csv`, `black_merge_gap.csv`, `black_main_own_runs.csv`, `noticed_nocomment.csv`, `reviewer_exit_prs_all.csv`, `reviewer_exit_prs_control.csv`; the orchestrator run tables.

## Labels

The "defect" labels were set by models: two Claude raters (`grid_labels.csv` - first rater, `*_rater2.csv` - second), GPT (`ext_*_gpt.csv`) and Gemini (`ext_*_gemini.csv`). The rules are in the appendix [labelling-rules.md](../en/appendices/labelling-rules.md). The "defect" labels are preliminary: agreement with a human on 50 PRs - 66%, kappa 0.35. Checking continues. The human's answers - `human_check_labels.csv` (row number, grid `id`, answer by title and by code).

## Tables by study

| Study | Tables |
| --- | --- |
| Hidden layers, psf/black, independent check (parts 3-4) | `agent_prs.csv` (agent PRs: who approved, how many humans), `code_signals.csv` (code features in PRs), `black_first_attempts.csv`, `black_moved_base_recheck.csv`, `moved_base_check.csv`, `main_push_failures.csv`, `test_jobs.csv`, `test_jobs_sep_oct.csv` (psf/black CI) |
| Authors and reviewers 2026 (part 5) | `ai_year_counts.csv`, `ai_year_total_counts.csv` (search counters by month), `ai_year_prs.csv`, `ai_year_reviews.csv` (PR sample), `ai_year_codex_branch*.csv`, `ai_family_commits.csv`, `ai_family_counts.csv` (GPT, Gemini, DeepSeek, Grok commits), `cursor_self_review.csv`, `ai_year_reactions.csv` |
| Fixes after the merge, first wave (part 6.1) | `pairing_matrix.csv`, `fix_candidates.csv`, `fix_natural_sample.csv`, `fix_natural_joined.csv`, `targeted_sample.csv`, `targeted_joined.csv`, `review_timing.csv` |
| Noticed or not (part 6.2) | `noticed_input.csv`, `noticed_levels.csv`, `noticed_partial.csv`, `noticed_labels.csv`, `noticed_window.csv` |
| The exit of Gemini Code Assist (part 7) | `gemini_exit_daily.csv`, `gemini_exit_volume.csv`, `reviewer_exit_repos.csv`, `reviewer_exit_repos_control.csv`, `reviewer_exit_ai.csv` (AI reviews by PR), `reviewer_exit_key.csv`, `reviewer_exit_labels.csv`, `ext_exit_*.csv` |
| The "author x reviewer" grid (part 8) | `grid_sample.csv`, `grid_excluded.csv`, `grid_key.csv`, `grid_labels*.csv`, `ext_grid_*.csv`, `grid_flagged.csv`, `grid_competitors.csv`, `grid_seen*.csv`; control - `grid_control*.csv`, `ext_control_*.csv`; "did the reviewer name it" - `grid_named*.csv`, `ext_named*.csv`; three blind reviewers on 200 cases - `reviewer_labels/`; human check - `human_check_ids.csv`, `human_check_labels.csv` |
| Bot reactions on PRs of all samples | `reactions.csv` |

Keys: `*_key.csv` link the `id` number in the labels to the PR URL.

## Limitations

- GitHub search counters (`issueCount`) change over time; they cannot be repeated exactly.
- GitHub no longer returns 11 PRs, and 83 PRs have their target branch deleted; see the appendices.
- More on what is hidden or incomplete in the data - in the report, part 11 "Traps".
