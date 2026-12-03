# Project — Overview

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:217–285; js/project.js:395 onward; js/map.js; js/agents.js:1–35; js/function.js (renderProgress); js/steering.js (renderAutopilot).

## Map panel

| Anchor | Contents / interaction |
| --- | --- |
| mapTitle, mapHint | ROM map in ROM order; Function map grouped by source file for forks |
| mapView | Conditional Progress / Compiler radio selector; progress fallback when compiler data unavailable |
| mapLegend | Eight progress states: to do, tried, close (score gradient), working, matched, polished, set aside, not C |
| mapCompilerNote | Compiler legend with counts and explanatory note; rings for functions inferred to use another compiler |
| recheckBtn, recheckTip | Check again; explanation of reanalysis preserving matches; disabled/Checking… while running |
| mapWrap, map, tip | Canvas layout, hit testing, hover tooltip with name, address/file, instruction count, status and compiler data; click opens function inspector; Functions view offers keyboard alternative |
| now | Active function claim cards, excluding autopilot; name and optional source unit, agent, score sparkline, instruction and attempt counts, percentage or reading duration; click opens inspector |

Canvas responds to resize/theme, active-function animation, claim/attempt updates and full refresh. Preserve compiler mode and progress legends, tooltip dismissal on mouse leave and conditional availability.

## KPI panels

| Panel | Anchors | Fields |
| --- | --- | --- |
| Matched code | pct, progress, pctSub | Matched percentage, byte totals, linked code where available, recent matches, cumulative matched-code SVG step graph (empty with insufficient history) |
| Functions | fnCount, fnStack, fnSub | Matched/total C functions; stacked matched/working/tried/set-aside/open counts; remaining, tried, in progress, set aside, readable and excluded library counts when applicable |
| Pace | paceNum, paceBars, paceSub | Last-hour matches and compiles; hourly bars for 24 hours with tooltips; ETA only when last three hours each have matches and work remains |
| Agents | agNum, agSub, spendSub | Local and external working agents; first four names plus overflow count; none-working message; spend, cost per match and budget where available |

## Status row

- nextStep: every function matches -> Export; project build failure -> explanatory block; fork not measured -> Measure now with job feedback; otherwise start agents recommendation when eligible/no active agents; hidden when irrelevant.
- compilerLine: conditional default compiler and number of parts with another compiler.
- autopilot: queued, matching twins, trying machine drafts, completed/previous runs, available or hidden. apTitle/apSub describe free matches, tried/total, near matches, twins and applicable permuter information; apBar shown for applicable running phase; apBtn Stop / Run again / Run autopilot. Preserve phase-specific messages and progress.

## Bottom panels

Recent matches (recentMatches): function links, matched-by, relative time, empty state; All matched routes to Functions with matched filter. Who matched what (board): up to eight agent contributions from stats, empty state; Agents link opens Agents tab.

Related parity: PRJ-06–23, PRJ-25–27, AGT-03–05, SYN-02–07. Related [FUNCTION_INSPECTOR](FUNCTION_INSPECTOR.md), [EXPORT_PROJECT](EXPORT_PROJECT.md), [PROJECT_AGENTS](PROJECT_AGENTS.md).
