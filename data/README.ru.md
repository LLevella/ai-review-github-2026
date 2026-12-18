# Данные

Таблицы, на которых построены отчет и приложения. Одна строка - обычно один публичный PR на GitHub (столбец `url`) или одна метка (столбцы `id` и `label`/`cls`). Данные собраны 11-17.12.2026 через API GitHub; состояния PR - на 12.12.2026, снимок PR - 16.12.2026.

## Что убрано перед публикацией

- **Тексты.** Заголовки коммитов (`headline`), первые строки замечаний (`first_text`, `text`), заголовки внутри `hit_fixes`. Остались адреса PR и хэши коммитов: сами тексты можно открыть на GitHub.
- **Логины людей.** Таблицы, где у PR указан автор или тот, кто слил PR, не публикуются. В оставшихся таблицах вместо людей стоят группы (`claude-code`, `codex`, `copilot-agent`, `human`) и числа (`human_reviewers`). Аккаунты ботов (`coderabbitai[bot]` и т. п.) оставлены: это названия продуктов.
- **Почтовые домены** авторов коммитов (`email_domain`).
- Таблицы `grid_blind.csv`, `grid_control_blind.csv`, `reviewer_exit_blind.csv` состояли только из номера и заголовков, они не публикуются.
- Сырые ответы API (`pilot/raw/`), выводы программ (`*.out`) и скрипты не публикуются. Упоминания `pilot/*.py` и `*.out` в документах относятся к рабочей папке.
- Не публикуются таблицы с логинами людей: `team_prs.csv`, `team_recheck.csv`, `team_prs_recheck.csv`, `team_requesters.csv`, `solo_control.csv`, `black_merge_gap.csv`, `black_main_own_runs.csv`, `noticed_nocomment.csv`, `reviewer_exit_prs_all.csv`, `reviewer_exit_prs_control.csv`; таблицы прогонов оркестратора.

## Метки

Метки "дефект" поставили модели: два Claude (`grid_labels.csv` - первый разметчик, `*_rater2.csv` - второй), GPT (`ext_*_gpt.csv`) и Gemini (`ext_*_gemini.csv`). Правила - в приложении [labelling-rules.md](../ru/appendices/labelling-rules.md). Метки "дефект" предварительные: согласие с человеком на 50 PR - 66%, каппа 0,35. Проверка продолжается. Ответы человека - `human_check_labels.csv` (номер строки, `id` решетки, ответ по заголовку и по коду).

## Таблицы по исследованиям

| Исследование | Таблицы |
| --- | --- |
| Скрытые слои, psf/black, независимая проверка (части 3-4) | `agent_prs.csv` (PR агентов: кто одобрил, сколько людей), `code_signals.csv` (признаки кода в PR), `black_first_attempts.csv`, `black_moved_base_recheck.csv`, `moved_base_check.csv`, `main_push_failures.csv`, `test_jobs.csv`, `test_jobs_sep_oct.csv` (CI psf/black) |
| Авторы и ревьюеры 2026 (часть 5) | `ai_year_counts.csv`, `ai_year_total_counts.csv` (счетчики поиска по месяцам), `ai_year_prs.csv`, `ai_year_reviews.csv` (выборка PR), `ai_year_codex_branch*.csv`, `ai_family_commits.csv`, `ai_family_counts.csv` (коммиты GPT, Gemini, DeepSeek, Grok), `cursor_self_review.csv`, `ai_year_reactions.csv` |
| Исправления после слияния, первая волна (часть 6.1) | `pairing_matrix.csv`, `fix_candidates.csv`, `fix_natural_sample.csv`, `fix_natural_joined.csv`, `targeted_sample.csv`, `targeted_joined.csv`, `review_timing.csv` |
| Заметил или нет (часть 6.2) | `noticed_input.csv`, `noticed_levels.csv`, `noticed_partial.csv`, `noticed_labels.csv`, `noticed_window.csv` |
| Уход Gemini Code Assist (часть 7) | `gemini_exit_daily.csv`, `gemini_exit_volume.csv`, `reviewer_exit_repos.csv`, `reviewer_exit_repos_control.csv`, `reviewer_exit_ai.csv` (ИИ-отзывы по PR), `reviewer_exit_key.csv`, `reviewer_exit_labels.csv`, `ext_exit_*.csv` |
| Решетка "автор x ревьюер" (часть 8) | `grid_sample.csv`, `grid_excluded.csv`, `grid_key.csv`, `grid_labels*.csv`, `ext_grid_*.csv`, `grid_flagged.csv`, `grid_competitors.csv`, `grid_seen*.csv`; контроль - `grid_control*.csv`, `ext_control_*.csv`; "назвал ли ревьюер" - `grid_named*.csv`, `ext_named*.csv`; три слепых ревьюера на 200 случаях - `reviewer_labels/`; проверка человеком - `human_check_ids.csv`, `human_check_labels.csv` |
| Реакции ботов на PR всех выборок | `reactions.csv` |

Ключи: `*_key.csv` связывают номер `id` в метках с адресом PR.

## Ограничения

- Счетчики поиска GitHub (`issueCount`) со временем меняются; точно повторить их нельзя.
- 11 PR GitHub больше не отдает, у 83 PR целевая ветка удалена; см. приложения.
- Подробнее о том, что в данных скрыто или неполно, - в отчете, часть 11 "Ловушки".
