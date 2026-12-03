# Project shell

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:175–216; js/project.js:1–95, 190–395; js/base.js (routing, openFolder); js/steering.js:151 onward; js/function.js (renderProgress); js/agents.js (launcher); app.css:255–296, 595–597, 771–779, 805, 928–934.

## 1. Header structure and identity

Shared by all four project tabs. The sticky phead contains ph-row (identity at left, actions at right), ph-progress, then ptabs. The notice, fork setup and room cover follow outside the header.

| Anchor | Contents / condition |
| --- | --- |
| phChips | Platform name or ?; platform label uppercase; beta chip only for beta platform, with explanatory tooltip |
| phChips | ROM game code if present, monospace |
| phChips | Non-fork region if present; fork instead public decomp or from scratch · layout (fallback decomp) |
| phChips | Compiler name if available; non-fork flags joined in tooltip; fork compiler_name formatted through cwName; no interactive compiler chip |
| phTitle | Project title with highlighted background matching current visual identity |
| phRename | Pencil icon next to title, accessible name Rename this project, tooltip Rename; opacity increases on hover/focus |

Rename opens native app HTML drawer Rename this project, Name prefilled and selected, maxlength 80, Rename/Cancel, explanation that folder/history stay unchanged. See [RENAME_PROJECT](../project-management/RENAME_PROJECT.md).

## 2. Actions in DOM order

| Anchor | Control / behavior |
| --- | --- |
| phWorking, phWorkingText | Colored pill and active dot; N agent(s) working; hidden for zero; opens Agents tab; tooltip See what your agents do |
| phRoom | Collaboration pill when room exists; dot and text by state; opens team drawer; tooltip Who's in the room, the invite link |
| phTogether | Decompile together with people icon; shown only when no room and project ready; opens same team drawer; ownership/computer tooltip |
| phExport | Export with download icon; opens source/export drawer; tooltip about source for ports/mods |
| phStart, phStartText | Primary play button; Start agents or Add agents according to local live sessions; toggles launchPop with aria-haspopup, aria-expanded, aria-controls |
| launchPop, launchPopBody | Agent launcher dialog popover; see [AGENT_LAUNCHER](../agents-and-models/AGENT_LAUNCHER.md) |
| phFolder | Icon-only folder action, accessible name and tooltip Open the project folder; POST /api/open; native file manager or message feedback (e.g. Docker), error toast |

Agent count: local sessions in starting/working/waiting plus unique outside claim owners not already represented by local sessions; exclude internal APP_WORKERS after removing @ prefix. Add agents depends only on local running session count, not total workingAgents().n. Thus two outside agents and no local sessions produce 2 agents working + Start agents. Ended sessions excluded. Export/start/share hidden for unready fork or missing folder; folder/rename remain in header.

## 3. Progress and counters

- phBar width = codePct(ov), phPct formatted pctNum, label % of code. Byte-based progress differs from function count. Shared helpers in js/base.js:49–57: codeBytes = max(0, (bytes || 0) - (set_aside_bytes || 0)); codePct = 100 * (matched_bytes || 0) / codeBytes, or zero when denominator zero. cFunctions = (functions || 0) - (set_aside || 0). pctNum displays two decimal places below 10%, one otherwise; use the unrounded percentage for meter width. The same helpers drive the sidebar and Overview.
- phSub order: matched / cFunctions(ov) functions; readable count only if nonzero; fork linked percentage only if measures.complete_code_percent exists; compile count (zero allowed); matched today only when S.today nonzero.
- matched today is the count of matched functions whose matched_at exceeds now minus 86400 seconds, not a calendar day. Computed on renderProgress from map data.
- readable tooltip: matched functions renamed, typed and commented by agents, still matching byte for byte. Unready fork replaces detail text with set up the project to start.
- renderStats calls renderHeader; updates matching sidebar project byte/set-aside fields and rerenders sidebar when byte totals change. Keep sidebar and header progress aligned.

## 4. Tabs

ptabs nav labelled This project. Overview, Functions (fnTabCount), Agents (agTabCount), Settings. Functions count is S.map.length (all map entries, not C-only denominator); refreshed on full map fetch. Agents count uses workingAgents().n, blank when zero. Active link class on, aria-current=page, underline, hover/focus styling; href contains project slug and tab. Unknown tab falls back to Overview. Same-project tab changes reuse state. Cross-tab data-goto links can set function filter and reset visible row limit. Tabs hidden for unready fork/missing folder and by covered-project CSS during guest waiting/out/syncing.

