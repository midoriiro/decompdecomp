# Frontend state management audit

## Scope and evidence

Inspected revision `06d89105c3363a79089867383227aead98f58a06`. All 14 classic scripts in `src/decompnet/app/static/js/` were retrieved and scanned for shared state accesses, declarations and mutations; principal transitions were reviewed in context. Ten existing GUI test files were inspected for relevant assertions. Static, targeted review, not an exhaustive AST/data-flow analysis or a runtime test. No tests run. Source line references below refer to that revision; paths are relative to the JS directory unless otherwise stated.

See [JavaScript](JAVASCRIPT.md), [API](API.md), [features](FEATURES.md), [interfaces](interfaces/README.md) and [decisions](../DECISIONS.md). Zustand is accepted; the store boundaries below are proposals, not new accepted decisions. Synchronization timing, persistence mechanisms and comprehensive test coverage remain separate audits.

## 1. Current ownership model

`base.js:256–262` initializes a shared lexical object S; other scripts add fields dynamically and mutate it directly. No centralized subscription mechanism: network responses and user actions explicitly invoke DOM renderers. Backend snapshots, UI selections, caches, request bookkeeping and DOM references coexist. The Python backend remains authoritative for business data and side effects.

### Shared fields

| Fields | Writers / origin | Lifetime and consumers |
| --- | --- | --- |
| st, st.settings | base loadState; settings, accounts, launcher, notifications, bridge notice | Application; backend /api/state and mutation responses; settings and providers used across pages |
| projects | sidebar loadNav; home fallback | Application; /api/projects, signature/no-change compatibility and navigation |
| agents | initialized in S | No direct subsequent access identified in lexical scan; do not assume it is required runtime state |
| slug, gen | base leaveProject; project openProject | Current project opening identity; gen invalidates old live requests |
| ov | project open/poll; steering actions | Project overview, priority, instructions, compiler/scope, collaboration and save location; replace whole snapshot or patch fields |
| map, byName, mapSig, lastMapFetch | project refreshMap; map mutates rows | Project map /api/map; name-index and row index; incremental claim/attempt/compiler updates |
| claims, claimSig | project poll | Current claim snapshot, derived signature; map, function list, agent/inspector views |
| scores, lastAttempt | project poll | Per-function attempt history and cursor for the opening; agent/activity views |
| lastEvent, seq, primed, openedAt | project open/poll | Per-opening event, attempt and per-session feed cursors; first-poll suppression of fresh flashes |
| sessions, feeds, logFor | project poll/open; agents | Session snapshot plus bounded per-session feed, selected transcript |
| stats, today | project loadStats; function renderProgress | Backend statistics and derived count of matches within last 24h |
| flash | project poll; map draw | Transient match animation timestamps |
| timer, statsTimer, detectTimer | project/base | Timer handles; service resources rather than business state |
| tab, mapView | project/map | Selected project tab and map mode; hash route for tab, compiler mode falls back when unavailable |
| covered, roomSig | project render | Room cover and identity/tint bookkeeping |
| apFeed | project/agents | Autopilot activity aggregate with DOM row reference |
| fn, fnDetail, ftab, which, diffKey, editDirty, myClaim | function; steering; deep-permuter | Inspector selection, backend detail, tab, diff variant/cache, draft protection and manual claim |
| costsAt, costsSlug, modelAdvice | agents | Cost request throttle and current advice; rows primarily rendered into DOM |
| dialogKind, notesFrom, dynamic drawerFrom/dialogFrom | steering/sidebar | Overlay type and focus return DOM references |
| knowAt, knowSlug, answerTimer, removedParts | steering | Knowledge throttle, compiler polling, transient removed-part revert records |
| addingEndpoint, updating | pages | Account/endpoint editing and update-in-progress state |

