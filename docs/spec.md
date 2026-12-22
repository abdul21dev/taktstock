# Taktstock spec v0.1

## 1. Purpose

A local, single-user app to plan and track my work across tracks (Scout, AWS, German, Career, Fun) with:

- a backlog and a weekly cycle
- milestone forecasts based on my real pace
- an assistant that proposes backlog changes from a prompt, which I approve before anything changes

It's also my first fully agentic project: I write the specs, tests and reviews, and Claude Code writes most of the code.

## 2. Scope

### v0.1

- Tracks, stories, milestones, weekly plan
- Tick off stories, log hours with an incremental start and stop button
  - Each start/stop adds a new log, and a story's hours are the sum of its logs.
  - A session crossing midnight counts towards its start date.
  - Keep manual entry for corrections and forgotten timers.
  - Forecast milestone dates from my actual pace.
- Assistant: prompt → proposal → diff → approve → applied
- Undo button (backups allow manual restore before last prompted updates)
  - Undo covers only the last approved assistant change.
  - On apply, store the previous versions of the affected stories in the change_log entry.
  POST /assistant/undo restores only those stories
    and logs the undo and the undo button becomes inactive until new changes has been made.
  If an affected story has changed or gained time logs since, return 409 and change nothing.
  Keep file backups for manual disaster recovery.
- Connect to an LLM provider: Claude (API)
- Spending and safety guards for LLM calls
- Import a seed backlog (JSON)

### v0.2

- Mini eval comparing providers
- Suggest daily hours per track to meet each milestone's `target_date`
- Weekly review screen
- Choose a local model (Ollama) if one is installed

### Out of scope

- Login, multiple users, hosting online, mobile app
- Sync with GitHub Issues (a story can store an issue link)
- Web browsing or tools for the assistant

## 3. Concepts

- **Track:** a stream of work with a weekly hour budget.
- **Story:** one task that fits a 2–4 hour session, with a clear "done when".
- **Milestone:** a goal made of stories, possibly across tracks, with a forecast date.
- **Week:** Saturday to Friday, ending with the Friday review.
- **Days off:** dates with no work.

### Starting values

- Start date: 2026-12-26
- Days off: 2026-12-31, 2027-01-06
- Weekly budgets: Scout 16 h, AWS 5.5 h, German 4.5 h, Career 0 h (optional, extra), Fun 2.5 h
- Milestones: "GitHub link presentable", "Scout v1 deployed", "AWS exam passed"

## 4. Data model

One JSON file, validated with Pydantic on every load and save.

- `settings`: start_date, days_off[], week_start_day, llm settings (section 7)
- `tracks[]`: id, name, weekly_budget_hours, color
- `stories[]`: id, track_id, title, done_when, estimate_hours, status (backlog / planned_week / in_progress / done), order, milestone_id?, issue_url?, created_at, started_at?, done_at?
- `time_logs[]`: id, story_id, date, note?
- `milestones[]`: id, name, description, target_date?
- `llm_calls[]`: id, timestamp, provider, model, input_tokens, output_tokens, latency_ms, cost_estimate_usd, status (ok / invalid_output / refused_budget / timeout / error)
- `change_log[]`: id, timestamp, source (manual / assistant / import), summary, prompt?
- `active_timer`: story_id, started_at | null

## 5. Storage

- All file access goes through one **repository interface** (load, save, plus methods for each entity). Nothing else touches the file, so it can later be swapped for SQLite or Postgres.
- **Atomic writes:** write to a temp file, then rename.
- Keep the **last 10 backups** before each save.
- An invalid or corrupt file is never overwritten. The app shows an error and points to the latest backup.

## 6. Screens

### Full screens

1. **This week:** stories planned per track, hours logged vs budget, at most one "in progress" per track.
2. **Backlog:** per track. Drag to reorder, add / edit / delete, move into this week.
3. **Assistant:** pick a track and a model (from v0.2 also a provider), type a request, see the proposed diff (added / changed / removed), approve or reject. Undo the last approved change.
4. **Weekly review (v0.2):** last week's done stories and hours, pace per track, unfinished stories to carry over.
5. **Settings:** budgets, days off, LLM provider and models, spending limits, LLM usage summary.

### Expandable items

1. **Story** (opens from This week and Backlog): details, start / stop timer, log hours manually, mark done.
2. **Milestones** (opens from This week): progress and target date. From v0.2 also forecast date and "on track / at risk".

## 7. Assistant and LLM providers

**Provider interface:** one function, roughly `propose_changes(request, track, stories) → Proposal`, with one adapter per provider.

- **Anthropic adapter:** Haiku 5.5 by default, Sonnet 5.5 selectable. Model IDs live in settings (taken from the Claude docs), not in code.
- **Ollama adapter:** a recent 7–8B instruct model from the official Ollama library, running on `localhost`.
- Use structured output (JSON schema) wherever the provider supports it.
- **The default provider is decided by the mini eval** (section 11), not by assumption. A one-click "ask Claude instead" button is always available.
- Until the mini eval has run, the default is Claude Haiku 5.5. From v0.2, the eval decides

### Flow

