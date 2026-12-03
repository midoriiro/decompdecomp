# Frontend synchronization audit

## Scope and evidence

Inspected revision `844fa496676d7f726813d606bbc7dd233f41cbf8`. All 14 JavaScript scripts in `src/decompnet/app/static/js/` were scanned for timers, polling, visibility checks, job followers and browser transport mechanisms. Principal paths were examined in context, with targeted review of Python routes, engine GUI data retrieval, job support and regression assertions. JS paths below are relative to the static/js directory; Python paths are relative to src/decompnet/app/. Static audit only; no runtime measurements or tests executed. This report describes the existing system; it does not propose a replacement architecture.

Related reports: [JavaScript](JAVASCRIPT.md), [API](API.md), [state](STATE.md), [features](FEATURES.md).

## 1. Synchronization inventory

The GUI uses HTTP request/response polling and action-triggered reads. No EventSource, WebSocket or AbortController usage was identified in the 14 scripts. Native/browser events also affect rendering. The application's internal collaboration transport is outside this frontend audit.

| Flow | Nominal cadence / trigger | Existing lifecycle / gate | Source |
| --- | --- | --- | --- |
| Project live | 1,000 ms interval | Open ready project; skip same generation already polling; hidden window skipped after priming; stop on leave | project.js:6–55,128–175 |
| Project stats | 8,000 ms interval plus initial/tab requests | Only overview/agents, visible, no same-slug request pending | project.js:73–85,176–188 |
| Function map | Initial, forced invalidation, or elapsed >20,000 ms checked by live poll | Not independent interval; conditional signature request when not forced | project.js:96–175 |
| Compiler map columns | After map refresh for non-fork projects | Separate request, accepted for current slug | map.js:55–69; project.js:119 |
| Global project list | 5,000 ms interval plus startup and explicit refresh | Single flight, one queued non-timer refresh; skip hidden window if list already populated | sidebar.js:14–37,83; pages.js:429 |
| Global notifications | 2,000 ms interval plus startup | Single flight; not gated on current project or document visibility | sidebar.js:146–150,229–242,304; pages.js:431 |
| Agent discovery | 1,500 ms timeout | loadState repeats while agents_detecting; launcher/page refresh when complete | base.js:301–321 |
| Job follower | 500 ms after response | While active; done returns result, error/cancel throws; optional active guard | base.js:111–161 |
| Restore follower | 500 ms after response | Single follower while job running; survives dialog closure; reopen can resume | home.js:619–739 |
| Collaboration host | 5,000 ms interval after initial read | Team dialog open; skip when typing in an input; stops on next closed-dialog tick or project leave | project.js:297–304,497–522 |
| Collaboration guest | 4,000 ms interval | Renders existing room state, no independent HTTP read in interval | project.js:497–505 |
| Compiler answer | 5,000 ms timeout while checking; manual check also schedules | Response accepted only for current slug and Settings tab; summary/full modes | steering.js:653–679,886–906 |
| Model costs/advice | 30,000 ms throttle per current slug; force bypass | Called by relevant rendering path, not independent interval | agents.js:59–112 |
| Knowledge | 30,000 ms throttle per current slug; force bypass | Called by steering render/actions, not independent interval | steering.js:169–214 |
| Update availability | Initial timeout 4,000 ms, interval 600,000 ms; explicit checks | Development copy skips; update offer suppressed if overlays open or target dismissed | pages.js:313–358,429–433 |
| Update/restart | 1,000 ms wait each iteration | Single updating flag; poll update status and health; reload when version/build differs | pages.js:372–406 |
| Function row relative dates | 15,000 ms interval | Local DOM refresh, visible window and Functions tab, no HTTP | function.js:391–402 |
| Canvas animation | 33 ms timeout then animation frame when needed | Local rendering; animating guard | map.js:165–215 |
| Canvas resize | 120 ms debounce | Local layout when map present and Overview selected | map.js:244–247 |
| Notification navigation | Up to 50 waits of 100 ms | Wait for target project to open before opening function | sidebar.js:290–299 |

Other local timers: toast show/fade/removal (base.js:97–109), notification toast expiry (sidebar.js:149,218–220), import elapsed display (home.js:503–525; cleared in finally), home card animation (home.js:65), search focus delay 50 ms and copy feedback 1,500 ms (steering.js:48–56). Prompt settings, tool settings, tool catalog and compiler groups contain no independent polling timer. Job followers are invoked across home, project, agents, steering, pages and deep-permuter. No measured throughput: nominal rates omit request duration, browser throttling, conditional execution and manual refreshes.

