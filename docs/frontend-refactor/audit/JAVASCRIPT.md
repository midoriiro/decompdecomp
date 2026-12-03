# JavaScript responsibilities and dependencies

## Scope and evidence

Inspected revision `c01ee8ab3a0743258765d9c5e98118643ab9cd3b`. Main at `cfc9cd9f0f209cad0a2d4b59ea91475a4413b7ab` has identical non-documentation blobs (recursive Git tree comparison). All 14 scripts under `src/decompnet/app/static/js/`, index.html script tags and relevant native/server integration sources were examined. Static lexical symbol scan assisted manual review of calls and state accesses; not an exhaustive AST-based call graph or dynamic execution trace. No tests run.

See [file inventory](FILES.md), [functional parity checklist](FEATURES.md), [interface reports](interfaces/README.md), [accepted decisions](../DECISIONS.md). Scope excludes the standalone website and TUI. Proposed migration boundaries are not final architecture decisions.

## 1. Inventory and startup

14 classic scripts, 389,286 blob bytes (389.3 decimal kB), 5,792 physical lines including comments and blanks (newline count). No ES module imports/exports, GUI npm manifest, lockfile, bundler, TypeScript compilation or CDN scripts. No third-party JS runtime library identified in the GUI. The separate site/package.json and lockfile use Wrangler for the website.

Actual load order from index.html (base.js introductory comment still says twelve and omits compiler-groups and deep-permuter):

| Order | Script | Lines | Bytes | Responsibility | Proposed destination |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | base.js | 356 | 18,936 | State, helpers, HTTP, jobs, theme, native bridge, routing, diagnostics | Core services, utilities, app initialization |
| 2 | sidebar.js | 305 | 18,059 | Navigation, project list, colors, new-project menu, notifications and issue reporting | Shell/navigation, notifications |
| 3 | home.js | 739 | 49,831 | File/drop identification, compilers, import, native paths, restoration, missing projects | Import and restoration |
| 4 | project.js | 901 | 61,679 | Project lifecycle, polls, map refresh, overview, rooms, catalog, forks, toolchain install/upload | Project, synchronization, collaboration, forks, toolchains |
| 5 | map.js | 247 | 12,862 | Canvas geometry, hit testing, colors, claims and incremental drawing | Function map renderer |
| 6 | prompt-settings.js | 56 | 4,849 | Global/helper prompt overrides, preview, reset, save | Prompt configuration |
| 7 | tool-catalog.js | 52 | 3,559 | Shared MCP tool schema presentation and controls | Shared tool catalog component |
| 8 | tool-settings.js | 54 | 4,165 | Global/helper tool policies and presets | Tool policy configuration |
| 9 | agents.js | 824 | 56,882 | Sessions, launch/model/account selection, endpoints, activity, costs, transcripts | Agents, launcher, activity, endpoint forms |
| 10 | function.js | 434 | 26,760 | Table, inspector, editor, manual compile, diff/history, priority, notes | Functions and inspector |
| 11 | compiler-groups.js | 27 | 1,808 | Pure display grouping and sorting | Compiler utilities |
| 12 | deep-permuter.js | 145 | 8,287 | Local search, per-function snapshots, jobs and charts | Deep Permuter |
| 13 | steering.js | 1,150 | 83,129 | Drawers/keyboard, instructions, knowledge, compiler profiles/comparison, export, settings, save/reimport/remove | Overlay primitives and multiple project features |
| 14 | pages.js | 502 | 38,480 | Global pages, accounts, toolchains, settings, updates, manual MCP and shutdown | Global features and lifecycle services |

The four largest scripts (steering, project, agents, home) account for 251,521 bytes, or 64.6%. File boundaries are not module boundaries. All scripts load synchronously without async/defer/type=module, share top-level lexical bindings and functions, and install event handlers directly against existing markup. Functions may refer to later declarations once loaded; immediate initializers need available declarations. base registers native/hash listeners; map captures the existing legend; sidebar starts event polling; pages.js:429–433 calls loadNav(), route(), pollEvents(), then schedules update checks.

## 2. Internal dependencies

