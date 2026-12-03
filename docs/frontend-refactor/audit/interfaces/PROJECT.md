# Project shell

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:175–216; js/project.js:1–95, 190–395; js/base.js (routing); js/steering.js (actions).

## Header and navigation

| Element | Anchor | Contents / behavior |
| --- | --- | --- |
| Identification badges | phChips | Platform, beta badge when applicable, game code, region for non-fork, fork origin (scratch/layout or public decomp), compiler with flags tooltip for non-fork |
| Title | phTitle, phRename | Project name and rename dialog |
| Working agents | phWorking, phWorkingText | Conditional local and external active-agent count; opens Agents tab |
| Room | phRoom | Host online member count or guest state; opens collaboration dialog |
| Share | phTogether | Decompile together when not already shared and ready |
| Export | phExport | Source/export dialog; hidden for unready fork |
| Launcher | phStart, phStartText, launchPop, launchPopBody | Start agents or Add agents when local sessions running; hidden for unready fork |
| Folder | phFolder | Open local project folder, including message/error feedback |
| Progress | phBar, phPct, phSub | Matched code percentage, matched/total C functions, readable count if nonzero, linked code percentage where measured, compile count, recent matches; setup message for unready fork |
| Tabs | ptabs | Overview, Functions (fnTabCount), Agents (agTabCount), Settings; active state and aria-current |

## Project variants and notices

- Open project initializes project-local state, resets function search/filter/page and activity, fetches overview; failed fetch produces error toast and returns home. Stale project responses discarded. Unknown tab falls back to Overview.
- Ready project displays normal tabs. Unready fork hides tabs and relevant actions, shows [FORK_SETUP](FORK_SETUP.md). Missing folder hides tabs, setup and start/export/share; shows error in compilerNotice and Remove project action ([REMOVE_MISSING_PROJECT](REMOVE_MISSING_PROJECT.md)).
- compilerNotice may show uncovered fork functions with Give them source files, job log, busy/disabled state, success count and map refresh; unknown compiler with Settings guidance; unsupported compiler with reason or fallback guidance; missing current or additional platform compilers with Install now / Install… / Install all… and proprietary consent explanation. Notice hidden when not applicable; working notice retained during job.
- Room pill: hosting with online count; guest waiting, out, syncing, connected (member name), offline. Cover for guest waiting/out/syncing, spinner except out, received/total progress when known, retry/error message. Refresh map when cover lifts. See [ROOM_COVER](ROOM_COVER.md) and [COLLABORATION](COLLABORATION.md).
- Project live poll 1s, statistics 8s, full-map refresh 20s; stop on project exit, generation guards. Same project tab change reuses state. Cross-tab links can select function filters.

## Related reports

[PROJECT_OVERVIEW](PROJECT_OVERVIEW.md), [PROJECT_FUNCTIONS](PROJECT_FUNCTIONS.md), [PROJECT_AGENTS](PROJECT_AGENTS.md), [PROJECT_SETTINGS](PROJECT_SETTINGS.md), [AGENT_LAUNCHER](AGENT_LAUNCHER.md), [RENAME_PROJECT](RENAME_PROJECT.md), [EXPORT_PROJECT](EXPORT_PROJECT.md), [INSTALL_TOOLCHAIN](INSTALL_TOOLCHAIN.md). Related parity: PRJ-01–06, PRJ-09, PRJ-13, PRJ-24, FRK-15, COL, SYN. 
