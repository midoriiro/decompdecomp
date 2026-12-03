# Frontend data persistence audit

## Scope and evidence

Inspected revision `ead9d5af4fdc3950a30e45c0e51003825a62ef4b`. All 14 JavaScript files under `src/decompnet/app/static/js/` were scanned for browser storage and persistence-related API accesses. The corresponding Python settings, database schema, helper lifecycle, progress files, restoration and authentication paths were inspected. This is a static inventory of existing behavior, not an architecture proposal. No runtime tests were run. SQL coverage is targeted rather than an exhaustive inventory of all extension tables. Source references refer to the inspected revision.

Related reports: [JavaScript](JAVASCRIPT.md), [API](API.md), [state](STATE.md), [synchronization](SYNC.md).

## 1. Storage boundaries and locations

| Storage | Location | Data |
| --- | --- | --- |
| Browser localStorage | Current browser origin/profile | Appearance, dismissed update, dismissed model advice |
| Global configuration | <home>/.decomp/settings.json | Application settings, endpoints, account references, launcher preferences, manual MCP metadata |
| SQLite | <home>/.decomp/decomp.db | Project records, functions, attempts, claims, notes, agents, statistics and settings |
| Project files | Project root and configured progress folder | Game-derived local files, sources, headers, portable progress |
| Runtime files | <home>/.decomp/server.json, logs and other internal files | Server discovery information, technical diagnostics |
| JavaScript/Python memory | Frontend window or backend process | View state, drafts, caches, live feeds, job execution |

`app/edition.py:28–31`: DECOMP_HOME overrides the default ~/Decomp (~/Decomp-dev for development). `app/cli.py:167–178,220–234`: internal directory, server state file, database and server construction. `app/server.py:79–86`: Settings initialized in the internal directory. Paths below are relative to src/decompnet/ unless otherwise specified.

## 2. Browser persistence

| Key | Data and lifecycle | Source (static/js/) |
| --- | --- | --- |
| decomp-wtf-theme | light/dark; System removes the key. Invalid/missing values fall back to system preference. | base.js:219–253 |
| decomp-wtf-skip-update | Dismissed update target, version or commit; only suppresses that target's automatic offer. | pages.js:313–348 |
| decomp-wtf-model-advice-<slug> | JSON object mapping model name to dismissal timestamp; 24-hour validity, at most 50 models retained on write; per project. | agents.js:59–86 |

Storage access is protected by try/catch. No sessionStorage, IndexedDB, Cache Storage or Service Worker usage was found in the 14 scripts. Hash routing carries the selected route in the URL but is not an application data store. Actual localStorage survival across native-window or backend restarts was not tested; it depends on browser origin and profile. The Windows webview.start call does not explicitly configure a persistent storage path or private_mode (app/winwindow.py:191–192); its effective library behavior has not been verified.

## 3. Global settings file

`app/support.py:169–319`, `app/routes/setup.py:225–239,271–326`, `app/routes/projects.py:47–50,206–208`, `app/manual_mcp.py:8–46`.

| Key | Existing value / update path |
| --- | --- |
| per_session | Functions per session; POST /api/settings clamps to 1–20 |
| budget_usd | Nonnegative budget; POST /api/settings |
| autopilot | Automatic work after import; POST /api/settings |
| auto_compiler | Automatic compiler setting application; also updates engine flag |
| auto_update, check_updates | Automatic installation and update checks |
| rom_library | Local ROM library path |
| endpoints, endpoint_seq | Provider/address/model/key and optional limits; monotonically allocated endpoint IDs |
| agent_accounts, account_seq | Named account and configuration directory references; account IDs |
| launcher | Saved successful launch configuration: kind, model(s), multiple, count, account_id, optional endpoints/api_model |
| recent_models | Recent explicitly selected model names, up to eight per applicable provider |
| last_project | Last recorded project opened/imported; cleared on project removal if equal |
| notes_cleared_to | Notification history clearance cursor |
| bridges_removed_seen | Acknowledgement of cleanup notice |
| manual_mcp | Manual MCP connection identifiers, names, project slugs |

This is the set of fields identified through the inspected paths. Legacy single-endpoint api configuration is migrated to endpoints if needed; public() also exposes a compatibility api entry. The stored last_project field does not itself establish automatic route restoration.

Settings.__init__ reads JSON; OSError or ValueError results in an empty dictionary. Settings.save serializes the whole dictionary under a threading lock, writes settings.json.tmp, attempts chmod 0600 (OSError ignored), then os.replace. No cross-process locking or fsync guarantee is established by this inspected method. /api/state exposes Settings.public(); settings writes return the public snapshot. The public view omits some internal fields and masks endpoint keys. Account removal forgets the reference without deleting the CLI directory or logging out; associated live helpers are stopped. Endpoint removal stops associated live helpers. Saving launcher preferences is distinct from saving the actual helper options: the latter include session-specific overrides, whereas launcher draft values are not all persisted in the launcher entry.