## 2. Project lifecycle and live delta contract

- Opening a project increments S.gen, resets cursors/priming and selected project data, requests overview and app state as needed, handles missing/unready projects, fetches map and performs initial live poll before installing intervals. Leaving stops project intervals, increments generation, clears slug and team timer (base.js:323–355; project.js:6–55).
- /api/live receives slug, e (event ID), a (attempt ID), s (JSON map of session ID to last feed sequence). Backend touches project progress, calls net.live and adds manager.snapshot(since) sessions filtered to slug (routes/projects.py:56–65).
- engine/gui.py:19–25,331–357 selects newest 60 events and newest 80 attempts after their cursors, then reverses to ascending order. Claims include local and linked-room claims; expired claims may be removed during polling. cut is true when attempt count equals 80 (a conservative indication of a possible gap, not proof of truncation).
- Client advances cursors with maximum IDs, stores score samples, applies incremental attempts except on first poll (map snapshot already fetched), updates claims, sessions, feed sequences and overview; fresh match flashes exclude first poll and pre-opening events. Map invalidated for match, split, rename, compiler, reopen, not_c, reimport, analysis, readable events; cut after first poll forces map refresh. Otherwise apply claims and refresh list as necessary. Inspector is refreshed on related attempt/event, otherwise badge updated (project.js:128–175).
- One live request per generation at a time; responses checked against generation immediately after await. Slow poll from old generation does not block new generation. Stats and map use slug guards instead. First poll allowed while hidden, later live poll skipped; stats skip hidden and non-relevant tabs.
- Map and inspector requests are also triggered by mutations, not only live poll. The sidebar project progress is patched from current overview before the next list poll (project.js:314–334).

## 3. Map and list transport

routes/state.py:92–105,350–438:

- /api/projects without since returns array; with since returns {sig,projects} or {sig,same:true}. Signature is first 16 hex characters of SHA-1 over sorted-key JSON of the list. Sidebar also accepts legacy array. Unchanged response avoids redraw.
- /api/map with since can return same or cached full result for matching current signature. Without since is forced refresh, bypassing cached answer because renames, splits and live-feed gaps are not fully represented by signature. Cache keyed by slug; server rechecks signature under anyio lock before rebuilding. Rows are arrays with dynamic keys; no fixed column positions.
- Responses greater than 4,096 bytes may be gzipped when supported; map full response can reuse compressed bytes. /api/mapcolumns returns vram,cc,ccx separately. Existing compiler metadata carried across map refresh by vram until new columns arrive.
- Client builds name index and row indices, updates lastMapFetch even on same response, redraws list/progress/overview only for new map. applyClaims preserves matched/asm; applyAttempts updates attempts, last_checked, last_improved and best where appropriate. Dirty cells and moving overlays limit canvas redraw (project.js:96–175; map.js:55–120,147–215).

## 4. Global event stream

routes/state.py:248–260 and engine/gui.py:19–28,359–373 define a different feed from project live:

- First /api/events without after returns current highest event ID and empty events. Historical events are not fresh news.
- Subsequent after cursor queries return notable events across all projects, oldest first, up to 200. Capture maximum ID before read; when limit reached return last returned ID rather than skipping remainder. Otherwise advance to captured maximum.
- recent=1 returns latest notable events (newest first) filtered by saved notes_cleared_to. This is separate history read.
- sidebar.js:146–289: N.polling protects against overlapping event requests; failed poll leaves next tick to retry. History map keyed by ID, capped at 300 events; group bursts by project and event kind within 30 seconds; live notifications are grouped and expire. Opening history resets unread and reads history once; clearing sends persisted cursor to settings.
- Project live poll does not emit general notifications. Separate cursor and initial behavior prevent old project events from becoming new notifications on navigation.

## 5. Jobs and long operations

