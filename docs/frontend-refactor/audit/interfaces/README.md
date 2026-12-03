# Existing frontend interface audit

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths below are relative to `src/decompnet/app/static/`.

Status: **9/9 sections reviewed**. All sections statically reviewed; reverse coverage and regression-test review corrections integrated (65 interface reports). Runtime verification remains pending.

Interfaces are reviewed one section at a time. Individual interface files contain interface documentation only; review progress and checklists belong in this index, FEATURES.md and ROADMAP.md, not individual reports. The nine subdirectories correspond to the nine reviewed sections. This split is documentation organization, not a proposed React component hierarchy. Read [FILES.md](../FILES.md), [FEATURES.md](../FEATURES.md) and [ROADMAP.md](../../ROADMAP.md) before review. Refine or split files if more interfaces are found. The static interface inventory is complete; runtime verification remains pending.

## Section review checklist

- [x] **Navigation and main pages** — static review accepted
  - [SHELL.md](navigation/SHELL.md)
  - [HOME.md](navigation/HOME.md)
  - [PUBLIC_DECOMPS.md](navigation/PUBLIC_DECOMPS.md)
- [x] **Project** — static review accepted; header and Overview second pass integrated
  - [PROJECT.md](project/PROJECT.md)
  - [PROJECT_OVERVIEW.md](project/PROJECT_OVERVIEW.md)
  - [PROJECT_FUNCTIONS.md](project/PROJECT_FUNCTIONS.md)
  - [PROJECT_AGENTS.md](project/PROJECT_AGENTS.md)
  - [PROJECT_SETTINGS.md](project/PROJECT_SETTINGS.md)
- [x] **Function inspector** — static review accepted
  - [FUNCTION_INSPECTOR.md](function-inspector/FUNCTION_INSPECTOR.md)
  - [FUNCTION_DIFF.md](function-inspector/FUNCTION_DIFF.md)
  - [FUNCTION_EDIT.md](function-inspector/FUNCTION_EDIT.md)
  - [FUNCTION_DEEP_PERMUTER.md](function-inspector/FUNCTION_DEEP_PERMUTER.md)
  - [FUNCTION_HISTORY.md](function-inspector/FUNCTION_HISTORY.md)
  - [FUNCTION_SET_ASIDE.md](function-inspector/FUNCTION_SET_ASIDE.md)
- [x] **Agents and models** — static review accepted
  - [AGENT_LAUNCHER.md](agents-and-models/AGENT_LAUNCHER.md)
  - [AGENTS_MODELS.md](agents-and-models/AGENTS_MODELS.md)
  - [AGENT_ACCOUNT.md](agents-and-models/AGENT_ACCOUNT.md)
  - [AGENT_PROMPTS.md](agents-and-models/AGENT_PROMPTS.md)
  - [AGENT_TOOLS.md](agents-and-models/AGENT_TOOLS.md)
  - [API_ENDPOINTS.md](agents-and-models/API_ENDPOINTS.md)
  - [MANUAL_MCP.md](agents-and-models/MANUAL_MCP.md)
  - [GLOBAL_PROMPTS.md](agents-and-models/GLOBAL_PROMPTS.md)
  - [GLOBAL_AGENT_TOOLS.md](agents-and-models/GLOBAL_AGENT_TOOLS.md)
- [x] **Global settings** — static review accepted
  - [COMPILERS_TOOLS.md](global-settings/COMPILERS_TOOLS.md)
  - [SETTINGS.md](global-settings/SETTINGS.md)
  - [LOCAL_TOOLCHAIN.md](global-settings/LOCAL_TOOLCHAIN.md)
- [x] **Project management** — static review accepted
  - [IMPORT_PATH.md](project-management/IMPORT_PATH.md)
  - [RESTORE.md](project-management/RESTORE.md)
  - [REMOVE_MISSING_PROJECT.md](project-management/REMOVE_MISSING_PROJECT.md)
  - [RENAME_PROJECT.md](project-management/RENAME_PROJECT.md)
  - [REMOVE_PROJECT.md](project-management/REMOVE_PROJECT.md)
  - [EXPORT_PROJECT.md](project-management/EXPORT_PROJECT.md)
  - [REIMPORT_PROJECT.md](project-management/REIMPORT_PROJECT.md)
  - [SAVE_PROJECT.md](project-management/SAVE_PROJECT.md)
- [x] **Collaboration and forks** — static review accepted
  - [COLLABORATION.md](collaboration-and-forks/COLLABORATION.md)
  - [JOIN_ROOM.md](collaboration-and-forks/JOIN_ROOM.md)
  - [RECONNECT_ROOM.md](collaboration-and-forks/RECONNECT_ROOM.md)
  - [FORK_DIALOG.md](collaboration-and-forks/FORK_DIALOG.md)
  - [FORK_SETUP.md](collaboration-and-forks/FORK_SETUP.md)
  - [ROOM_COVER.md](collaboration-and-forks/ROOM_COVER.md)
  - [COLLABORATION_GUEST.md](collaboration-and-forks/COLLABORATION_GUEST.md)
  - [FORK_MANUAL_SETUP.md](collaboration-and-forks/FORK_MANUAL_SETUP.md)
  - [ROOM_INVITE_LANDING.md](collaboration-and-forks/ROOM_INVITE_LANDING.md)
- [x] **Compilers** — static review accepted
  - [COMPILER_PROFILE_TEST.md](compilers/COMPILER_PROFILE_TEST.md)
  - [COMPILER_RESULTS.md](compilers/COMPILER_RESULTS.md)
  - [INSTALL_TOOLCHAIN.md](compilers/INSTALL_TOOLCHAIN.md)
  - [LINUX_RUNNER.md](compilers/LINUX_RUNNER.md)
  - [COMPILER_COMPARISON.md](compilers/COMPILER_COMPARISON.md)
  - [COMPILER_PROFILE_COMPARE.md](compilers/COMPILER_PROFILE_COMPARE.md)
- [x] **Application and cross-cutting interfaces** — static review accepted
  - [UPDATE_AVAILABLE.md](application/UPDATE_AVAILABLE.md)
  - [SWITCH_SOURCE.md](application/SWITCH_SOURCE.md)
  - [UPDATING.md](application/UPDATING.md)
  - [CLOSE_APPLICATION.md](application/CLOSE_APPLICATION.md)
  - [NOTIFICATIONS.md](application/NOTIFICATIONS.md)
  - [SHARED_DIALOG.md](application/SHARED_DIALOG.md)
  - [APPLICATION_STOPPED.md](application/APPLICATION_STOPPED.md)
  - [TOASTS.md](application/TOASTS.md)
  - [JOB_PROGRESS.md](application/JOB_PROGRESS.md)
  - [BUG_REPORT.md](application/BUG_REPORT.md)
  - [NATIVE_WINDOW.md](application/NATIVE_WINDOW.md)
  - [TRAY_MENU.md](application/TRAY_MENU.md)
  - [NATIVE_DIALOGS.md](application/NATIVE_DIALOGS.md)
  - [STARTUP_ERRORS.md](application/STARTUP_ERRORS.md)
  - [BROWSER_PAIRING.md](application/BROWSER_PAIRING.md)
  - [LEGACY_BROWSER_PAGES.md](application/LEGACY_BROWSER_PAGES.md)

Native interfaces and server-rendered browser compatibility/pairing and room invitation pages are documented as retained integration boundaries, not part of the React rewrite. Packaging and runtime verification remain separate audit tasks.
