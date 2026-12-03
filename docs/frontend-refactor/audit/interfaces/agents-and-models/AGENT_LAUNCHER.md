# Agent launcher

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: index.html (launchPop); js/agents.js:193–590.

## Popover and task selection

Start agents / Add agents in project header opens launchPop and focuses first control; outside click, Escape and navigation close it, Escape restores trigger focus. Agent type tiles are backend-driven, recommended first, with version/vendor or not installed status. Uninstalled variant has prerequisites, copyable installation command, Install it for me (disabled when dependency missing), Installed it already? Look again, documentation link, sign-in instructions and installation log.

What they do radio group appears only when at least half the counted C functions match: Decompile or Polish matched code, explanatory text; otherwise task resets to decompile.

## Model and account selection

- CLI: Model select with default (account default if applicable), offered models and notes, recent models (up to eight), Multiple models, Another model…; custom input or checkbox list. When CLI offers no list, manual Add model in multiple mode.
- Account field only for installed agent supporting accounts: Default sign-in, configured accounts, removed-account placeholder and guidance to manage accounts/start separate group.
- API: saved endpoint checkboxes show name, model, host and concurrency cap; Manage endpoints, Add one, Back to your endpoints. Compact new-endpoint form defaults to DeepSeek and uses Provider, Model, API address, API key only; saves endpoint before starting. See [API_ENDPOINTS](API_ENDPOINTS.md).
- API model list fetched per selected endpoint; default model, endpoint/model pairs, Multiple models, Another model…; manual model entry and Add model to selected endpoints when multiple; missing list message. Deselecting endpoint removes its selected models; single custom model uses selected endpoint.
- Effort only if agent supports it: Model's default and backend-supported minimal/low/medium/high/xhigh/max options. Invalid remembered effort falls back; CLI single model requires model to set effort.
- Restore saved launcher choice when valid; recommended fallback, discard deleted endpoints/models; cache model selection by agent kind while switching. Retain the selected account in launcher state when switching provider; only send account_id to agents supporting accounts. Default sign-in omits account_id. Persisted launcher account reflects the most recent launch; removed account requires explicit replacement.

## Count, validation and launch

How many stepper 1–8; Functions per session numeric 1–20, global default unless override. Multiple models multiply count by selected models; maximum 24 per launch, dynamic label and disabled button when exceeded or no models selected. Multiple endpoints without multiple models distribute count across endpoints. Validate required model/endpoint; disable launch during start request, error toast and reenable. On success save launcher settings/recent model, close popover, toast task-specific message, refresh project/sidebar.

Parity: LCH-01–25. Related [AGENTS_MODELS](AGENTS_MODELS.md), [AGENT_ACCOUNT](AGENT_ACCOUNT.md).

Source for exact count limits: js/agents.js:44–46, 275–296, 467–469. Regression scenarios: tests/gui_launcher.js:200–259. Additional parity: LCH-26, MDL-29.