- Backend support.py:93–166: Jobs.start creates an ID, running state, log, nullable result/error/progress and cancel event; background daemon thread executes function and records done/error/cancelled. Cancel sets event only for existing running job under lock. Cancellation is cooperative; response acknowledges request, not completion. Error snapshot can carry trace.
- routes/state.py:455–467: GET /api/job?id returns current snapshot or 404; POST /api/job/cancel returns {cancelled}. Backend job remains independent of frontend follower.
- base.js:144–158: sequential GET, update cumulative log and callback, return done result or throw with terminal job attached, then wait 500 ms. active checked before and after request. A false guard returns without sending cancel; transport errors propagate, no generic automatic retry.
- Restore (home.js:619–739) retains draft and job across dialog closure, single follower, pending cancellation before ID, explicit cancel, recovery/reopen and navigation after success.
- Deep Permuter (deep-permuter.js:79–145) snapshots keyed by slug/function, followers deduplicated by ID, active-view render guards; reconnect retrieves active and last jobs. Stop intent survives running updates; terminal success refreshes inspector/map if current.
- Compiler comparison (steering.js:940–1150) can reconnect from saved results and job ID; progress is counts rather than entire result table; result drawer reads separately when completed count changes. Stop remains enabled during run; explicit cancel. Default-profile test (729–768) uses dialog-specific active guard, so closing stops following without automatically cancelling. Other profile jobs use project/profile identity (692–715).
- Import, installation, fork/check, export, scope/reimport and related actions use generic follower and action-specific completion refreshes. Some jobs remain followed after view closes; others use active guard. These are distinct existing behaviors, not a universal reconnect guarantee.

## 6. Other coordination and shutdown

- Collaboration host fetches /api/collab, refreshes periodically while Team dialog open, skips active input to preserve typing. No explicit in-flight guard in that interval. Guest renders room state from project snapshot. Project leave clears timer (project.js:497–522; base.js:350–355).
- Compiler answer polls summaries while checking, merges previous full function lists by part/profile identity; when summary reports checking finished, requests full answer. Manual check schedules next read. Timer cleared before initiating next read (steering.js:663–679,886–906).
- Manual MCP requests use monotonically increasing counters to reject stale project-list and info reads (pages.js:436–502).
- Update watcher in Python is independent from frontend: first check after 20 seconds, then 300 seconds; respects settings/environment and may apply automatically if no starting/working helper and update is eligible (routes/life.py:19–65). Frontend periodic status check and explicit refresh are separate. During update, pages.js:372–406 reads /api/update and /health with no-store, reloads on changed version/build; aborts with error after more than 180 consecutive failed status reads, not a fixed wall-clock timeout.
- showStopped clears existing timeout/interval IDs globally and adds stopped overlay without removing underlying page (pages.js:423–427). It does not explicitly abort in-flight HTTP calls.
- Native hash changes, pywebviewready, theme/media and resize events drive route/theme/layout effects (base.js; map.js). These do not replace backend polling.

## 7. Observed concurrency limitations

| Observation | Evidence | Possible consequence (not reproduced) |
| --- | --- | --- |
| Generation guard for live vs slug-only for map/stats/columns | project.js:96–188; map.js:55–69 | Late response after reopening same slug may be accepted |
| Single fnBusy flag; detail checks function name; diff guard checks detail name but not variant | function.js:65–146,299–310 | Rapid navigation or switching best/latest can leave stale or delayed detail |
| Host team interval has no explicit single-flight check | project.js:515–520 | Slow requests may overlap; dialog-open guard not request identity |
| Costs and knowledge throttle at request start without post-await slug guard in examined path | agents.js:90–108; steering.js:170–195 | Old project response may render into current view |
| Live feed selects newest capped rows; cut only tracks attempts | engine/gui.py:331–357; project.js:137–166 | Intermediate project events can be omitted during backlog; map fallback is not event replay |
| Cursors advance before all rendering/refresh work finishes; live catches failures | project.js:128–175 | Failure mid-processing may not replay already advanced deltas |
| Generic follower has no transport retry or global deduplication | base.js:144–158 | Transient failure may stop follower while backend job continues; specialized paths differ |
| Timer cleanup does not cancel in-flight calls | base.js:350–355; pages.js:423–427 | Already-started asynchronous work may complete after leaving/stopping |

These are code-observed mechanisms or potential failure cases. Runtime frequency and impact are unverified. No fixes or design proposals in this report.

## 8. Regression evidence and limits

- tests/gui_polls.js:90–126 simulates slow project A poll returning after project B opens, old events, and cross-project notification bursts. tests/test_gui.py:171–186 asserts no old-match toasts, two grouped notification lines and unread count.
- tests/test_gui.py:83–92 invokes gui_map.js for incremental canvas updates, avoidance of piling up polls and minimized-window behavior.
- tests/gui_polls.js:518–548 and tests/test_gui.py:151–157 verify starting disables duplicate start, running comparison enables Stop, and cancellation is sent once.
- Prior audit inspection of gui_restore.js, gui_deep_permuter.js and gui_function.js provides related draft, cancellation, progress and inspector evidence; see STATE.md. Tests are not executed in this audit.
- No end-to-end network timing measurements, exhaustive request interleaving analysis, or internal backend-to-backend collaboration protocol review. This is a static frontend synchronization inventory with targeted backend contract verification.