## 4. SQLite data

`store.py:12–94,255–284,358–404`; `app/agents.py:123–143`.

| Table | Persisted content |
| --- | --- |
| projects | Identity, name, architecture, root path and JSON configuration |
| functions | Function identity, target, assembly, seeds, best and matched C, score, status, counts; extended by migrations |
| attempts | Attempt source, score, compile result, agent, context version and timestamp |
| claims | Agent ownership and expiry timestamps |
| agents | Identity, token hash, ownership and timestamps |
| notes, events | Notes and activity events with project/agent attribution |
| context_versions | Versioned compilation context/header |
| symbols | Named addresses and related metadata |
| waits, twin_misses | Function dependency waits and previously unsuccessful reuse attempts |
| helpers | Managed agent options and saved status, reason, counters and process metadata |
| helper_sessions | Per-run outcomes, duration, cost, token breakdown, turns, tool calls, compiles, matches and task |
| settings | SQLite key/value settings (not the JSON settings file) |
| compiler_tests | Function comparison result, input digest and completion time |
| agent_tool_usage | Lifetime tool counts and last-used time |
| progress_state | Last synchronized disk and projected state |
| progress_dirty, progress_dirty_file | Dirty tokens/flags and individual dirty files |
| progress_files | Per-side file content hashes |
| tally_changes | Tokens for invalidating cached project totals |
| saved_progress | Guest collaboration work awaiting host, including sources and scores |

SQLite uses WAL, journal_size_limit 64 MiB (not an absolute cap on live WAL size), foreign_keys=ON, startup schema and column migrations, and transactions with BEGIN IMMEDIATE/COMMIT/ROLLBACK. The table list is the main schema and helper extensions reviewed; it does not claim exhaustive coverage of every table created elsewhere.

### Project and function mutations

Project-level settings are stored in projects.config; save_folder and progress_folder are distinct. Function results, user compile submissions, notes, claim priorities, set-aside/reopen state and compilation metadata are backend-managed. Opening a project updates last_project in settings.json. Deletion forgets project helpers/knowledge, revokes associated manual MCP connections, removes project records and invalidates map cache; optional files flag removes its root, and last_project is cleared if applicable (app/routes/projects.py:47–50,190–213,328–340). Physical deletion failures are not surfaced by shutil.rmtree(ignore_errors=True) in that path.

## 5. Agents, prompts and tools

`app/agents.py:340–385,530–640,710–740,1199–1213`.

Managed helper records persist separately from their processes. Startup reconstructs recognized helpers from SQLite. Previously live helpers become stopped with the quit reason; process cleanup and local claim release follow. resume() restarts helpers stopped by application shutdown if the project still exists and the saved account/endpoint can be resolved. Missing account/endpoint prevents resumption. A manually stopped helper is not selected by this resume path. Costs and counters, last_message, options and stop reason are recorded; feed deque, sequence counter, active threads, processes, prompt snapshot and cancellation events are runtime state. A saved PID is metadata, not a restored process. Live transcript history is not reconstructed from the helper row.

| Setting | Persistent representation |
| --- | --- |
| Global prompt overrides | SQLite settings key agent-prompt-overrides |
| Helper prompt overrides | helpers.options.prompts |
| Global disabled tools | SQLite settings key agent-disabled-tools |
| Helper disabled tools | helpers.options.disabled_tools |
| Tool usage start marker | SQLite settings key tool-usage-started |
| Tool usage totals | agent_tool_usage |

`app/prompt_settings.py:40–89`: built-in → global → helper overrides; only validated fields applied. Preview does not save; reset saves empty overrides. Active prompt snapshots and session configuration are distinct from persisted values. `app/tool_policy.py:10–100`: core tools cannot be disabled, presets replace disabled list, usage counters accumulated in memory and periodic writes limited by FLUSH_SECONDS=30. Unflushed counts may be lost on process crash. Existing legacy helper_messages data may be aggregated at initialization, if that table exists.

## 6. Files, save and restore

`app/saves.py:36–37,65–218,345–460,515–563,588–660`, `app/progress.py`.

### ROM/executable import mode

Default portable progress location is <project root>/progress, or configured progress_folder. Its files include:

| File | Content |
| --- | --- |
| decompdecomp.json | Format/revision, save time, game SHA-1 and name, compiler/ranges, instructions, accepted knowledge, priority/order, compiler and knowledge options, header paths, function layout/status, symbols, notes, set-aside metadata and attribution |
| src/<function>.c | Matched C |
| best/<function>.c | Closest saved unmatched C |
| include/ | Shared and unit headers |
| README.md | Progress and project description |

The portable progress folder is not a full database backup: it contains selected work and metadata, not all attempts, runtime job states, provider keys or the game binary. Local game-derived files (asm/assets/build files where applicable) remain in the project root.

