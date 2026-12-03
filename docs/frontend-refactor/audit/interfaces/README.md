# Existing frontend interface audit

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths below are relative to `src/decompnet/app/static/`.

Status: **9/9 sections reviewed**. All sections statically reviewed; runtime verification remains pending.

Interfaces are reviewed one section at a time. Individual interface files contain interface documentation only; review progress and checklists belong in this index, FEATURES.md and ROADMAP.md, not individual reports. This split is documentation organization, not a proposed React component hierarchy. Read [FILES.md](../FILES.md), [FEATURES.md](../FEATURES.md) and [ROADMAP.md](../../ROADMAP.md) before review. Refine or split files if more interfaces are found. Keep the parent roadmap task unchecked until the interface inventory is reviewed in full.

## Section review checklist

- [x] **Navigation and main pages** — static review accepted
  - [SHELL.md](SHELL.md)
  - [HOME.md](HOME.md)
  - [PUBLIC_DECOMPS.md](PUBLIC_DECOMPS.md)
- [x] **Project** — static review accepted; header and Overview second pass integrated
  - [PROJECT.md](PROJECT.md)
  - [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md)
  - [PROJECT_FUNCTIONS.md](PROJECT_FUNCTIONS.md)
  - [PROJECT_AGENTS.md](PROJECT_AGENTS.md)
  - [PROJECT_SETTINGS.md](PROJECT_SETTINGS.md)
- [x] **Function inspector** — static review accepted
  - [FUNCTION_INSPECTOR.md](FUNCTION_INSPECTOR.md)
  - [FUNCTION_DIFF.md](FUNCTION_DIFF.md)
  - [FUNCTION_EDIT.md](FUNCTION_EDIT.md)
  - [FUNCTION_DEEP_PERMUTER.md](FUNCTION_DEEP_PERMUTER.md)
  - [FUNCTION_HISTORY.md](FUNCTION_HISTORY.md)
  - [FUNCTION_SET_ASIDE.md](FUNCTION_SET_ASIDE.md)
- [x] **Agents and models** — static review accepted
  - [AGENT_LAUNCHER.md](AGENT_LAUNCHER.md)
  - [AGENTS_MODELS.md](AGENTS_MODELS.md)
  - [AGENT_ACCOUNT.md](AGENT_ACCOUNT.md)
  - [AGENT_PROMPTS.md](AGENT_PROMPTS.md)
  - [AGENT_TOOLS.md](AGENT_TOOLS.md)
  - [API_ENDPOINTS.md](API_ENDPOINTS.md)
  - [MANUAL_MCP.md](MANUAL_MCP.md)
  - [GLOBAL_PROMPTS.md](GLOBAL_PROMPTS.md)
  - [GLOBAL_AGENT_TOOLS.md](GLOBAL_AGENT_TOOLS.md)
- [x] **Global settings** — static review accepted
  - [COMPILERS_TOOLS.md](COMPILERS_TOOLS.md)
  - [SETTINGS.md](SETTINGS.md)
  - [LOCAL_TOOLCHAIN.md](LOCAL_TOOLCHAIN.md)
- [x] **Project management** — static review accepted
  - [IMPORT_PATH.md](IMPORT_PATH.md)
  - [RESTORE.md](RESTORE.md)
  - [REMOVE_MISSING_PROJECT.md](REMOVE_MISSING_PROJECT.md)
  - [RENAME_PROJECT.md](RENAME_PROJECT.md)
  - [REMOVE_PROJECT.md](REMOVE_PROJECT.md)
  - [EXPORT_PROJECT.md](EXPORT_PROJECT.md)
  - [REIMPORT_PROJECT.md](REIMPORT_PROJECT.md)
  - [SAVE_PROJECT.md](SAVE_PROJECT.md)
- [x] **Collaboration and forks** — static review accepted
  - [COLLABORATION.md](COLLABORATION.md)
  - [JOIN_ROOM.md](JOIN_ROOM.md)
  - [RECONNECT_ROOM.md](RECONNECT_ROOM.md)
  - [FORK_DIALOG.md](FORK_DIALOG.md)
  - [FORK_SETUP.md](FORK_SETUP.md)
  - [ROOM_COVER.md](ROOM_COVER.md)
  - [COLLABORATION_GUEST.md](COLLABORATION_GUEST.md)
  - [FORK_MANUAL_SETUP.md](FORK_MANUAL_SETUP.md)
- [x] **Compilers** — static review accepted
  - [COMPILER_PROFILE_TEST.md](COMPILER_PROFILE_TEST.md)
  - [COMPILER_RESULTS.md](COMPILER_RESULTS.md)
  - [INSTALL_TOOLCHAIN.md](INSTALL_TOOLCHAIN.md)
  - [LINUX_RUNNER.md](LINUX_RUNNER.md)
  - [COMPILER_COMPARISON.md](COMPILER_COMPARISON.md)
  - [COMPILER_PROFILE_COMPARE.md](COMPILER_PROFILE_COMPARE.md)
- [x] **Application and cross-cutting interfaces** — static review accepted
  - [UPDATE_AVAILABLE.md](UPDATE_AVAILABLE.md)
  - [SWITCH_SOURCE.md](SWITCH_SOURCE.md)
  - [UPDATING.md](UPDATING.md)
  - [CLOSE_APPLICATION.md](CLOSE_APPLICATION.md)
  - [NOTIFICATIONS.md](NOTIFICATIONS.md)
  - [SHARED_DIALOG.md](SHARED_DIALOG.md)
  - [APPLICATION_STOPPED.md](APPLICATION_STOPPED.md)
  - [TOASTS.md](TOASTS.md)
  - [JOB_PROGRESS.md](JOB_PROGRESS.md)
  - [BUG_REPORT.md](BUG_REPORT.md)