Evidence: base.js:301–355; project.js:6–188,220–328; map.js:35–120,165–215; function.js:21–208,299–324,419–434; agents.js:59–112,173–176,280–309,736–824; sidebar.js:14–49,229–289; steering.js:5–70,134–244,388–639,663–679; pages.js:56–119,253–406. Some fields retain old values until subsequent reads; an initialization list is not proof of complete cleanup.

### Additional mutable state and local ownership (all scripts)

| Script | State outside S and principal boundary |
| --- | --- |
| base.js | base, baseDirty, moving, dirtyCells canvas cache; theme preference and computed theme; DOM _html, work status/bar, log tail, error/copy controls; toast lifetimes |
| sidebar.js | navLoading/navAgain/navSig; color map keyed by project array identity; navFilter/navDrawn; N.last/polling/history/live/unread/loaded; menu and notification visibility |
| home.js | picked File/ArrayBuffer, detected metadata and sidecars; import controls, progress and errors; restoreJob/restoreInput/restorePolling/restoreStarting/restoreCancelling/restoreError |
| project.js | pollingGen, statsLoading, teamTimer; project/room/fork/catalog forms and transient job controls |
| map.js | colors, geo, animating, ccIndex, shown, resizeT; canvas and hit testing |
| prompt-settings.js | scoped fetched fields and explicit override checkbox/textarea drafts, host._promptFields and open disclosures, preview, pending/error states |
| tool-catalog.js | supplied options and DOM controls/callbacks; no independent shared store |
| tool-settings.js | scoped info.tools, presets, stats element, toggles, pending and error state; failed toggle rolls back |
| agents.js | LZ launcher selections and per-provider/endpoint caches; groups activity aggregation; model dismissal localStorage; activity/transcript DOM |
| function.js | fnBusy; L search/filter/sort/direction/limit/rows; textarea value, selection, scroll and compile feedback |
| compiler-groups.js | pure grouping/sorting helper; no independent persistent/shared mutable state identified |
| deep-permuter.js | deepRuns map keyed by project/function; deepFollowers set keyed by job ID; stop intent, input controls, expansion |
| steering.js | compilerAnswerCache, compilerPartsAnswer/Slug/Signature, compilerDisplayedGroups, compilerProfileJobs, compilerGroupsOpen/compilerReasonsOpen, compilerRows/Job/JobSlug/ResultsSlug/HasRun/ResultFilter/SeenCompleted/Refreshing; forms and work controls |
| pages.js | toolFilter, updateInfo, manualMcpRead/manualMcpProjectsRead; settings inputs, account/endpoint forms, one-time MCP configuration and progress |

## 2. State transitions and invariants

### Project, map and function list

- Opening a project increments gen; resets event/attempt/feed cursors, score/flash maps, claims, sessions, statistics, map and activity. Loads overview, handles missing and unready fork branches, then refreshes map and primes live polling. Search/filter/limit reset; L.sort and L.dir are not explicitly reset in this path. Leaving stops project intervals, increments generation, clears slug and team timer (base.js:323–355; project.js:6–55).
- Same-project hash tab change selects a tab without reopening project, but route closes overlays first. Unknown tab falls back to overview (base.js:323–344; project.js:73–95).
- /api/map replaces normalized rows and rebuilds name index. Existing compiler metadata is carried by vram until /api/mapcolumns returns. /api/live updates cursors, scores, claims, sessions and overview; skip incremental attempts on first poll because map snapshot already includes them. Invalidating events or a truncated live response trigger refresh. Claim overlay preserves matched/asm states; attempts increment counts and update best only for qualifying compiled attempts (project.js:96–175; map.js:55–120).
- L.rows is the filtered/sorted order used for inspector next/previous navigation when viewing the list. Initial display limit 200; show more adds 500. Preserve ordering, not merely visual rows (function.js:312–434).
- Canvas cache and animation should remain renderer-owned. Do not copy canvas objects or dirty sets into a persisted store; use explicit invalidation and selective updates instead of a React DOM element per function (map.js:78–247).

### Inspector and manual compilation