### Fork/project mode

Matched C remains in the project's source files and git history; _save_best writes best/<function>.c with attribution, score and source-file comments plus README. This save format differs from the ROM-mode portable manifest and is not described as an equivalent full restore artifact.

### Save and synchronization

POST /api/save calls saves.save. Default folder syncs existing progress; saving elsewhere reads database work independently of an unresolved conflict in the default folder. save_folder remembers the successful manual destination, not a change to the authoritative progress_folder. _publish restricts owned paths, rejects unsafe internal symlinks, preserves unrelated files, checks expected content where supplied, removes obsolete owned files and writes changed files via temporary replacement. This is per-file replacement, not a single atomic multi-file transaction.

Progress synchronization compares database and disk representations, uses dirty tokens and hashes, observes external changes, rechecks modified sources and can reopen functions when sources are removed. Unresolved merge conflicts can interrupt synchronization. The detailed conflict resolution algorithm is outside this targeted persistence audit.

### Restore

POST /api/restore requires confirmation and the user's game path. The background restore accepts a local folder or Git URL, validates manifest format and game SHA-1, imports/finds the game, restores layout/context/settings/notes and rejudges saved sources. A local checkout remains in place; a Git clone is copied into the project's progress folder with its Git metadata. The configured progress_folder is updated. Existing same-game projects are rejected unless the single matching project is already linked to the same local save. Restore is not a full replay of prior helper sessions or historical attempts.

## 7. Authentication and sensitive data

| Data | Actual storage and exposure |
| --- | --- |
| Provider API keys | Plain string in settings.json; public response masks all but last four characters; masked value submitted unchanged does not replace existing key; clear_key removes it |
| Managed helper API options | SQLite options exclude api_key; current endpoint supplies credentials when needed |
| Named CLI accounts | Settings store identifier/kind/name/config_dir; CLI itself manages credentials |
| Manual MCP tokens | Hash in agents table; creation returns plaintext token once; settings.json stores id/name/slug |
| Revoked MCP identities | Token hash replaced with revoked marker, origin changed; identity retained for existing attribution; mapping removed from settings |
| Server secret | server.json contains port, secret, PID; written at startup with chmod 0600 |

Sources: app/support.py:182–319; app/agents.py:567–640; app/manual_mcp.py:1–46; network.py:476–492; app/cli.py:220–225; app/routes/state.py:196–223. Effective Windows ACLs and third-party CLI credential handling were not inspected or tested. No actual user credentials were accessed.

## 8. Runtime-only data and lifespan

| State | Existing boundary |
| --- | --- |
| Search, sort, filter, pagination, current function, open drawers, local form selections | JS/DOM; some reset on project or view changes, not stored in localStorage |
| Unsubmitted C editor text | Textarea and dirty flag; refresh guard while editing, no separate persistent draft |
| Launcher temporary choices | LZ; only recorded launch subset stored in settings.json, actual started helper options separately in SQLite |
| Notifications unread and live toast state | JS; historical events and clearance cursor are persisted separately |
| Live cursors, map cache, signatures, timers, canvas caches | JS/Python memory as appropriate; rebuilt by reads |
| Restore draft and follower | JS memory; survives dialog reopening in same page, not established across reload |
| Job snapshots, logs within snapshots, progress, cancellation events | Jobs.jobs and cancel_events in Python process; no durable job registry found |
| Deep Permuter current/last job | Lookup within Jobs.jobs; completed business improvements separate from in-memory job snapshot |
| Compiler comparison running job IDs | In-memory mapping; saved comparison results retrieved from database separately |

Sources: [state audit](STATE.md), [sync audit](SYNC.md), app/support.py:93–166, app/routes/projects.py:180–187,303–326, static/js/home.js:619–739. Backend technical logs may retain job messages independently of runtime job snapshots.

## 9. Existing test evidence and limits

Identified tests (static discovery; not run):
- tests/test_app_server.py:113 (opening recovers successful save destination), 643 (picked API model survives restart/resume), 708 (settings never echo API key), 1095 (concurrent settings saves remain whole).
- tests/test_gui.py:60 (restore dialog state and pending cancellation), 262 (model advice dismissal by model/day), 405 and 412 (prompt inheritance/preview/error and tool saving/rollback), 419 (manual MCP project load failure handling).
- The GUI restore-dialog test addresses in-window lifecycle, not durable browser storage across restarts. Prompt/tool GUI tests are not proof of on-disk durability.

## 10. Audit boundary

All 14 frontend scripts scanned; targeted backend inspection only. No full SQL extension-table inventory, platform-specific WebView profile verification, Windows permissions test, runtime crash/recovery exercise or exhaustive synchronization conflict audit. No application, test, CI or roadmap changes. This report records the existing storage mechanisms and their observed boundaries only.
