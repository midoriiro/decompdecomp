# Existing frontend file inventory

## Scope and evidence

Inspected main revision `441fb03b9d19ec6b0cfc05f4dced600c01a946dd`. Inventory based on the recursive Git tree, HTML script/style references, JS declarations, sections and event handlers, and selected Python integration sources. This is static inspection, not a runtime test or exhaustive behavior/dependency audit. File sizes are Git blob bytes (decimal kB when converted).

The GUI is in `src/decompnet/app/static/`. The standalone website (`site/`) and terminal UI (`src/decompnet/app/tui/`) are outside the proposed GUI rewrite; retain their behavior. Python integration and packaging are audit boundaries, not rewrite targets.

## Source inventory

17 source files: 14 JavaScript (389,286 bytes), 2 CSS (115,552 bytes), 1 HTML (53,729 bytes); total 558,567 bytes. All 14 JS files are loaded as classic scripts by index.html, in the order below. There is no frontend build step for this GUI today. Shared globals and execution order require later dependency analysis.

| Path relative to static/ | Bytes | Responsibility |
| --- | ---: | --- |
| index.html | 53729 | Application shell, page and dialog markup, styles and scripts, content security policy (CSP). |
| tokens.css | 16379 | Generated no-slop-design tokens. |
| app.css | 99173 | Global styles, layout, navigation, pages, controls, maps, drawers, responsive and theme rules. |
| js/base.js | 18936 | Shared state; DOM and formatting helpers; HTTP client; error reporting and backend logging; toast notifications; asynchronous job tracking; theme selection and persistence; routing; agent detection; clipboard and local folder actions; project transition cleanup. |
| js/sidebar.js | 18059 | Navigation; project list refresh and filtering; project colors; responsive sidebar; new-project menu; issue reporting; notification polling, grouping, history, unread status, clearing and navigation to notified items. |
| js/home.js | 49831 | Home screen; file selection and drag/drop; ROM/executable header and platform detection; debug-symbol selection; compiler selection and installation; local-path and demo imports; import progress and errors; restore workflow; missing-project removal; legacy MCP bridge migration notice. |
| js/project.js | 61679 | Project opening and tabs; generation-aware polling; map/statistics refresh; project header, overview, progress and agent KPIs; compiler status and suggested next actions; missing projects; collaboration rooms, host/guest views, invitations, joining and reconnecting; toolchain installation; public decompilation catalog; fork creation, setup, checks and uploads. |
| js/map.js | 12862 | Canvas progress and compiler maps; layout and hit testing; theme colors; compiler columns; active claims; incremental attempts and cell rendering; animated active functions. |
| js/prompt-settings.js | 4849 | Global and per-agent prompt configuration; explicit overrides and inheritance; loading and saving prompt settings. |
| js/tool-catalog.js | 3559 | Shared tool schema cards for transcripts, MCP setup and tool controls. |
| js/tool-settings.js | 4165 | Global and per-agent optional-tool policies; catalog refresh and policy editing. |
| js/agents.js | 56882 | Active work and agent state; sessions and sorting; launcher, model selection, counts and endpoints; start/stop and removal of paused agents; costs, model advice and dismissal persistence; activity charts; computer identity and room agents; function links; grouped activity and autopilot events; individual logs, messages, thoughts and simple Markdown rendering. |
| js/function.js | 26760 | Function inspector and list; search, filtering, pagination and navigation; C and assembly highlighting; manual editor and compile attempts; claim/release lifecycle; set aside/reopen; priority and notes; score history; instruction-level diff; source copy; progress rendering. |
| js/compiler-groups.js | 1808 | Display-only grouping and sorting of compiler parts without changing compiler identity or argument order. |
| js/deep-permuter.js | 8287 | Start/stop deep search; per-function result snapshots; polling and reconnecting; progress charts; result/diff viewing; inspector expansion. |
| js/steering.js | 83129 | Drawers, dialogs, keyboard/focus and close confirmation; agent instructions, suggestions and knowledge; rename; claim ordering and priority; autopilot; source export; project scope and unanalysed functions; compiler/flags and auto-adjust; reimport/recheck; save location and deletion; compiler profile comparisons, default-profile tests, progress, failure groups and results. |
| js/pages.js | 38480 | Agents/models and accounts, usage and refresh; compilers/tools and local kits; Linux VM preparation; global settings including ROM library, functions per session, autopilot and budget; update checking and automatic updates; release/branch switching and restart; manual MCP setup; application shutdown. |

## Other static resources

| Path relative to static/ | Bytes |
| --- | ---: |
| favicon.ico | 10794 |
| favicon-dev.ico | 10796 |
| icon.svg | 340 |
| fonts/Archivo-400_800.woff2 | 90104 |
| fonts/IBMPlexMono-400.woff2 | 14708 |
| fonts/IBMPlexMono-600.woff2 | 15620 |
| fonts/OFL-Archivo.txt | 4388 |
| fonts/OFL-IBMPlexMono.txt | 4456 |
| demo/README.txt | 835 |
| demo/demo-quest-64.z64 | 2097152 |

Local fonts and their license notices, production/development icons and the bundled 2 MiB demonstration ROM must be accounted for in migration.

## Python and native integration boundaries

Paths relative to `src/decompnet/app/`, unless otherwise stated.

| File | Role |
| --- | --- |
| server.py | Local HTTP server, window initialization and host restrictions. |
| routes/pages.py | Serves index.html and /assets/{name:path}; page access boundary. |
| support.py | static_file() reads packaged static resources. |
| routes/__init__.py, forks.py, life.py, projects.py, rooms.py, setup.py, state.py (under routes/) | Backend routing surface; detailed endpoint audit deferred. |
| window.py | Platform window selection and prerequisites. |
| winwindow.py | pywebview/Edge WebView2 native Windows host. |
| winchrome.cs, winhelper.py, wintray.py, tray.py | Native Windows and tray integration candidates for later audit. |
| macwindow.py, gtkwindow.py | Other platform window integrations; preserve compatibility. |
| launcher.py | Launchers and shortcuts. |
| pyproject.toml (root) | Python packaging and platform dependencies. |
| packaging/windows/build.ps1 (root) | Windows build, icon copying and WebView2 prerequisite. |
| packaging/windows/installer.wxs, bundle.wxs, portable-launcher.cs, smoke_portable.py, icon.ps1, portable-README.txt (root) | Windows distribution and validation files to inspect during packaging audit. |

The existing Windows GUI already uses WebView2; replacing the native host is not required merely to adopt React. Existing CSP, local HTTP access restrictions and static resource serving must be preserved and assessed for build/dev integration.

## Existing GUI tests

`tests/test_gui.py` invokes Node scripts against simulated page behavior and also inspects HTML/CSS. The following 13 scripts are present under tests/:

- `gui_compiler.js`
- `gui_compiler_groups.js`
- `gui_deep_permuter.js`
- `gui_function.js`
- `gui_launcher.js`
- `gui_linuxvm.js`
- `gui_manual_mcp.js`
- `gui_map.js`
- `gui_polls.js`
- `gui_progress.js`
- `gui_prompt_settings.js`
- `gui_restore.js`
- `gui_tool_settings.js`

No tests were run or modified. Detailed coverage and other related Python tests remain for the test audit.

## Follow-up

This inventory maps files to responsibilities, not every user-visible behavior. The next task is the exhaustive feature inventory (FEATURES.md), followed by interface mapping and JS dependency analysis. Do not treat this report as the final parity checklist. No application, test or CI changes are part of this audit.
