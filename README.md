# Who really checks the code that AI writes

[Русский](README.ru.md)

A study of public GitHub PRs in 2026: who writes code (humans or AI agents), who checks it (humans, AI reviewers or nobody) and what the AI reviewer misses. The work was done 11-17.12.2026. The author of the study is [Llevella](https://www.linkedin.com/in/irina-karaatay-709099167/); the calculations, labelling and text were done together with Claude, and checking by other models (GPT, DeepSeek, Gemini).

## Main findings

- PRs signed by Claude Code: 1.8% of all PRs in January 2026, 20.2% in November. Most of the AI code in the samples is merged without a visible reviewer.
- Agent PRs are less often approved by a human who did not take part in them: 19% vs 43% for human PRs.
- When a defect passed through AI review, in 31% of cases there was in fact no AI check before the merge.
- The exit of Gemini Code Assist (July 2026) did not produce a proven rise in fixes: OR 1.41 (0.85-2.34).
- People did not take over the review the AI had done. In 88 of 180 repositories most PRs were left without an AI review, PRs with no reviewer at all rose from 9% to 71%, and the share of PRs a person reviewed changed by +0.6 pp (95% interval -2.2...+3.8; computed after the analysis).
- A reviewer from the same vendor as the author does no noticeable harm: OR 1.14 (0.92-1.41). One pair stands out, Codex checking Codex; this is a hypothesis found post hoc.

The "defect" labels are preliminary: agreement with a human on 50 PRs - 66%, kappa 0.35. Checking continues.

## What is here

| Folder | Contents |
| --- | --- |
| [en/report.md](en/report.md) | Main report |
| [en/appendices/](en/appendices/) | Appendices: the source documents of each study, with plans, deviations and errors |
| [figures/](figures/) | Report figures, Russian and English captions |
| [data/](data/) | Tables by PR without texts and without human logins, [description](data/README.md) |
| [ru/](ru/) | The same in Russian |

Appendices:

| | File | About |
| --- | --- | --- |
| C | [verification.md](en/appendices/verification.md) | Checking the conclusions: evidence and refutations |
| D | [ai-authors-reviewers-2026.md](en/appendices/ai-authors-reviewers-2026.md) | AI authors and AI reviewers in 2026 by month |
| E | [fix-outcomes.md](en/appendices/fix-outcomes.md) | Later fixes of code by AI authors |
| F | [noticed-or-missed.md](en/appendices/noticed-or-missed.md) | Noticed, missed or too late |
| G | [reviewer-exit.md](en/appendices/reviewer-exit.md) | Natural experiment: the exit of Gemini Code Assist |
| H | [vendor-grid.md](en/appendices/vendor-grid.md) | The "author x reviewer" grid |
| I | [orchestrator-analogues.md](en/appendices/orchestrator-analogues.md) | Does anyone have a process like the author's orchestrator |
| J | [runs-vs-github.md](en/appendices/runs-vs-github.md) | Orchestrator runs vs GitHub (aggregates only) |
| K | [research-log.md](en/appendices/research-log.md) | Research log, including negative and refuted results |
| L | [labelling-rules.md](en/appendices/labelling-rules.md) | Labelling rules and the human check |

## What is not here

Two early working documents (the plan and the first pilots, appendices A and B of the full report): their findings were checked and are restated in appendix C. Scripts, raw API responses, texts of PRs and comments, human logins, and orchestrator run materials other than aggregates. Mentions of `pilot/*.py`, `*.out` and `pilot/raw/` in the documents refer to the working folder of the study.

## How to cite

The documents and data are distributed under the [CC BY 4.0](LICENSE) licence. The GitHub data was obtained through the public API. GitHub content itself (code, texts of PRs and comments) is not included and remains under the terms chosen by its authors.
