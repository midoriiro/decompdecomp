# Global Agents & Models page

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:480–507; js/pages.js:1–145; js/base.js (agent detection).

## Page structure

agentsPage / Your AI agents. Five disclosures: Agent apps on this computer (open), Agent prompts (closed), Agent tools & usage (closed), Connect another AI tool with MCP (closed), Models with an API key (open). Dynamic disclosure summaries for installed apps/detection, overrides, enabled tools, connections, saved endpoints. Refresh actions in apps/tools summaries prevent default disclosure toggle. Initial loading text and asynchronous state loading.

## Application cards

agList excludes built-in API agent types. Each card shows name/vendor, installed marker or Install button (disabled for missing prerequisite). Installed facts: version/checking/unknown, default model or app's own, model count or any you type; model disclosure with chips and note tooltips, sign-in guidance. Uninstalled: prerequisite explanation, manual command and Copy. Installation log, busy/error/success and reload. agRefresh disabled while refreshing. Additional accounts disclosure only for supported apps; see [AGENT_ACCOUNT](AGENT_ACCOUNT.md).

Other panels: [GLOBAL_PROMPTS](GLOBAL_PROMPTS.md), [GLOBAL_AGENT_TOOLS](GLOBAL_AGENT_TOOLS.md), [MANUAL_MCP](MANUAL_MCP.md), [API_ENDPOINTS](API_ENDPOINTS.md). Parity: MDL-01–06, MDL-27, MCP.

Agent detection polling: js/base.js:311–321, DETECT_POLL_MS=1500. While agents_detecting is true, schedule loadState again in 1.5 seconds; when it ends, refresh open launcher and visible Agents & Models page. Additional parity: MDL-30.
