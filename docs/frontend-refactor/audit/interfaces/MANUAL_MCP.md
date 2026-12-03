# Manual MCP connections

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:489–504; js/pages.js:434 onward.

## Status and creation

Local server status: transport, port, copyable URL, loopback-only warning, no public endpoint/OAuth; mcpStatus. Project selector mcpProject loads projects with disabled loading/no projects/error variants, retains previous selection if available. Create connection disabled without project; Refresh reloads projects/server. Changing project clears generated configuration and refreshes tools/connections. Request counters reject stale reads.

Creation returns project-scoped bearer credential, displayed only at creation. mcpConfig shows setup steps for Streamable HTTP, Authorization header, project_info and server instructions; copyable JSON config and expandable copyable instructions. Warning that credential can read/change project, keep private, recreate if lost; connections survive restart, URL port may change. Errors in mcpLog; busy button and status.

## Catalog and existing connections

Available tools disclosure with count; each tool name, description, nested Input schema disclosure with formatted JSON. Your manual connections disclosure lists name and slug, Revoke action or empty message. Revoke disables button, clears config and refreshes; error log and reenable on failure. Server information refresh updates dynamic connection count.

Parity: MCP-15–20, MCP-26–28.