Direction: consumer -> provider. Principal observed edges and representative symbols, not an exhaustive graph. Shared DOM helper $ comes from base where used.

| Consumer | Principal providers and examples |
| --- | --- |
| base.js | sidebar: markNav, closeNav, reportLink; home: showHome, renderBridgesNotice; project: openProject, stopPolling, setTab, markPlatforms, showCatalog, teamTimer; map: drawMap, colors; agents: renderLauncher, hideLaunch; steering: closeAll; pages: showAgentsPage, renderAgentsPage, showToolsPage, showSettingsPage |
| sidebar.js | base: S, api, setHtml, toast, copyText; home: openRestore; project: openJoin; agents: sentence, AUTO; function: openFn |
| home.js | base: S, api, followJob, showJobError; sidebar: loadNav, colourOf, renderNav; project: consoleOf, platformStatus, uploadFile; steering: dialog, closeDialog |
| project.js | base: S, api, baseDirty; sidebar: loadNav, renderNav, setWidths; home: removeMissingProject; map: layoutMap, applyClaims, applyAttempts, geo; agents: renderSessions, renderNow, addActivity, groups; function: L, FUNCTION_ROWS, renderList, refreshFn, renderProgress; steering: renderProjectSettings, renderSteering, dialog, renderClaimOrder; pages: renderTools |
| map.js | base: S, base, dirtyCells, moving, mapChanged, pctOf; function: openFn, polished |
| prompt-settings.js | base: api, beginWork, showJobError; steering: dialog, closeDialog |
| tool-catalog.js | No required inter-script dependency identified; DOM and supplied data/callbacks |
| tool-settings.js | base: api, beginWork, showJobError; tool-catalog: toolCatalog; steering: dialog, closeDialog |
| agents.js | base: S, api, pctOf, toast; sidebar: loadNav, PROJECT_COLOURS; project: poll; prompt-settings: showAgentPrompts; tool-settings: showAgentTools; function: openFn, polished; steering: cmdBox, wireCopies |
| function.js | base: S, api, pctOf, esc; project: refreshMap; map: drawMap; agents: fnLink; deep-permuter: renderDeepSearch, reconnectDeepSearch; steering: showDrawer, togglePrio |
| compiler-groups.js | No required inter-script dependency identified; pure grouping/sorting |
| deep-permuter.js | base: S, api, followJob; project: refreshMap, poll; function: refreshFn, showFnTab, renderFnChart |
| steering.js | base: S, api, followJob; sidebar: loadNav, closeNotes; home: fillCompilers; project: refreshMap, renderStats, compilerSuggestions; map: drawMap; agents: hideLaunch, miniMarkdown; function: openFn, giveBack, stepFn, renderList; compiler-groups: compilerPartGroups |
| pages.js | base: S, api, loadState, route; sidebar: loadNav, pollEvents; project: installToolchain; prompt-settings: loadGlobalPrompts; tool-settings: loadGlobalAgentTools; agents: endpointFields, wireEndpointFields, endpointData; steering: dialog, cmdBox, closeAll |

Bidirectional dependencies, with source evidence:

- base <-> project: base.js:323–355 routes and stops polls; project.js:6–48 uses shared S, show, api, loadState.
- project <-> agents: project.js:128–173 invokes activity/session renderers; agents.js:157–188 calls poll after actions.
- project <-> function: project.js:73–119 renders lists/progress; function.js:80–106 refreshes map after changes.
- project <-> steering: project.js:85,326–328 renders settings/steering/export; steering.js:129–162,350–376,578–618 refreshes/renders project.
- function <-> deep-permuter: function.js:54,121–122 invokes search rendering/reconnection; deep-permuter.js:84–144 refreshes inspector, map and diff.
- base <-> map: base.js:210–224 owns drawing caches and invalidates map palette; map.js consumes them.

These cycles are not inherently present bugs. A direct 14-script to 14-module conversion would retain coupling rather than solve it.

## 3. Shared state and DOM coupling

S (base.js:256–262) stores application data, selected project, overview, map/index, claims, scores, sessions, events/cursors, current tab/function and polling lifecycle. Fields are added dynamically. Additional mutable state:

