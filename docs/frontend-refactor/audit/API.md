# Backend HTTP API contracts

## Scope and evidence

Inspected revision `70f259fa824cc909623ce7b8fb7f6e1d01c5e588`. All seven explicit route modules under `src/decompnet/app/routes/`, server.py, selected response producers in engine/gui.py, forkengine.py, agents.py and support.py, and HTTP references in all 14 GUI scripts were examined. See [JavaScript audit](JAVASCRIPT.md), [interface reports](interfaces/README.md), [feature inventory](FEATURES.md), [decisions](../DECISIONS.md). Static review, not runtime verification. This is a route inventory and principal contract map, not a fully enumerated schema for every nested producer or a generated OpenAPI specification. No application or test changes.

## 1. Registration and boundaries

server.py:225–235 registers pages, state, projects, forks, setup, life, rooms on the MCP server's web app. 84 registrations, 83 distinct paths (log registered separately for GET/POST), 92 explicit method/path pairs (excluding implicit HEAD and framework routes). Counts by module: pages 5, state 17, projects 35, forks 9, setup 12, life 7, rooms 7. The local GUI HTTP API is separate from project-scoped MCP bearer-token tools and the room server's own /collab/* protocol (collab.py:501–517). The latter are not new React client responsibilities. Preserve Python HTML pairing/legacy/invitation boundaries.

Cross-reference against JS: 86 explicit operations have identified GUI JavaScript references including /health and diagnostics. Six other operations: GET /, GET /assets/{name:path}, GET /pair, POST /api/pair (CLI), POST /api/window (native/CLI), POST /api/fork/game (registered binary upload; no current JS caller identified). Absence of a JS reference is not authorization to remove a route. The asset and page requests are made by the browser itself.

## 2. Route inventory

Parameters below are principal accepted keys, not a declaration that all are required. GET uses query parameters, POST uses JSON unless indicated otherwise. Project wrapper obtains slug from POST body or query string; raw routes use query parameters. `job` denotes a JSON object with job ID, not finished work. Exact validation and nested response fields remain in the cited producers.

### pages.py

| Method | Path | Request parameters and response summary |
| --- | --- | --- |
| GET | `/` | HTML GUI, or 401 pairing/legacy page; no-store on successful GUI |
| GET | `/pair` | query code; one-use pairing, 303 redirect and HttpOnly SameSite=strict cookie; 403 invalid code, 404 native mode |
| POST | `/api/pair` | CLI only; fresh code |
| GET | `/assets/{name:path}` | resource name; MIME response, no-cache; 403/404 |
| GET | `/health` | {ok,app,edition,version,build}; restart probe, no GUI guard |

### state.py

| Method | Path | Request parameters and response summary |
| --- | --- | --- |
| GET | `/api/projects` | optional since; array without since, {sig,projects} or {sig,same:true} with since |
| GET | `/api/state` | application state snapshot |
| GET / POST | `/api/agent-prompts` | GET helper?; POST helper?,action (save/preview),overrides; view or {initial,instructions} |
| GET / POST | `/api/agent-tools` | GET helper?; POST helper? plus preset or name/enabled; {tools,helper,presets,coverage} |
| GET / POST | `/api/manual-mcp` | GET slug? -> {url,transport,connections,tools}; POST create/slug -> connection with url/instructions; revoke/id -> {ok} |
| POST | `/api/restore` | source,path,confirmed; job |
| POST | `/api/pick` | kind,title; {path}, empty string on cancellation |
| GET | `/api/events` | after? or recent=1; {last,events} or {events} |
| POST | `/api/import` | query demo/confirmed/path/name/toolchain/scope/options/all_compilers/accept/extras; raw body when uploading; job |
| GET | `/api/map` | slug,since?; {sig,keys,rows} or {sig,same:true} |
| GET | `/api/mapcolumns` | slug; {keys,rows} with vram,cc,ccx |
| GET | `/api/log` | GET plain text tail; POST message,where,stack -> {ok} |
| GET | `/api/job` | id; job snapshot or 404 |
| POST | `/api/job/cancel` | id; {cancelled}, acknowledgement only |

### projects.py

| Method | Path | Request parameters and response summary |
| --- | --- | --- |
| GET | `/api/project` | slug; overview |
| GET / POST | `/api/knowledge` | slug; GET listing; POST auto or id/accept -> listing |
| GET | `/api/modelcosts` | slug; per-model cost array |
| POST | `/api/save` | slug,folder?; save result |
| GET | `/api/live` | slug,e,a,s (JSON sequence map); events,attempts,cut,claims,overview,sessions |
| GET | `/api/function` | slug,name; detail |
| GET | `/api/diff` | slug,name,which (latest default); diff variants |
| POST | `/api/compiler/test-default` | slug,profile,action (test/nonmatches/replace/apply-matches),functions?; job, deduplicated |
| POST | `/api/compiler/cleanup` | slug,profile; job |
| POST | `/api/compiler` | slug,auto or toolchain/flags/ranges/remove/reopen; overview with reopened/said or job for whole fork |
| POST | `/api/export` | slug; job |
| POST | `/api/open` | slug; {ok,message} |
| POST | `/api/reimport` | slug,path,confirmed; job |
| POST | `/api/delete` | slug,files?; {ok} |
| POST | `/api/try` | slug,name,source; {score,matched,text} |
| POST | `/api/release` | slug,name; {ok}, tolerates no longer owned |
| POST | `/api/reopen` | slug,name; {ok} |
| POST | `/api/setaside` | slug,name,why; {ok} |
| POST | `/api/recheck` | slug; job result {said} |
| POST | `/api/autopilot` | slug,action; overview |
| POST | `/api/instructions` | slug,text; overview |
| POST | `/api/title` | slug,title; overview |
| GET / POST | `/api/deep-permuter` | GET slug,name -> {job,last}; POST slug,name,minutes?,variants? -> job, dedup and limits |
| POST | `/api/claim-order` | slug,order; overview |
| POST | `/api/priority` | slug,name,on; {priority} |
| POST | `/api/note` | slug,text,function?; {message} |
| POST | `/api/scope` | slug,scope game/program; job |
| POST | `/api/unanalysed` | slug; job |
| POST | `/api/suggestion` | slug,id,action; overview |
| POST | `/api/boundary` | slug,id,action; overview |
| GET | `/api/stats` | slug; {agents,matches_per_hour,compiles_last_hour} |
| GET / POST | `/api/compilermap` | GET slug,summary? or compiler_results=1; POST slug, optional find_better_settings with flags_only/used_profiles_only/untested_only/auto_apply or apply_compiler_result/function/toolchain/flags; answer, result listing, job or applied result |

### forks.py

| Method | Path | Request parameters and response summary |
| --- | --- | --- |
| POST | `/api/fork/policy` | repo; policy report |
| POST | `/api/fork` | repo,name,platform,version; job result {slug} |
| POST | `/api/fork/game` | query slug,confirmed,name; raw upload; job |
| POST | `/api/fork/find-rom` | slug; job |
| POST | `/api/fork/setup` | slug,path?,confirmed if path; job |
| POST | `/api/fork/check` | slug; job |
| POST | `/api/fork/rom-check` | slug; job |
| POST | `/api/fork/start-files` | slug; job |
| GET | `/api/fork/needs` | slug; needs with kind,versions,version,readme |

### setup.py

| Method | Path | Request parameters and response summary |
| --- | --- | --- |
| POST | `/api/linux-vm` | job |
| POST | `/api/toolchain` | id,accept_license,folder?; job |
| POST | `/api/toolchain/remove` | id,folder; {ok} |
| POST | `/api/toolchain/all` | slug,accept_license; job |
| POST | `/api/agents/install` | kind; job |
| POST | `/api/agents/detect` | {detecting:true} |
| GET | `/api/endpoints/models` | id; {models:[{id,name}]} or {models:[],unavailable:true} |
| POST | `/api/agents/start` | kind,slug,count,options; {started:ids} |
| POST | `/api/agents/stop` | id or slug, remove/remove_paused?; {ok,removed?} |
| POST | `/api/agents/restart` | id; {ok} |
| POST | `/api/agent-accounts` | create kind/name/config_dir?, rename id/name, remove id; public settings |
| POST | `/api/settings` | partial settings mutation; public settings |

### life.py

| Method | Path | Request parameters and response summary |
| --- | --- | --- |
| GET / POST | `/api/update` | GET refresh=1 optional; POST channel/branch optional; updater status or disabled response |
| POST | `/api/window` | CLI/tray; {window,serve?} |
| GET / POST | `/api/close` | GET {helpers,busy,tray}; POST keep? -> {ok} |
| POST | `/api/log` | GET plain text tail; POST message,where,stack -> {ok} |
| POST | `/api/quit` | {ok}; asynchronous shutdown |

### rooms.py

| Method | Path | Request parameters and response summary |
| --- | --- | --- |
| GET | `/api/collab` | slug; sharing/link/room/settings/pending/mode/address/port/was_sharing/addresses/tunnel_supported |
| POST | `/api/collab/start` | slug,mode,visibility,approve,address,port,keep; job result {link} |
| POST | `/api/collab/manage` | slug,action,name?,visibility?,approve?; {ok,link,members,pending,settings} |
| POST | `/api/collab/stop` | slug; {ok} |
| POST | `/api/collab/join` | query confirmed,link,name,path or filename; raw upload or empty; job result {slug} |
| POST | `/api/collab/reconnect` | slug,link; job result {slug} |
| POST | `/api/collab/leave` | slug; {ok} |

## 3. Transport and authentication

server.py:191–217: GUI guard accepts a paired browser or allowed local host with native window secret in user agent. Invalid host -> 403 bad host; invalid window identity -> 401; writes require X-Decomp: 1 -> 403 missing header. Browser pairing uses host/port-specific HttpOnly SameSite=strict cookie, single-use 15-minute link; CLI pairing is separately guarded. Asset and health routes have distinct access checks. Do not copy native secret or agent bearer tokens into a general client, relax host checks or add cross-origin access. Use relative same-origin paths. Preserve existing native host integration.

base.js:77–87: api defaults GET; sets X-Decomp: 1 on non-GET; JSON.stringify body or raw application/octet-stream; parses JSON with null fallback; throws server error string or request failed (status) on non-2xx. Direct fetch for diagnostics/log text/health, XHR for upload progress (project.js:784–798). No new REST conventions, method changes, SSE or backend modifications. server.py uses a thread limiter of 50 for blocking GUI work. projects.py:28–45 wraps project calls and forces progress sync after successful POST for existing non-missing projects except compiler/test-default and compiler/cleanup. GET project touches last_project, saves settings and warms briefs; GET live touches progress; compiler answer may start checking. GET is not uniformly side-effect-free.

## 4. Principal response shapes

### Global state and settings

state.py:44–57: version, build, install, dev, platform, system, home, log_file, linux_vm (nullable), toolchains, agents, agents_detecting, bridges_removed, account_usage, api_presets, settings, mcp_url, consoles. Nested console/agent/toolchain structures are supplied by their respective producers. Settings.public (support.py:300–316) exposes agent_accounts with signin, endpoints, legacy api, per_session, last_project, autopilot, budget_usd, auto_update, check_updates, auto_compiler, rom_library, bridges_removed_seen, launcher, recent_models. API keys masked with bullets and final four characters; has_key only present when applicable. Endpoint update accepts api (legacy first endpoint), endpoint, remove_endpoint; empty/masked api_key retains existing key, clear_key removes it. Save/remove named accounts or endpoint may stop associated live sessions. Global settings updates accept per_session (clamped 1–20), autopilot, budget_usd (nonnegative), auto_update, check_updates, auto_compiler, notes_cleared_to, bridges_removed_seen, rom_library. Do not infer that every settings write key is echoed back.

### Project list and overview

state.py:68–105: GET projects without since -> array; with since -> {sig,projects} or {sig,same:true}. Summary is database-only (engine/gui.py:116–140); includes slug/title, platform facts, function/byte counts, set-aside counts, last_activity, room role, autopilot state/phase, progress_error, missing, kind-specific ROM/compiler summary and working count. Unreadable projects remain as degraded rows with progress_error or broken; do not require all normal fields. Overview (engine/gui.py:53–114; forkengine.py:4275–4341) adds compiler details, folder, context_version, attempts, autopilot/permuter/twins, readability, spend, instructions, claim_order, priority, save_folder, suggestions, boundaries, compiler_ranges and auto_compiler. Fork variant includes origin, fork_kind, repo_url, version/versions, ready, needs, measures, uncovered, rebuild, reimports, build_problem and scope facts when present; missing fork has reduced data. Distinguish summary room role from overview room object. Scope count set_aside is separate from scope_list. Do not assume ready/missing variants share all fields.

### Packed map and compiler columns

state.py:350–438, engine/gui.py:172–224. Map returns sig and keys/rows arrays; decode using received keys, never hard-coded ordinal positions. Map columns: name,vram,size,insns,unit,last_checked,last_improved,status,best,attempts,agent,matched_at,matched_by,not_c,polished. Status matched/asm/working/open; null scores and claims differ from zero. No since -> forced uncached rebuild (renames/splits/gaps may not change signature); same signature -> {sig,same:true}; otherwise full map, cached for conditional requests. Gzip negotiated above 4096 bytes; browser handles decoding. Separate compiler columns {keys:["vram","cc","ccx"],rows}, empty on unsupported/failure; should not block first map render.

### Live and notifications

projects.py:56–65, engine/gui.py:331–373, agents.py:377–385,903–905. GET live query slug,e,a,s (JSON map session ID -> last seq); returns events, attempts, cut, claims, overview, sessions. Events/attempts newer than cursors in ascending order, capped; cut means map needs full refresh. Claims and overview are snapshots; sessions snapshot with per-session feed filtered by seq. Claims may include remote names prefixed @ and null claimed_at. Session snapshot fields id,kind,kind_name,label,account_id,account_name,task,slug,agent,model,state,why,todo,until,stopped_by,last_message,runs,restarts,error,started_at,usd,tokens,feed. Do not replace accumulated transcript with only returned feed. GET events with no after returns current last and empty events; with after returns up to 200 ascending and advancing last, recent=1 returns newest first filtered by cleared cursor. Global cursor is distinct from project cursor. Stats returns agents (top 24), matches_per_hour (24 buckets), compiles_last_hour; modelcosts returns rows kind/model/sessions/usd/tokens/matches/compiles/advice/advice_model. Detailed merge/race/timer analysis is deferred to STATE.md and SYNC.md.

### Function detail and diff

engine/gui.py:237–307, forkengine.py:4601–4656. Detail includes name,vram,rom_offset,size,insns,status,best,best_differs,set-aside facts,asm,source,source_kind,scores,notes,calls,called_by; fork adds unit,match_percent and can have empty call arrays. source_kind matched/best/latest/draft/null (fork has no draft branch here). Diff selection latest/best; matched takes precedence. ROM diff may return kind:null/rows:null, rows:null/error/source, or rows/score/percent/problems/source/kind. Fork diff can have rows:null/message, rows:null/error, score:null and percent from objdiff; source not universal. Do not turn a successful HTTP response containing a compilation error into a generic network failure. Preserve zero vs null and 99.9 cap for nonmatching. Addresses remain numeric wire values; any future lossless large-integer treatment requires explicit compatibility review.

### Agents, endpoints and prompts

setup.py:107–240: models endpoint uses saved provider key server-side, returns at most 100 id/name entries, unavailable true on provider failure (200), missing saved endpoint -> 400. Anthropic native uses its own request headers. Start accepts kind,slug,count,options; model or models (strings for CLI, endpoint/model pairs for API), multiple_models, per_session, task (readable), account_id, effort, endpoint/endpoints and legacy typed provider/base_url/context_tokens where applicable. Dedup model selections by identity; count clamped 1–8, total max 24; reject empty explicit multi-selection, mutually exclusive model and models, wrong selection kind and unavailable saved endpoint/account. Enforce per-endpoint concurrent capacity server-side. Return started IDs; no promise sessions already working. Remember launcher configuration/recent models; stop/remove/restart are distinct operations. Public settings never return raw saved API keys. Manual MCP create returns connection details including credential intended for its explicit configuration workflow; listing/revocation distinct, do not log sensitive data.

agent-prompts GET helper optional; save vs preview with overrides; preview returns initial/instructions, not persisted view. agent-tools GET/POST helper optional; preset vs individual name/enabled boolean, global disabled and required constraints, tools with schema metadata and usage. Keep provider-specific and global/helper-specific contracts rather than one arbitrary options object throughout UI.

### Compiler variants

projects.py:69–118,160–187: compiler mutation supports auto toggle, range changes/removal and optional reopening or global change. Fork whole-project compiler change returns job; fork range changes return overview with said/reopened. ROM returns overview with reopened. compilermap GET summary excludes detailed functions; compiler_results=1 returns results,ran,job (null when no active comparison). POST normal rechecks; find_better_settings returns job with options flags_only false, used_profiles_only false, untested_only true, auto_apply false; apply_compiler_result validates function/toolchain/flags. Comparison job reused per project while active. test-default action test/nonmatches/replace/apply-matches; same slug/action/profile/functions active job reused. cleanup is a separate ROM-only comparison job. Distinct frontend methods may share one wire route; preserve original body and response branch.

## 5. Jobs and binary transport

support.py:93–166: common job {id,kind,state,log,result,error,progress,t,trace?}; states running/done/error/cancelled, initial nullable result/error/progress; progress is operation-specific dictionary, logs cumulative strings. Deep Permuter adds slug/function; GET deep-permuter returns {job,last}, existing same-function job reused, per-project and app-wide concurrency limits. Cancel POST id -> {cancelled:boolean}; true acknowledges cooperative cancellation, not terminal state; keep polling until terminal, preserve errors/trace/logs. Job result varies by kind (e.g. import/restore/fork/join return slug; scope returns overview). Do not use a single fixed result shape; update jobs are a separate updater lifecycle (life.py:29–63), not assumed interchangeable with Jobs. followJob reads /api/job every 500ms. No such job -> 404.

Raw upload routes import, fork/game, collab/join stream to disk (MAX_DISC 16 GiB, support.py:26). Import supports demo/local path (directory allowed)/upload; options query JSON object of strings; scope game/program; confirmed=1 unless demo; all_compilers and accept flags. extras is JSON array of [name,byte length], concatenated after game data; server splits only .pdb/.map/.functions.jsonl sidecars. No multipart replacement without backend contract change. Fork game raw upload uses slug/confirmed/name. Collab join uses confirmed/link/name/path or filename; empty upload may mean joining without a game payload (backend validates). Native picker returns empty path on cancel, not error. XHR progress and subsequent job progress are distinct. Temporary cleanup is backend-owned.

## 6. Errors and migration boundaries

Common intercepted errors {error:string}, usually HTTP 400; guard 401/403; job missing 404; not all uncaught errors have JSON. HTTP 200 can still represent domain failure (diff error, unavailable models, open folder ok:false, cancelled:false). Job failure is a terminal snapshot, not failed HTTP request. Preserve text logs (last 512 KiB) and page diagnostics, truncated by backend. POST update may initiate restart: use existing /health version/build probe rather than interpret temporary outage as permanent failure. Avoid retrying non-idempotent mutations blindly.

Proposed client split: shared transport/error decoding, jobs, uploads, state/projects/functions/agents/compilers/settings/MCP/forks/collaboration/lifecycle services; wire DTOs and domain models separate. Type variant responses (projects/map/diff/compiler/job), nullable fields and optional degraded states; decode dynamic map columns. Keep secrets in the existing explicit workflows. Sync Layer owns polling/merge/cancellation lifecycles; Zustand and local React state own presentation data; components do not directly fetch arbitrary routes. Exact modules and validation strategy remain proposals.

## 7. Regression evidence and limits

tests/test_app_server.py includes own-window access, demo import/live, reimport background job, cancellation at checkpoint and before success, masked keys, selected models/24-helper cap, endpoint-bound discovery and resume, 100-model cap, Anthropic headers, unreadable project listing, native picker, map polished/set-aside and profile job reuse, Deep Permuter lookup/cancel and global cap, own try not subject to agent limit. Existing GUI test assertions remain authoritative. Tests were identified/read selectively, not executed. Full nested DTO definitions and result producers (e.g. compiler reports, knowledge, updater, job-specific progress, console descriptors) still need review before implementation. This report does not claim exhaustive typed schemas or runtime compatibility. No Python, GUI, CI, test or roadmap changes.
