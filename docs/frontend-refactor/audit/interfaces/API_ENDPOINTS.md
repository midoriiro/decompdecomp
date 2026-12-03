# API endpoint management

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: js/pages.js (renderAgentsPage); js/agents.js (endpointFields, wireEndpointFields, endpointData, renderLauncher).

Models with an API key disclosure, saved endpoint count. Card header name, model and host; new card A new endpoint. Full form: Provider (backend presets), Model, API address, password API key (saved-key placeholder, autocomplete off), Name, Context size (tokens, automatic placeholder), Sessions at once (no limit placeholder). Provider change fills model/address preset. Key stays local and sent to configured address only (UI explanation). Context/concurrency guidance for local servers. Add/Save, Forget the key only if saved key, Remove existing, Cancel new when others exist. New form initially visible if no endpoints, otherwise Add an endpoint; successful changes refresh page and toast; failure toast.

Launcher compact form has only first four fields, saves new endpoint before launch. See [AGENT_LAUNCHER](AGENT_LAUNCHER.md). Exact presets backend-driven.

Parity: MDL-13–24, MDL-28, LCH-14–18.
