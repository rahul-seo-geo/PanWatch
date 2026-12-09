# Upgrade plan: 0.18.1+22 → upstream 0.24.4

Status: MERGED 2026-12-10 on `merge/upstream-0.24.4` @ 87882cc (local; push blocked
on rahul-seo-geo `workflow` OAuth scope — run
`gh auth refresh -h github.com -s workflow -u rahul-seo-geo` then
`git push origin merge/upstream-0.24.4`). Suite: 1543 passed; only failures are 8
pre-existing Windows-encoding tests in test_makefile_windows.py (empty merge diff
on those files — not regressions). All 21 commits accounted for: English-prompt
patch dropped (native `report_language` — set `en-US` in agent configs at deploy);
AU gating/valuation/Yahoo-v8/Discord fixes ported; 1 real merge regression found
and fixed (notify_error leaking into batch run records). Remaining: deploy per
procedure below.

## Where we stand

- Ours: `feat/au-market-optin` @ `529926b`, based on upstream `0.18.1` + 22 commits.
- Upstream: `TNT-Likely/PanWatch` @ `0.24.4` — we are **76 behind / 21 ahead** (15 release tags).
- `git cherry` confirms **all 21 of our commits are unique** — none were upstreamed.

## What upstream added (the gap)

- **Mobile platform** (~40 commits): device pairing, scoped device sessions, mobile
  workbench (portfolio metrics, watchlist, quotes/charts, disclosures, fact tasks),
  push notifications, Android closed testing.
- **TradingAgents** upgraded twice (Oct 24 + v0.7.1 Nov 26) — our `tradingagents`
  agent is enabled, so this matters.
- **Research hardening**: bounded graph research, JSON-mode enforcement, token-budget
  defaults, truncation/context recovery, session evidence preservation.
- Portfolio fractional holdings (8dp), paper-trading qty/sellable columns, Telegram
  supergroup recovery, readable API validation errors, frontend perf (bounded
  requests, on-demand i18n loading), backtest accounting fix.

## KEY FINDING — our English-prompt hack is obsolete upstream

Upstream `src/modules/automation/base.py` now has native report-language support:

- `report_language` param validated to `{zh-CN, en-US}` (default zh-CN)
- `apply_report_language()` appends "Output language: English. Write all user-facing
  analysis and notification prose in English..." to the system prompt when en-US
- `api/templates.py` carries an `output_language` field on agent templates
- The `prompts/*.txt` files our `dee65e6` patched were **deleted upstream** (prompts
  now live in code, language-aware)

Port consequence: **drop our prompt-file patch entirely**; post-upgrade set
`report_language`/`output_language = en-US` in the agent configs (DB `agent_configs`
/ template settings). Our English behavior then rides upstream's supported path.

## Our fixes — port inventory

Must survive (re-apply or verify in new structure):

| Commit | What | Port notes |
|---|---|---|
| `dee65e6` | English output, **AU benchmark indices**, **alert-scan session fix** | Prompt part: DROP (native upstream). AU indices + session fix: RE-APPLY into upstream's daily_report/premarket_outlook/intraday_monitor modules. |
| `b0215b0` + `139935a` + `3f29711` + `e78c026` + `4e15c21` | AU market opt-in, server-side gating, effective-markets endpoint, AU capabilities | Re-apply into upstream `agent_scheduler.py` (exists), `scheduling_policy.py` (exists), market API. |
| `5ed886d` | Yahoo v8 fallback for AU quotes | **Conflict hotspot** — upstream #256 (`ebc62fa`) reworked the same marketdata client. Merge by hand, keep both behaviors. |
| `b39f22f` + `529926b` | Discord long-body chunking + compact report titles | `notifier.py` auto-merged cleanly in the trial; titles need re-applying to upstream's report builders. |
| `9ffb4dc` | Currency-keyed CNY valuation + dated AUD/CNY | Conflicts in `portfolio/api/accounts.py` (5 hunks) — upstream added fractional holdings there. |
| rest | AU docs, frontend AU bits, tests | Follow the code ports above. |

## Trial-merge conflict map (18 files)

- **modify/delete (take upstream deletion)**: `prompts/*.txt` ×3,
  `tests/test_intraday_monitor_json_format.py`
- **content — port carefully**: `market/api/stocks.py` (1 hunk),
  `portfolio/api/accounts.py` (5 hunks), automation modules ×5, frontend i18n ×2,
  `Stocks.tsx`, tests ×4
- **auto-merged but VERIFY semantically**: `marketdata_client.py` (Yahoo v8),
  `notifier.py` (chunking)

## Port procedure (next session, plan-tier task)

1. `git checkout -b merge/upstream-0.24.4 feat/au-market-optin && git merge upstream/main`
2. Resolve per the map above (upstream structure wins; re-apply AU/Discord/Yahoo bits).
3. `python -m compileall src` + run `tests/` (venv with project deps).
4. Regression checklist (each must pass before deploy):
   - [ ] AU quotes return via Yahoo v8 fallback (kill primary source in test)
   - [ ] Market gating: disabled-market entry points rejected server-side
   - [ ] `report_language=en-US` set on all agents; report prose comes out English
   - [ ] Discord long report chunks into multiple messages, compact titles
   - [ ] AUD/CNY dated valuation renders in portfolio
5. Deploy (NAS, calm window): backup `panwatch.db` (183 MB, migrations WILL run),
   rebuild `panwatch:au-auquote`, recreate container, watch first scheduled
   premarket run (`0 9 * * 1-5`).
6. Rollback: previous image tag + DB backup restore.

## Ops notes

- `panwatch.db` lives in docker volume `panwatch_panwatch-data`.
- PanWatch AI default model was switched 2026-12-09 to `auto/best-reasoning`
  (OmniRoute glm-pro / GLM 5.4) because `auto/best-chat` drifted Chinese on
  Chinese input data — with upstream `report_language` this becomes belt+braces.
