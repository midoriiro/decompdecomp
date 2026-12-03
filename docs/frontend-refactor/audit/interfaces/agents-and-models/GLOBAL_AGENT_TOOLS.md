# Global agent tools and usage

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: index.html (agentToolCatalog, agentToolCoverage, agentToolsRefresh, agentToolLog); js/tool-settings.js; js/tool-catalog.js.

## Policy controls

Optional tools can reduce context; global switches apply to every agent. Required core tools locked. New list applies next session or MCP reconnect, cached disabled calls rejected immediately. Refresh action disabled while pending and does not toggle disclosure; summary enabled/total. About usage counts disclosure explains coverage and least-used-first sorting. When backend supplies presets, Tool preset select (label and tool count), Apply preset replaces optional toggles; summary enabled tool count and total definition characters.

## Catalog

Sort by calls ascending then name. Total tool count; per-tool disclosure: name, checkbox, call count, required marker; description or fallback. Expanded usage by task and definition characters. Named parameters list: key, required/optional, type (including union), description, enum choices, default; No named parameters fallback. Toggle immediately saves, disables while pending, restores previous checkbox on failure; toast on success. Preset application disables controls, reloads catalog; errors in log. Shared catalog also used for historical transcripts; manual MCP has separate raw schema presentation. Individual variant [AGENT_TOOLS](AGENT_TOOLS.md).

Parity: MCP-07–14, MCP-23–25.

## Existing policy definitions
Source: src/decompnet/app/tool_policy.py:9–29 (repository-relative). Presets: full / All tools; matching / Matching essentials; investigation / Compiler and data investigation; polishing / Polishing and names. Tool counts depend on available handlers. Five required tools: project_info, claim_function, get_function, compile_and_diff, release_function. Required tools remain enabled in every preset. Individual policy cannot re-enable globally disabled tools.

Additional parity: MCP-31.