| State | Owner | Use |
| --- | --- | --- |
| L | function.js:323–324 | Search, filters, sort, limits and rows |
| LZ | agents.js:197 | Launcher selection and provider caches |
| N | sidebar.js | Notification cursor, history, unread and live groups |
| groups | agents.js | Grouped activity |
| deepRuns / deepFollowers | deep-permuter.js:3–6 | Project/function snapshots and followers |
| compilerProfileJobs / compilerPartsAnswer | steering.js | Profile test/comparison and results |
| restoreJob / restoreStarting | home.js | Restoration lifecycle |
| geo / colors / shown | map.js | Canvas geometry, palette and rendering |
| base / baseDirty / moving / dirtyCells | base.js:210–216 | Canvas cache and invalidation |

project.js:9–30 clears geo, groups and L on project open; base.js:220–224 changes map palette/invalidation. Map code mutates shared function objects directly. DOM-local state includes _html, _workStatus, _workBar, _followTail, _errorBox, _copyToolbar (base.js:44,114–208). Renderers replace innerHTML, query IDs, rebind handlers and toggle hidden/class/ARIA attributes.

Preserve behaviors such as setHtml preventing needless replacement during pointer interaction, keyboard focus restoration, dirty editor text, open disclosures and incremental updates. In React, prefer stable component identity, appropriate state and refs. Exact store ownership and transition contracts belong to STATE.md and SYNC.md.

## 4. Browser and native dependencies

| API/facility | Existing use | Migration constraint/proposal |
| --- | --- | --- |
| DOM/events | Rendering and interactions | React components, handlers, refs, cleanup |
| fetch | api(), diagnostics, logs, health | Shared API client preserving request/response semantics |
| XMLHttpRequest | project.js:784–798 file upload with progress; home.js calls it | Keep upload progress; do not silently substitute fetch without equivalent behavior |
| Canvas 2D/devicePixelRatio | map.js, theme color conversion in base | Encapsulate renderer with React ref |
| SVG | Charts, sparklines, history, deep search | React SVG components preserving math/presentation |
| File/Blob/ArrayBuffer/DataView/Uint8Array | File selection and binary identification | Browser import services preserving identification rules |
| ClipboardItem/navigator.clipboard | Reports, code, commands, MCP | Preserve promise-based clipboard write for WebKit user activation and fallback (base.js:290–299) |
| localStorage | Theme, update deferral, model-advice dismissal | Preserve keys/semantics pending persistence audit |
| location.hash/hashchange | Application and project routes | Preserve compatible hashes without server routing change |
| timers/requestAnimationFrame | Polling, jobs, toast expiry, animation | Lifecycle-managed sync and local UI timers |
| matchMedia/MutationObserver/computed styles | Theme and native frame integration | Explicit theme/native adapters |
| prompt/confirm/file inputs | Native user interaction | Preserve existing semantics/platform boundaries |

### Canvas

map.js:1–170 uses Canvas 2D, calculated layout, backing canvas and dirty-cell set, not one DOM element per function. It updates attempts/claims in shared map data, draws stable cells only as needed and overlays moving/selected/flashing cells. Compiler columns load separately, preserving initial render responsiveness. Renderer honors devicePixelRatio and CSS token colors converted to sRGB. Maintain cache/incremental update strategy and hit testing; avoid thousands of React DOM nodes. Proposed: canvas ref, renderer instance, explicit data/invalidation inputs and event callback, lifecycle cleanup.

### Native host contracts

- base.js:19–41 uses native=1, pywebviewready, window.pywebview.api.set_theme(background, foreground, hover, danger), computed CSS colors converted through canvas, theme attribute observer and system-theme listener. winwindow.py:111 implements set_theme. Preserve bridge and theme synchronization.
- steering.js:77–92 defines global decompClose(), returns "wait" synchronously, then handles /api/close and keep-working/quit workflow. winwindow.py:29,74, macwindow.py:16,72 and gtkwindow.py:28–29,81 evaluate it from the host. ES module functions are not automatically global: retain an explicit window.decompClose integration entry point with synchronous return and asynchronous workflow.
- Retain native WebView and Python code; no replacement host required. Packaging is separately audited.