1. The backend sends: rules, the exact output format, the chosen track's stories, and my request.
2. The model returns **only a proposal**: stories to add / update / remove.
3. The proposal is validated with Pydantic. If it's invalid, nothing is saved, the call is logged as `invalid_output`, and I see the error.
4. I see the diff and approve or reject it. Approved changes are saved and written to `change_log`.

### Rules the proposal must follow (enforced in code, not just in the prompt)

- Only touches the chosen track.
- Never changes or deletes done stories.
- Every added or updated story has a title, a "done when" and an estimate between 0.5 and 6 hours. Otherwise the proposal is rejected as `invalid_output`.
- The prompt tells the model to split work over 6 hours into two or more stories, each within the limit.

### Guards

- Monthly spending limit set in the Claude Console (account level).
- App budgets in settings: daily and monthly USD limits. Before each Claude call, the app adds up `llm_calls` costs and refuses if a limit would be exceeded.
- Cost is calculated from token counts and a price table in settings (editable when prices change).
- `max_tokens` on every call. Timeout for local calls (default 10 minutes).
- Optional limit on calls per day.

## 8. Forecast logic

- **Pace factor per track** = actual hours ÷ estimated hours over done stories. Use 1.0 until the track has 3 done stories, then use its last 10.
- **Weekly capacity per track** = average actual hours over the last 3 full weeks. Until 3 weeks of data exist, use the budget.
- **Daily capacity** = weekly capacity ÷ 7. Days off count as zero.
- **Milestone forecast:** for each track with stories in the milestone, remaining estimate × pace factor ÷ daily capacity = working days needed, counted forward from today, skipping days off. The milestone date is the latest of these.
- Calculated on request, never stored.
- if capacity is 0 and work remains, return no date and show "no forecast: no capacity". Leave done stories without logged hours out of the pace factor. Add both to the forecast test cases.

## 9. API (backend)

- `GET /state`: everything the frontend needs
- `POST /stories`, `PATCH /stories/{id}`, `DELETE /stories/{id}`
- `POST /stories/{id}/time-logs`
- `POST /stories/{id}/timer/start`
- `POST /timer/stop`
- `GET /forecast`
- `POST /assistant/propose`, `POST /assistant/apply`,`POST /assistant/undo`
- `POST /import`: seed backlog
- `GET /llm-usage`: totals per day and month
- `PATCH /settings`

## 10. Security

- The backend listens on `127.0.0.1` only. CORS allows only the local frontend.
- The API key lives in `.env` on the backend, never in the browser, never in git.
- All input is validated. Model output is treated as data, never executed and never rendered as HTML.
- Text I paste into the assistant (for example a description of a resource) is sent as data, inside clear delimiters, never as instructions.
- **CI:** ruff (including security rules), mypy, ESLint, tests, `pip-audit`, `npm audit`, **gitleaks**. **Dependabot** is turned on.
- **Claude Code permission rules:** deny reading `.env`, force push, and deleting the `data/` folder.
- **Reviewer subagent:** read-only. Reviews each change for bugs, security, test quality and changes outside the task.
- Ollama models are pulled only from the official library.

## 11. Tests and eval

### Tests

- **Forecast:** fixed inputs → expected dates, including days off and pace factors. *I write these test cases myself.*
- **Storage:** load, save, atomic write, backup rotation, corrupt file rejected. *I write these test cases myself.*
- **Proposals:** a valid one applies correctly, an invalid one is rejected, done stories are protected, other tracks are untouched.
- **Guards:** budget refusal, timeout handling.
- **API:** main endpoints.

### Mini eval

- 10 typical requests (for example "restructure German around 21 model exams").
- Run on Haiku 5.5, Sonnet 5.5 and the local model.
- Scored on: valid JSON, rules followed, sensible stories, sensible estimates, latency and cost.
- Results go in `docs/eval-results.md` and decide the default provider.

## 12. Stack and repo

- **Backend:** Python, FastAPI, Pydantic, Anthropic SDK, Ollama client, pytest. Tooling: uv, ruff, mypy.
- **Frontend:** React + TypeScript with Vite, ESLint.
- **Repo:**
  - `backend/` (app, providers, repository, forecast, tests)
  - `frontend/`
  - `data/` (git-ignored, holds the JSON file and backups)
  - `seed/` (starter backlog)
  - `docs/` (spec, decisions, eval results, review checklist)
  - `.claude/` (settings with permission rules, reviewer subagent)
  - `CLAUDE.md`, `.github/workflows/`

## 13. Build order (one issue = one branch = one PR)

1. Scaffold + CI (lint, types, tests, audits, gitleaks, Dependabot)
2. Data models + JSON repository (my storage tests first)
3. Forecast logic (my test cases first)
4. API endpoints
5. Frontend: This week + Story
6. Frontend: Backlog + seed import
7. Frontend: Milestones + Settings
8. Provider interface + Anthropic adapter + Ollama adapter + guards
9. Assistant flow (propose → diff → approve) + logging
10. Mini eval + README + security review → tag v0.1
11. (If time allows) Weekly review screen

## 14. v0.1 is done when

- I can import the seed backlog, plan a week, log hours and tick off stories.
- Milestone dates change when I log real hours.
- I can ask the assistant (local or Claude) to restructure a track, see the diff and approve it.
- Budget guards stop calls when the limit is reached.
- CI is green and the README explains setup in under 5 minutes.
