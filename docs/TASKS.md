# Tasks

This file is the prioritized build backlog.

## Milestone 0 — documentation scaffold
- [x] Create base repo documentation
- [x] Define MVP scope
- [x] Define architecture direction
- [x] Define manual-step escalation protocol

## Milestone 1 — project scaffold
- [x] Create Python project scaffold
- [x] Add `pyproject.toml`
- [x] Add initial package structure under `src/`
- [x] Add testing scaffold
- [x] Add basic CLI entrypoint
- [x] Add config loading from YAML and env vars
- [x] Add README quickstart for local runs

## Milestone 2 — ingest and persistence
- [x] Implement arXiv fetcher
- [x] Normalize paper metadata
- [x] Add local SQLite persistence
- [x] Add deduplication logic
- [x] Add basic logging and error handling
- [x] Add tests for config and fetch normalization

## Milestone 3 — ranking and digest generation
- [x] Implement filtering rules
- [x] Implement deterministic ranking
- [x] Generate Markdown digest
- [x] Write output to dated local folder
- [x] Add tests for ranking and rendering
- [x] Add one-command local run path

## Milestone 4 — usability hardening
- [x] Improve CLI ergonomics
- [x] Improve failure messages
- [x] Add fixture-based tests
- [x] Add sample local workflow docs (covered by README quickstart)

## Milestone 5 — optional enhancements
- [x] Add optional LLM summarization abstraction
- [x] Add provider-backed summarization implementation (Gemini Flash)
- [x] Add multi-model fallback chain for summarization reliability (5 GA models as of D-035)
- [x] Add summary attribution (model name per digest entry)
- [x] Add thinking model support (Gemini 3, Gemma 4)
- [x] Add optional email delivery (Gmail SMTP)
- [x] Add optional scheduling (externally dispatched weekdays, 12:00 UTC; GitHub cron removed in D-034)
- [x] Add optional deployment path (GitHub Actions workflow)
- [x] Add LaTeX-to-Unicode conversion for email digest rendering
- [x] Add `gemini-3.5-flash` to fallback chain (D-029)
- [x] Refresh fallback chain Flash pair to `gemini-3.8-flash` / `gemini-3.7-flash` (D-035, 2026-09-03)
- [x] Swap deprecated `gemini-3.7-flash` for `gemini-3.6-flash` at chain position 2 (D-035, 2026-10-12)
- [x] Put `gemini-4-hydrogen` at chain position 1 and drop `gemini-3.6-flash` (D-035, 2026-11-23)
- [x] Put `gemini-helium` at chain position 1 and drop `gemini-3.8-flash` (D-035, 2026-12-21)
- [x] Add model-drift checker CLI + weekly run (D-030; cron replaced by digest dispatch in D-036)
- [x] Fail faster on a persistent arXiv 406 so a blocked runner fails loudly instead of timing out (D-037)
- [x] Diagnose the Mac Mini's arXiv 406 block (MS-007: penalty expired on its own 2026-09-24)
- [x] Cut in-process 429 retry volume to reduce the risk of escalating arXiv penalties (D-038)
- [x] Decide where scheduled automation runs after the 2026-09-25 run: stay on GitHub-hosted (D-039)
- [ ] Design source adapters for future music/audio venues (ISMIR, TISMIR, DCASE, MIREX, ICASSP, TASLP)

## Prioritization rule

Claude should always choose the highest-priority unblocked task unless `docs/STATE.md` gives a more specific immediate plan.