Opening a different function releases a previous manual claim, resets dirty flag and diff/tab selection; reopening the same visible function preserves selections. Refresh loads detail and only replaces editor text if clean or first load. Default tab is code for matched/no scores, otherwise diff. Diff variant defaults to best when a distinct best is available; manual try selects latest and clears dirty/diff key; successful match clears manual claim, otherwise keeps it until moving away. Closing drawer releases claim. Notes, set-aside/reopen and priority mutate backend and refresh relevant snapshots (function.js:21–208,299–321; steering.js:5–27,241–250).

### Agents, notifications and settings

- Launcher initializes once from available provider and saved launcher choices. Validate saved endpoint IDs; preserve single/multiple model mode, account, model, effort, count, task and optional per-session override. LZ.per starts null; send per_session only when explicitly selected. Successful start patches launcher/recent model settings locally, then polls and refreshes navigation (agents.js:197–225,280–309,316–538). Do not convert an inherited default into a fixed override.
- Sessions come from live snapshots; retain stable display ordering and feed cursors, first-poll reset, bounded feed (400 lines per helper) and activity list (300 rows). Distinguish application-wide notifications from per-project activity. N keeps at most 300 historical events; opening marks unread zero and loads history once; clearing sends notes_cleared_to to backend. Failed clear may reappear after restart (agents.js:40–46,113–188,684–824; sidebar.js:146–289).
- Settings are server-authoritative; update S.st.settings with returned snapshot. Theme is local preference, including system choice. Model advice dismissal by project/model lasts 24h, max 50 models; do not conflate dismissal with current advice (base.js:219–253; agents.js:59–112; pages.js:253–312).
- Prompt overrides are explicit: unchecked inherits; preview does not save; reset sends empty overrides; preserve open disclosures. Tool settings update scoped metadata on success, roll back failed toggles; presets replace optional toggles for that scope (prompt-settings.js:2–56; tool-settings.js:2–54).
- Manual MCP project selector and info have request sequence counters. Newly created credential appears once; clear displayed config on project change/revocation. Treat credentials as transient, never persist or log them in a proposed store (pages.js:436–502).

### Jobs, dialogs and transient forms

- Generic beginWork/followJob manages controls, logs, status and terminal error/cancel handling. A follower ending is not backend cancellation (base.js:114–208). Native File objects and DOM nodes are not serializable business state.
- Restore retains input/job across dialog close and reopen. Cancel before job ID sets intent, then sends cancel when ID arrives. Single follower; success resets draft, refreshes nav and routes to restored project. Error/terminal cancellation permits recovery (home.js:619–739).
- Deep search uses project/function key plus per-job follower deduplication; snapshots continue updating while away, current-view render is guarded. Reconnect reads last snapshot and running job. Stop intent survives a running update; cancel uses explicit endpoint (deep-permuter.js:79–145).
- Compiler answer has full and summary cache keyed by slug; summary merges prior function lists by part/profile identity. Profile cleanup/default-test jobs use project/profile identity; compiler comparison maintains job ID, project, saved results, selected filter and result refresh markers; saved results loaded separately from progress counts. Stop is explicit; re-open can reconnect (steering.js:653–905,940–1150).
- Preserve focus return and Escape ordering (launcher, notifications, dialog, drawer); store DOM refs locally. Keep user form drafts, disclosure expansion, selected filters, disabled states, errors, scroll and focus separate from remote snapshots (steering.js:5–70; base.js:44,114–208).

## 3. Proposed ownership in React/Zustand

Use domain ownership, not a literal port of S. These seven logical stores/slices are provisional; whether composed into fewer physical stores is deferred.

| Logical domain | Owns | Excludes |
| --- | --- | --- |
| appStore | Environment, server settings, detected providers, install metadata | Form drafts and timer handles |
| projectStore | Project catalog, active identity/opening, overview, collaboration and stats | Duplicate function/session entities |
| functionStore | Normalized function rows, claims, score history and scoped detail/diff snapshots | Editor draft and canvas internals |
| agentStore | Sessions, feeds, activity, launcher configuration/caches | DOM rows and focus |
| notificationStore | Event history, cursor, unread and grouping | Toast DOM references |
| jobStore | Scoped job snapshots, pending/cancel intent, recoverable errors | Timer handles and component DOM |
| uiStore | Shared route/view/overlay and selection state where needed | Local input, scroll, focus and disclosure state |

