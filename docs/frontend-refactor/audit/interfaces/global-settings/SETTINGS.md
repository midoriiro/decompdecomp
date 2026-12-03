# Global Settings

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:516–530; js/pages.js:253–308, 313–433; js/base.js:216–253; app.css (cols, stack-col).

## Layout

Settings / How decompdecomp works for you. Two-column responsive layout: Agents left; This computer, ROM library and About stacked right. Global settings, not project-specific settings.

## Agents (setAgents)

| Control | Anchor | Values / persistence |
| --- | --- | --- |
| Functions per agent session | perSession | Numeric min 1 max 20; st.settings.per_session; default for launcher, context explanation |
| Budget | budgetSet | Numeric min 0 step .5 USD; 0 means no limit; project agent spend as reported, not subscription allowance |
| Autopilot after each import | autopilotSet | Checked unless explicitly false; machine drafts/free matches explanation |

Save each on change through POST /api/settings, no common Save button. Success toast (Saved. / Budget saved.), error toast; updates S.st.settings. HTML constraints are not a substitute for backend validation (API audit pending).

## This computer (setComputer)

Appearance themeSeg: System, Light, Dark. Persist explicit theme in localStorage; System removes override and follows system preference, with optional system-theme URL light/dark supplied by WSLg launcher; invalid saved choice falls back to System. Apply theme and update sidebar button accessible title (cycles System/Light/Dark). Map colors refresh as applicable. Projects live in displays st.home via copyable command box, read-only path, no change-folder control.

## ROM library

romLibrary path input, placeholder /Volumes/Data/ROMs; romLibraryPick opens native folder picker (title ROM library folder); selecting path fills field only, cancel leaves unchanged, error toast. romLibrarySave trims and saves via API; empty disables. Explanation: imported projects recursively search for expected SHA-1, normalize N64 byte order, local files, extract archives first.

## About (setAbout)

Version and host platform, AGPL-3.0, local/no account/no telemetry-to-project statement, attribution to Sam Wolfs/decomp.wtf through 0.10.6. Source links currently point to upstream n-delic/decompdecomp (not this fork); document existing behavior, do not change links during audit.

Development copy: Updates text, no update controls, git pull guidance. Installed copy:
- Update source label releases on GitHub or branch @ first seven commit chars (unknown fallback).
- upText: Checking…, error, New: version or branch @ short commit (+ version if changed), Not looking for updates., Up to date. upCheck Check now forces refresh even when periodic checks disabled. upGo2 Update now inserted when available and absent, opens update offer; existing handler does not explicitly remove it on subsequent nonavailable result.
- checkUpdateSet Look for updates, autoUpdateSet Install updates by itself when no helper working; save individually, contextual toasts. Check asks only GitHub current version/commit; restart and carry-on explanation.
- srcBranch input prefilled for branch channel, placeholder its name on GitHub; srcBranchGo Switch to it; srcRelease Back to releases only on branch; branch risk/reporting guidance. Empty branch rejected with toast; opens [SWITCH_SOURCE](../application/SWITCH_SOURCE.md).
- Periodic frontend update check after 4s and every 10min; development copies skip; available indicator in sidebar; offer when available and not deferred and dialogs/drawer closed (even if automatic installation is unavailable; button disabled in offer); deferral by version/commit. See [UPDATE_AVAILABLE](../application/UPDATE_AVAILABLE.md), [UPDATING](../application/UPDATING.md), [CLOSE_APPLICATION](../application/CLOSE_APPLICATION.md).

Parity: SET-01–25, NAV-08–09, NAV-18. Backend persistence/validation, update service semantics and runtime verification deferred.

Windows native caption follows computed page theme via pywebview set_theme on readiness, data-theme change and system preference change; see [NATIVE_WINDOW](../application/NATIVE_WINDOW.md). Additional parity: NAV-33.

Automatic installation checks starting and working helpers, not waiting helpers, in the backend watcher (first after 20s, then every 5 minutes). Frontend polling remains every 10 minutes after the first 4s check. See [UPDATE_AVAILABLE](../application/UPDATE_AVAILABLE.md). Additional parity: SET-31.
