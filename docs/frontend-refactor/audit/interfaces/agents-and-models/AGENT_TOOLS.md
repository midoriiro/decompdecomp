# Individual agent tools dialog

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: js/tool-settings.js; js/tool-catalog.js.

Entry from session Tools link, title Tools · session label, Close. Same catalog/presets as [GLOBAL_AGENT_TOOLS](GLOBAL_AGENT_TOOLS.md), scoped to helper ID. Counts across all agents on this computer. Required tools and globally disabled tools cannot be toggled (disabled globally marker); agent may disable additional optional tools only. Preset replaces optional toggles for this scope. Immediate toggle save, revert checkbox on failure; preset reload; loading/saving/error log, next session or MCP reconnect applies tool list. Cached calls to disabled tools rejected immediately (global page explanation).

Parity: MCP-07–09, MCP-12–14, MCP-23–25.

The four preset labels and five mandatory tools are enumerated in [GLOBAL_AGENT_TOOLS](GLOBAL_AGENT_TOOLS.md). Additional parity: MCP-31.
