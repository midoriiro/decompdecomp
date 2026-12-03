# Project — Overview

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:217–285; js/project.js (renderStats, renderOverview, renderAgentsKpi, renderCompilerLine, renderNext, poll, refreshMap); js/map.js; js/agents.js (renderNow); js/function.js (renderProgress); js/steering.js (renderAutopilot and recheck).

## 1. Layout

Shared header documented in [PROJECT](PROJECT.md). Overview order: map panel (including current claims), four KPI cards, conditional status row (next step, compiler, autopilot), then Recent matches and Who matched what. No new standalone interface proposed.

## 2. Function map

| Anchor | Contents / interaction |
| --- | --- |
| mapTitle, mapHint | ROM map, ROM order; fork Function map grouped by source file; click guidance |
| mapView | Progress / Compiler radio selector only if any function has cc; fallback Progress when no compiler data |
| mapLegend | to do, tried, close (score gradient), working, matched, polished, set aside, not C; explanatory tooltips for close/polished/excluded states |
| mapCompilerNote | Compiler legend counts sorted by frequency; inferred mismatch ring count or agreement message; The compiler answer link to Settings |
| recheckBtn, recheckTip | Check again; reanalysis explanation (missed functions, join pieces, set aside non-C, preserve matches, automatically recheck when helpers start after update); disabled/Checking… while running |
| mapWrap, map, tip | Canvas, per-cell hit test excludes gaps, hover tooltip and click opens inspector; keyboard alternative is Functions tab |

Progress mode: matched/polished distinct; asm red with opacity .45 for set aside and 1 for not C; attempted with best score interpolates tried to match-hi using match fraction cubed; no best uses open color. Working cells pulse separately, including compiler mode. Compiler mode uses cc if present, falls back to progress colors without cc; eight palette slots, most frequent compiler gets first grey, later colors cycle excluding grey. ccx adds dark/ink ring in compiler mode. Colors come from theme CSS tokens.

Rendering layers: base canvas caches stable cells; dirty-cell updates and full rebuild on layout/theme/map changes; moving working cells redrawn separately at about 30 FPS. Fresh match event after project opening (not initial poll) flashes expanding green ring for 1600ms. Selected function gets outline drawn last. Active working cells override compiler colors/rings. Animation stops when no live/flash state remains.

Layout: available width max(200, wrapper width minus 32); square size floor(sqrt(width * 300 / max(1, count))) clamped 5–26 px; gap 3px at size >=12 else 2px; rows/columns responsive; device pixel ratio for backing canvas, 120ms resize debounce. Hidden map laid out when tab becomes visible. Theme color refresh. Preserve behavior/performance without requiring identical implementation.

Tooltip: function name, hex address or source unit for fork, instruction count; matched/by whom, set aside/not C, agent working, best percentage or compile count/no-best/not-started; inferred compiler and mismatch note when present (even in progress mode). Positioned near pointer with horizontal adjustment; hidden on gap or mouseleave. Click opens [FUNCTION_INSPECTOR](../function-inspector/FUNCTION_INSPECTOR.md).

Compiler columns fetched separately for non-fork maps after initial map; match by address, retain previous compiler colors during full map refresh, redraw compiler mode when returned. Ignore stale project data. Incremental claims/attempts and fresh map events refresh relevant cells; periodic full map signature check.

## 3. Current claims

now container directly beneath map, no independent panel heading. Excludes autopilot claims; empty when none. Each focusable clickable card: function name, optional source unit, agent label/color for collaboration, instruction count, attempts, score-derived percentage when best_score exists, otherwise reading (or reading · N min for elapsed whole minutes >= 1 since claimed_at), even if attempts is nonzero and none has produced a best score, raw difference score sparkline (lower score is better). js/agents.js:3–13 filters out null-score attempts (failed compiles); empty SVG if none. X positions are evenly spaced over valid attempts, Y scales raw scores by max(score, 1); line and final dot use work color, match color only when final valid score is zero. Preserve graph and status variants, not a graph of percentage itself. Click / keyboard activation opens inspector. See [PROJECT_AGENTS](PROJECT_AGENTS.md).

## 4. KPI cards

### Matched code
pct, progress, pctSub. Byte-based percent, matched bytes / code bytes when byte total exists, linked percentage for measured fork, matched today (rolling 24h, only nonzero). Cumulative SVG step graph from dated matched functions; undated matches form initial baseline; time from earliest dated match to now/latest+1; vertical scale uses already matched volume, not total game size. Empty when total bytes zero or fewer than two dated matches. Header uses same percent and denominator excluding set-aside bytes; see [PROJECT](PROJECT.md).