## 5. HTTP, jobs and synchronization dependencies

base.js:77–87 centralizes JSON requests: relative paths, default GET, X-Decomp: 1 for non-GET, JSON or raw application/octet-stream body, JSON parsing with null fallback, server error text or status fallback. project.js:784–798 uses XMLHttpRequest with same mutation header and raw content type, with upload progress. Direct fetch calls also cover diagnostics (base.js:89–95), logs (home.js:538–544, sidebar.js), /health during restart (pages.js:395–398) and static reads. New client must accommodate different transport/response needs.

followJob (base.js:144–158) reads /api/job every 500ms, updates logs, returns result or throws with job snapshot for error/cancelled; optional active guard stops following without canceling backend job. beginWork and showJobError manage progress/disabled-state restoration and persistent errors. Other job followers handle domain-specific cancellation and reconnect logic. Preserve current backend semantics.

| Source | Mechanism |
| --- | --- |
| project.js:3–5,6–55,128–187 | Project polls 1s, stats 8s, map fallback 20s; generation checks and cleanup |
| sidebar.js:14–34,229–242,304 | Single-flight project list and global notifications polling |
| base.js:311–321 | Agent detection every 1.5s while detecting |
| base.js:144–158 | Job polling 500ms |
| pages.js:376–406,429–433 | Restart polling and health/version/build checks; periodic update checks |
| map.js | Animation frames and rendering invalidation |

Existing synchronization pattern is polling. No SSE addition or backend change authorized. Full endpoint schemas, concurrency rules, timers, persistence and tests are separate audit workstreams.

## 6. Resource and dependency boundaries

index.html CSP: default-src 'self'; img-src 'self' data:; style-src 'self'; script-src 'self'; connect-src 'self'; font-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none'. Existing code avoids generated inline style attributes, sets properties through DOM APIs (sidebar.js:3–4, map.js:44–45); uses esc() or textContent for untrusted text. Preserve security boundary rather than transferring generated HTML wholesale into dangerouslySetInnerHTML. No CSP relaxation proposed.

routes/pages.py:43–53 serves packaged index.html with no-store after host/session checks; :87–97 serves /assets paths with MIME types and no-cache via support.py:static_file. Python-rendered pairing/compatibility and invitation pages remain server-rendered. Vite output and local assets must be compatible with existing serving and launch contracts; build integration deferred. Website Wrangler and Python/native dependencies are not GUI JavaScript dependencies.

## 7. Proposed migration boundaries

Prefer application composition/routing -> feature UI -> explicit state/actions and synchronization -> API/native/browser services and pure utilities. Services must not import feature renderers; use state transitions and narrow callbacks/events instead of imperative cross-feature renders. Exact direction and directory layout remain subject to architecture/migration review.

Good extraction candidates: compilerPartGroups() (compiler-groups.js), formatters in base.js, searchFunctions and sorting/filter predicates where independent of global state, binary-identification helpers from home.js after separating state/DOM-dependent routines, shared MCP tool catalog. DOM-building toolCatalog is a reusable component candidate, not a pure utility. Preserve algorithm semantics.

High coupling areas: project lifecycle/collaboration/forks in project.js; compiler, scope, export and shared drawer logic in steering.js; launcher/session/activity/endpoint logic in agents.js; import/restore workflows in home.js. Split by feature rather than one replacement module per script.

## 8. Conclusion and limitations

Primary architectural risk: shared mutable state and bidirectional rendering dependencies, not existing npm dependencies. React/TypeScript/Vite enable explicit modules/composition while retaining optimized canvas, upload progress, HTTP and native bridge. This report does not select new packages, change the accepted stack, redefine feature parity or implement the refactor.

Existing behavior remains tracked in FEATURES.md and interface reports; preserve existing regression assertions. Detailed CSS/theme, API, state, synchronization, persistence, external-dependency, test, packaging and technical-debt analysis remain separate tasks. Static review, not runtime validation or exhaustive dynamic call graph. No application, test or CI changes.