Keep component-local state in React and refs, derived values in selectors (filters, counts, percentages, labels, indices where efficient), network lifecycle and timers in the dedicated synchronization service, and imperative Canvas state in renderer instance. Preserve server authority. Do not persist whole stores; explicit persistence audit will determine allowed keys and lifetimes. Avoid independent duplicate writable copies of backend records. Update entities with selective immutable transitions or equivalent explicit versioning; retain map invalidation/performance. Scope async actions by project opening, function, request variant or job ID as applicable. Exact event contracts and implementation belong to later phases.

## 4. Risks and open questions

| Risk | Static evidence | Migration concern |
| --- | --- | --- |
| Stale response across scope | Live poll guards gen; map/stats guard slug; refreshFn checks name, loadDiff checks detail name but not variant; costs/knowledge lack a post-await slug guard in examined path | Same slug reopened, same function in another project, rapid variant changes; review request identity and invalidation |
| Request overlap | fnBusy is a single flag, S.ov replaced by poll and user mutations | Latest selected function may be waiting; stale snapshot may overwrite newer mutation; verify semantics rather than assume |
| Shared in-place mutation | map.applyClaims/applyAttempts and loadMapColumns modify objects; S.ov.priority and settings patched | Naive reference subscriptions can miss changes; keep selective notifications |
| Dirty drafts | editor dirty guard, DOM-owned forms and disclosures | Remount or new snapshot may discard input |
| Work tied to rendering | restore/deep followers survive view, compiler and generic job controls mix DOM and async operations | Unmount must not implicitly cancel backend work; reconnect and terminal feedback |
| Derived duplication | map index, L.rows, S.today, signatures, groups and cached HTML | Clear authoritative ownership; avoid redundant mutable state while preserving performance |
| Sensitive transient data | MCP credential generated once, API endpoint/account input | Never blanket-persist state or expose it in logs |
| Unbounded or stale cache | scores and deep/profile maps have different lifetimes; feed and notification caps explicit | Audit eviction/reset policy separately; don't silently change user-visible history |

These are code-observed differences in protection or migration risks, not reproduced production bugs. No fixes are proposed for this audit.

## 5. Existing regression evidence

Selected tests under `tests/` were retrieved for static inspection. Direct assertion examples verified in eight: gui_function.js (best/latest switch and pin visibility); gui_restore.js (draft, start/cancel controls and cancellation job ID); gui_deep_permuter.js (progress, result and stopped state); gui_map.js (dirty-cell redraw and hover states); gui_prompt_settings.js (inheritance, preview, save, reset and open disclosure); gui_tool_settings.js (toggle payload and rollback); gui_compiler.js (removed profile revert metadata and reopen behavior); gui_manual_mcp.js (selection, pending state, configuration and error handling). gui_polls.js and gui_launcher.js were also retrieved and scanned; this pass did not establish individual assertions from them. Full test analysis remains separate; no tests executed or changed.

Migration acceptance should cover project opening/reopening and stale response guards, inspector draft/claim lifecycle, map incremental updates, launcher inheritance, job survival/reconnection/cancellation, notification cursor and clear behavior, settings scopes, and local UI focus/selection. These are review targets, not claims of existing test coverage.

## 6. Conclusion and limitations

The current GUI has mixed state ownership and imperative update chains. The accepted React/Zustand stack can make ownership and transitions explicit while preserving optimized Canvas and the existing Python API. This report is a static inventory of principal state and transitions, not an exhaustive proof of all DOM fields or request interleavings. Store grouping, cache policy and transition guards need design review; no application, test, CI or roadmap changes in this audit PR.