## 5. Collaboration variants and cover

| State | Pill text / dot |
| --- | --- |
| Host, online members | Sharing · N online / on |
| Host, none online | Sharing · 0 online / neutral |
| Guest waiting | Waiting to be let in / work |
| Guest out | Not in the room / err, off style |
| Guest syncing | Getting the host's work / work |
| Guest connected | In a room as member / on |
| Guest offline | Room offline / err, off style |

Room pill replaces Decompile together. Cover for guest waiting/out/syncing only; hides tab nav and contents, keeps header. roomCoverTitle, roomCoverText, roomCoverSpin, roomCoverBar: waiting explains requested member and automatic opening; out gives host error/new invite or leave guidance, no spinner; syncing shows error/retry or received/total updates, generic matches/names/notes fallback, progress meter only with known nonzero total. Cover removal refreshes map; room membership signature change retints feed. See [ROOM_COVER](../collaboration-and-forks/ROOM_COVER.md), [COLLABORATION](../collaboration-and-forks/COLLABORATION.md).

## 6. Notices immediately below header

compilerNotice is shared by these mutually exclusive branches, in priority order (missing folder uses separate renderMissingProject path):

| Branch | Message / action |
| --- | --- |
| Missing project directory | Bad notice, missing path/reason, Remove project…; hides tabs/setup/panes/start/export/share; [REMOVE_MISSING_PROJECT](../project-management/REMOVE_MISSING_PROJECT.md) |
| Ready fork with uncovered functions | Count of functions without source, checksum-checked files committed to git; Give them source files |
| Unknown compiler | Bad notice, imported from another tool, pick compiler in Settings; no action button |
| Unsupported compiler | Bad notice with reason or fallback pick another compiler; no action button |
| Additional missing compilers | Install all…; missing count/platform or current compiler name; proprietary names and consent explanation |
| Current compiler absent, proprietary | Install… and ownership/consent explanation |
| Current compiler absent, other | Install now |
| No applicable warning | Hidden for fork without uncovered functions, or installed compiler with no missing alternatives or already matched functions |

Give them source files: button Splitting the game…, disabled during job, startFilesLog, retain notice during work, success count/toast and refreshMap; error log and restore button. Install actions delegate to existing toolchain flows; [INSTALL_TOOLCHAIN](../compilers/INSTALL_TOOLCHAIN.md). Unready fork shows forkSetup rather than ordinary tab panes; [FORK_SETUP](../collaboration-and-forks/FORK_SETUP.md).

## 7. Responsive layout and launcher positioning

app.css: sticky phead top 0, z-index 15, page background/bottom separator. ph-row flex-wrap, title flex basis 320px, actions wrap below title when narrow. Badges wrap, desktop title ellipsis/nowrap, mobile title wraps; rename icon does not shrink. Progress wraps, meter flex basis 340px. Tabs horizontal overflow with hidden scrollbar. Popover absolute right under trigger, width min(560px, viewport minus 32px), max-height viewport minus 140px, scrollable. Mobile sticky global bar height 54px, phead top 54px with adjusted padding; popover fixed left/right 16px, top 120px. Preserve visible actions, keyboard focus and navigation on narrow windows; visual verification deferred.

## 8. Lifecycle

Open project resets project-local state, fetches overview, handles missing directory or fetch error with toast and home navigation. Generation guards reject stale project responses. Ready project initializes tabs, stats, map and polling; project live poll 1s, stats 8s, full-map refresh 20s; stops on exit. Poll updates header and tab counts. No change to backend or polling architecture proposed here.

Related reports: [PROJECT_OVERVIEW](PROJECT_OVERVIEW.md), [PROJECT_FUNCTIONS](PROJECT_FUNCTIONS.md), [PROJECT_AGENTS](PROJECT_AGENTS.md), [PROJECT_SETTINGS](PROJECT_SETTINGS.md), [AGENT_LAUNCHER](../agents-and-models/AGENT_LAUNCHER.md), [RENAME_PROJECT](../project-management/RENAME_PROJECT.md), [EXPORT_PROJECT](../project-management/EXPORT_PROJECT.md), [INSTALL_TOOLCHAIN](../compilers/INSTALL_TOOLCHAIN.md).

Parity: PRJ-41, PRJ-01–06, PRJ-09, PRJ-13, PRJ-24, PRJ-28–31, FRK-15, COL, SYN.