### Functions
fnCount = matched / cFunctions. fnStack segments in order matched, working, tried, asm, open; nonzero only, width relative to full map size, tooltip count and category (open labelled to do). Distinct from eight-state map legend. fnSub = remaining C functions; optional tried, in progress, set aside (no C makes them), readable (renamed/typed/commented still matching), left out library count with Settings guidance.

### Pace
paceNum = latest hourly match bucket. paceBars = 24 SVG bars, zero bars minimal height, positive bars min 3px scaled to maximum; title N matched this hour / N h ago. paceSub = matched in last hour, compile count; ETA only when each of last three buckets positive and remaining >0, calculated remaining / average of three buckets. No estimate during startup/irregular activity.

### Agents
agNum = local starting/working/waiting plus unique outside claim owners excluding own agents and internal workers (see [PROJECT](PROJECT.md)). agSub first four names plus +N overflow, or none working right now. spendSub precedence: if reported dollars nonzero, spent amount, cost per helper match when nonzero, optional budget; else if tokens nonzero, rounded thousands of tokens used (no budget appended); else budget alone if configured; otherwise empty.

## 5. Next step (nextStep)

Priority order:
1. Every function matches (functions >0 and matched >= functions): explanation and Export action (nextExport).
2. Build problem: This project doesn't build on this computer; reason, retry setup did not fix, agents won't start; no button.
3. Ready fork with zero functions: Not measured yet, objdiff explanation, Measure now (nextMeasure), nextMeasureLog, disabled/busy state, success toast and map refresh, error log.
4. Hide if agents working, compiler unavailable, or application state missing.
5. Next: start your agents; checklist Game analysed or Project set up with function count; optional Autopilot waiting/trying machine drafts or completed free matches; Agents and Export pending circles. Choose your agents (nextGo) opens same header launcher, not separate launch form.

## 6. Compiler line (compilerLine)

Hidden when ov.compilers empty. Built with default compiler; optional number of parts using another compiler. Count compiler suggestions with toolchain, show N change(s) waiting for you when nonzero. Details link becomes Look at it if waiting; both navigate project Settings. Separate from compilerNotice below header.

## 7. Autopilot (autopilot, apTitle, apSub, apBar, apBtn)

Three sources: ov.autopilot (machine drafts/twins), ov.twins (identical copies), ov.permuter (automatic near-miss rewriting, distinct from per-function Deep Permuter). Can run if non-fork or ready fork and remaining C functions >0. Hidden only when no ap/twins/permuter and cannot run.

| Condition | Title / details | Button / progress |
| --- | --- | --- |
| Running, queued | Autopilot: waiting for its turn; other projects running, agents may work meanwhile | Stop; no bar |
| Running, twins phase | Autopilot: matching code the game has more than once (twins of matched functions); names swapped, judge decides | Stop; no bar |
| Running, other phase | Autopilot: trying each function's machine draft · N matched for free; tried/total, optional 90%+ near matches and identical copies, agents alongside | Stop; tried/total bar |
| Existing ap or twins, twins running | Matching identical code: N so far | Run again; no bar |
| Existing ap or twins, total >0 | Autopilot matched N function(s) for free | Run again; no bar |
| Existing ap or twins, total zero | Autopilot found no free matches this time | Run again; no bar |
| No ap/twins, visible | Free matches first; community fork explains identical copies only, other projects also machine draft m2c; no agent time | Run autopilot; no bar |

Completed/standalone twins details: identical-code count, assembly copies set aside, machine drafts tried and near matches where present. Encourage rerun after agent names/types improve drafts unless ap.no_drafts. Permuter suffix when tried nonzero or running: is rewriting near misses (optional current function) / rewrote near misses, tried and matched counts. Running class when ap or twins running; bar only during ap running excluding queued/twins. Button disabled during POST /api/autopilot, action stop only when ap running else start; rerender result, error toast, reenable. Preserve current distinctions (including standalone twins Run again), no new functionality proposed.

## 8. Results panels

Recent matches: recentMatches, up to 8 entries, matched status and matched_at required, descending date; check mark, function link, matched_by or empty, relative time. No matches yet empty message; All matched navigates Functions with matched filter and resets row limit. Link opens inspector.

Who matched what: board, up to 8 contributors in backend stats order, agent name, matched count only if nonzero, compile count; includes agents, autopilot and user. Empty: Nobody yet. Matches by agents, the autopilot and you show up here. Agents link navigates Agents tab. Do not invent client-side ranking.

Related parity: PRJ-06–23, PRJ-25–27, PRJ-32–39, AGT-03–05, SYN-02–07. Related [FUNCTION_INSPECTOR](../function-inspector/FUNCTION_INSPECTOR.md), [EXPORT_PROJECT](../project-management/EXPORT_PROJECT.md), [PROJECT_AGENTS](PROJECT_AGENTS.md), [PROJECT_SETTINGS](PROJECT_SETTINGS.md).

Additional parity: PRJ-40–41, PRJ-42.
