# Existing frontend feature inventory and parity checklist

Baseline: `737588cad2414e44d5d95a40486f1dba4f9e4218` (main). Static inspection of HTML, JS declarations, event handlers, dynamic controls and API references. This is the initial detailed parity reference; runtime behavior, backend-driven controls and edge cases remain to be verified in subsequent audits. No application execution or tests were performed.

**530 parity items across 17 domains.** Items include user-visible features and automatic behavior; some cross-cutting behavior intentionally appears in multiple contexts. Unchecked means not yet verified in the replacement React frontend, not absent from the existing GUI. Keep identifiers stable; append new identifiers when missing behavior is discovered. Reference IDs in migration PRs and Vitest/Playwright tests. Check an item only when its applicable behavior has been migrated and verified. Do not infer backend changes from this list.

## 1. Navigation and cross-cutting features (44)

Sources: base.js, sidebar.js, index.html, steering.js (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] NAV-01 — Navigate between main pages
- [ ] NAV-02 — URL routing and history
- [ ] NAV-03 — Dynamic project list
- [ ] NAV-04 — Filter projects
- [ ] NAV-05 — Distinct project colors
- [ ] NAV-06 — New-project menu
- [ ] NAV-07 — Open/close responsive navigation
- [ ] NAV-08 — Light, dark and system theme
- [ ] NAV-09 — Persist theme
- [ ] NAV-10 — Cross-project notification center
- [ ] NAV-11 — Unread notification count
- [ ] NAV-12 — Notification history and grouping
- [ ] NAV-13 — Navigate from notification
- [ ] NAV-14 — Clear notifications
- [ ] NAV-15 — Success and error toasts
- [ ] NAV-16 — Report bugs
- [ ] NAV-17 — Forward page errors to application log
- [ ] NAV-18 — Copy to clipboard
- [ ] NAV-19 — Keyboard shortcuts and focus management
- [ ] NAV-20 — Confirm closing while work is active
- [ ] NAV-21 — Track asynchronous jobs and errors
- [ ] NAV-22 — Initialize notification cursor without replaying historical events as live news
- [ ] NAV-23 — Group project events within 30 seconds and merge autopilot summaries
- [ ] NAV-24 — Expand grouped match links and persist cleared notification history
- [ ] NAV-25 — Preserve ordinary and event toast duration, limits and live grouping
- [ ] NAV-26 — Reposition toasts around launcher and drawers
- [ ] NAV-27 — Restore drawer focus and preserve Escape priority and scroll lock
- [ ] NAV-28 — Distinguish native window close from explicit quit with tray guidance
- [ ] NAV-29 — Restore initial disabled control states after jobs and guard replaced panels
- [ ] NAV-30 — Show persistent job error summary, deduplicated log details and copy log action
- [ ] NAV-31 — Open prefilled issue and copy version/source/system/page and recent log separately
- [ ] NAV-32 — Native window caption controls, drag, resize, snap and DPI behavior (retained native integration)
- [ ] NAV-33 — Synchronize native caption colors with page/system theme
- [ ] NAV-34 — Preserve native window dimensions, external links and renderer failure recovery (retained host)
- [ ] NAV-35 — Preserve macOS native application, Edit and View menus (retained host)
- [ ] NAV-36 — Open/present window from tray menu and activation (retained host)
- [ ] NAV-37 — Quit from tray and support reopening without tray (retained host)
- [ ] NAV-38 — Preserve native prompt, confirm and file/download picker cancellation semantics
- [ ] NAV-39 — Disable path picker while pending, fill returned path and dispatch input only on selection
- [ ] NAV-40 — Display platform-specific startup dependency errors before page load (retained host)
- [ ] NAV-41 — Display server-rendered unpaired browser instructions in serve mode (retained server page)
- [ ] NAV-42 — Preserve one-time browser pairing, expiry, error and host/port-specific session semantics (retained server behavior)
- [ ] NAV-43 — Display historical browser compatibility pages for desktop-only instances (retained server pages)
- [ ] NAV-44 — Preserve path-returning platform picker and empty-path cancellation or timeout behavior

## 2. Project creation and import (36)

Sources: home.js, project.js, index.html (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] IMP-01 — Select game file
- [ ] IMP-02 — Drag and drop files
- [ ] IMP-03 — Select multiple files
- [ ] IMP-04 — Import from local path
- [ ] IMP-05 — Import from PC game directory
- [ ] IMP-06 — Identify ROMs, discs and executables
- [ ] IMP-07 — Detect platform
- [ ] IMP-08 — Read game metadata
- [ ] IMP-09 — Import PDB, MAP or JSONL debug symbols
- [ ] IMP-10 — Handle unsupported formats
- [ ] IMP-11 — Confirm legal ownership
- [ ] IMP-12 — Select compatible compiler
- [ ] IMP-13 — Automatic compiler selection
- [ ] IMP-14 — Install missing compilers
- [ ] IMP-15 — Consent to proprietary toolchains
- [ ] IMP-16 — Select decompilation scope
- [ ] IMP-17 — Middleware consent
- [ ] IMP-18 — Start game analysis
- [ ] IMP-19 — Track import progress
- [ ] IMP-20 — View import logs
- [ ] IMP-21 — Handle failures and retry
- [ ] IMP-22 — Copy errors for reporting
- [ ] IMP-23 — Cancel before import
- [ ] IMP-24 — Load Demo Quest 64
- [ ] IMP-25 — Restore saved project
- [ ] IMP-26 — Select save source and game for restoration
- [ ] IMP-27 — Track and cancel restoration
- [ ] IMP-28 — Detect and remove missing-project records
- [ ] IMP-29 — Notice for migration of old MCP configurations
- [ ] IMP-30 — Pick local game file or folder using native chooser and preserve path input on cancellation
- [ ] IMP-31 — Retain restore form and reconnect to an existing restore job
- [ ] IMP-32 — Cancel restore even before job ID arrives and resume polling after failure
- [ ] IMP-33 — Report restored matches and matches lost, then open restored project
- [ ] IMP-34 — Default optional missing-compiler installation to checked only for nonproprietary tools; keep pack consent independent
- [ ] IMP-35 — Display existing Xbox LTCG import choices with detection default
- [ ] IMP-36 — Detect PC compiler pack from Rich Header or linker and filter architecture even on early drop

## 3. Projects, progress and maps (42)

Sources: project.js, map.js, steering.js, index.html (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] PRJ-01 — Open existing project
- [ ] PRJ-02 — Navigate project tabs
- [ ] PRJ-03 — Display game and platform information
- [ ] PRJ-04 — Rename project
- [ ] PRJ-05 — Open local project folder
- [ ] PRJ-06 — Overall decompilation progress
- [ ] PRJ-07 — Function statistics
- [ ] PRJ-08 — Pace and cost statistics
- [ ] PRJ-09 — Active-agent indicators
- [ ] PRJ-10 — Recent matched functions
- [ ] PRJ-11 — Agent contributions
- [ ] PRJ-12 — Suggested next action
- [ ] PRJ-13 — Compiler status and installation warnings
- [ ] PRJ-14 — Reanalyze project
- [ ] PRJ-15 — Control autopilot
- [ ] PRJ-16 — Function progress map
- [ ] PRJ-17 — Compiler map for supported projects
- [ ] PRJ-18 — Color by function status
- [ ] PRJ-19 — Animate active functions
- [ ] PRJ-20 — Interact with map cells
- [ ] PRJ-21 — Open inspector from map
- [ ] PRJ-22 — Incrementally update map after compile attempts
- [ ] PRJ-23 — Refresh map colors on theme change
- [ ] PRJ-24 — Handle missing project directory
- [ ] PRJ-25 — Display active function claim cards with score sparkline, attempts and reading duration
- [ ] PRJ-26 — Display compiler-map legend counts and inferred compiler mismatch rings
- [ ] PRJ-27 — Display hourly pace chart and conditional remaining-time estimate
- [ ] PRJ-28 — Show conditional project identity chips and compiler flags tooltip
- [ ] PRJ-29 — Distinguish total working-agent indicator from local-session Start/Add agents label
- [ ] PRJ-30 — Show conditional readable/linked/compile/rolling-24-hour header statistics and distinct tab counts
- [ ] PRJ-31 — Preserve sticky responsive project header, wrapping actions and launcher positioning
- [ ] PRJ-32 — Flash newly matched map cells and outline selected function
- [ ] PRJ-33 — Adapt map cell geometry and device resolution; cache stable cells and animate active cells efficiently
- [ ] PRJ-34 — Link compiler-map explanation to project Settings
- [ ] PRJ-35 — Display cumulative matched-byte step graph scaled to matched volume
- [ ] PRJ-36 — Display conditional project next-step checklist and fork measurement job
- [ ] PRJ-37 — Show pending compiler suggestion count and context-sensitive Settings link
- [ ] PRJ-38 — Display distinct autopilot, twins and automatic permuter phases and result variants
- [ ] PRJ-39 — Preserve recent matches and contributor list limits, ordering and empty states
- [ ] PRJ-40 — Exclude failed attempts from raw-score sparkline and color final zero score as match
- [ ] PRJ-41 — Calculate project progress using code bytes and C function counts excluding set-aside code; preserve percent precision
- [ ] PRJ-42 — Show reading duration when active claim has no best score, including attempted claims without a best

## 4. Functions and code inspector (48)

Sources: function.js, steering.js, index.html (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] FNC-01 — List functions
- [ ] FNC-02 — Search by name, address or file
- [ ] FNC-03 — All filter
- [ ] FNC-04 — To do filter
- [ ] FNC-05 — Working filter
- [ ] FNC-06 — Tried filter
- [ ] FNC-07 — Matched filter
- [ ] FNC-08 — Polished filter
- [ ] FNC-09 — First (priority) filter
- [ ] FNC-10 — Filter counts
- [ ] FNC-11 — Progressive list loading
- [ ] FNC-12 — Open inspector
- [ ] FNC-13 — Previous/next function navigation
- [ ] FNC-14 — Expand inspector
- [ ] FNC-15 — Display function information
- [ ] FNC-16 — Display matching score
- [ ] FNC-17 — Set and remove priority
- [ ] FNC-18 — Set function aside
- [ ] FNC-19 — Reopen set-aside function
- [ ] FNC-20 — Compare assembly against latest attempt
- [ ] FNC-21 — Compare assembly against best attempt
- [ ] FNC-22 — Assembly syntax highlighting
- [ ] FNC-23 — Initially fold long identical instruction runs and reveal them on click (no manual refold)
- [ ] FNC-24 — Highlight assembly differences
- [ ] FNC-25 — View and edit C code
- [ ] FNC-26 — C syntax highlighting
- [ ] FNC-27 — Copy source
- [ ] FNC-28 — Manual compile and compare
- [ ] FNC-29 — Retain manual function claim after a nonmatching compile attempt
- [ ] FNC-30 — Automatically release manual claim
- [ ] FNC-31 — Display compile attempt history as chart points with tooltips
- [ ] FNC-32 — Matching score history chart
- [ ] FNC-33 — View notes
- [ ] FNC-34 — Add notes
- [ ] FNC-35 — Refresh function information while agents work
- [ ] FNC-36 — Sort function table by each sortable column and reverse direction
- [ ] FNC-37 — Display last improved and last checked separately, including exact timestamp tooltips
- [ ] FNC-38 — Refresh relative function dates without replacing rows
- [ ] FNC-39 — Navigate calls and called-by cross-references from History
- [ ] FNC-40 — Display source origin and initialize missing C editor content
- [ ] FNC-41 — Preserve dirty editor text on refresh, support indentation and compile keyboard shortcuts
- [ ] FNC-42 — Distinguish user notes from agent notes
- [ ] FNC-43 — Display compile failure markers and best-so-far history line
- [ ] FNC-44 — Prompt for optional set-aside reason with default and cancellation
- [ ] FNC-45 — Search ROM segments only after no name/address hit; include source file directly for forks
- [ ] FNC-46 — Preserve 200 initial rows, 500 more, missing dates and status ordering
- [ ] FNC-47 — Preserve raw-score percentage formula and floor display precision without rounding nonmatches to 100%; keep server-supplied diff and fork values distinct
- [ ] FNC-48 — Distinguish no best from zero score and preserve full hexadecimal addresses above 32 bits

## 5. Deep Permuter (13)

Sources: deep-permuter.js, index.html (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] DPM-01 — Start local search
- [ ] DPM-02 — Configure time limit
- [ ] DPM-03 — Configure variant limit
- [ ] DPM-04 — Stop search
- [ ] DPM-05 — Track progress
- [ ] DPM-06 — Chart result progression
- [ ] DPM-07 — View detailed output
- [ ] DPM-08 — View best diff
- [ ] DPM-09 — Reconnect to existing search
- [ ] DPM-10 — Keep results isolated per function
- [ ] DPM-11 — Display verified improvements
- [ ] DPM-12 — Gate local search on eligibility and lock controls while active
- [ ] DPM-13 — Display search timing, gain, candidate budget and skipped repeats with phase-specific status

## 6. Agents and sessions (34)

Sources: agents.js, project.js, index.html (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] AGT-01 — View active agents
- [ ] AGT-02 — Identify agent state
- [ ] AGT-03 — Display current function
- [ ] AGT-04 — Display time spent working
- [ ] AGT-05 — Open function from agent
- [ ] AGT-06 — List project agents
- [ ] AGT-07 — Sort agents and sessions
- [ ] AGT-08 — View individual statistics
- [ ] AGT-09 — Stop individual agent
- [ ] AGT-10 — Restart individual agent
- [ ] AGT-11 — Remove stopped agent
- [ ] AGT-12 — Stop all agents
- [ ] AGT-13 — Remove paused agents
- [ ] AGT-14 — Display costs by model
- [ ] AGT-15 — Rank models by cost per match
- [ ] AGT-16 — Model recommendations
- [ ] AGT-17 — Dismiss and remember recommendations
- [ ] AGT-18 — View global activity feed
- [ ] AGT-19 — View individual agent log
- [ ] AGT-20 — Return to global feed
- [ ] AGT-21 — Display agent messages
- [ ] AGT-22 — Display agent reasoning
- [ ] AGT-23 — Display tool calls
- [ ] AGT-24 — Render simple Markdown
- [ ] AGT-25 — Group events
- [ ] AGT-26 — Compile and match history
- [ ] AGT-27 — Display autopilot events
- [ ] AGT-28 — Identify agents on other computers
- [ ] AGT-29 — Distinct computer colors
- [ ] AGT-30 — Activity charts
- [ ] AGT-31 — Access per-agent prompt settings
- [ ] AGT-32 — Access per-agent tool settings
- [ ] AGT-33 — Display grouped activity variants including failed last compile and match by another agent
- [ ] AGT-34 — Preserve polishing tag, log formatting and remote computer empty/away states

## 7. Agent launcher (26)

Sources: agents.js (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] LCH-01 — Select agent type
- [ ] LCH-02 — Detect installed agents
- [ ] LCH-03 — Install missing agent
- [ ] LCH-04 — Select predefined model
- [ ] LCH-05 — Enter custom model
- [ ] LCH-06 — Select multiple models
- [ ] LCH-07 — Configure reasoning effort
- [ ] LCH-08 — Select task type
- [ ] LCH-09 — Configure agent count
- [ ] LCH-10 — Configure functions per session
- [ ] LCH-11 — Use global defaults
- [ ] LCH-12 — Select account
- [ ] LCH-13 — Handle unavailable accounts
- [ ] LCH-14 — Select API endpoint
- [ ] LCH-15 — Select multiple API endpoints
- [ ] LCH-16 — Create endpoint from launcher
- [ ] LCH-17 — Fetch available models
- [ ] LCH-18 — Add custom API or CLI models
- [ ] LCH-19 — Validate launch parameters and limits
- [ ] LCH-20 — Launch multiple agents concurrently
- [ ] LCH-21 — Display launch errors
- [ ] LCH-22 — Offer polishing only when at least half of counted C functions match
- [ ] LCH-23 — Remember up to eight recent CLI models and restore launcher selection
- [ ] LCH-24 — Preserve model choices when switching agent kinds
- [ ] LCH-25 — Distinguish model multiplication from endpoint distribution and enforce launch limits
- [ ] LCH-26 — Retain selected account across provider changes but omit it for unsupported agents or default sign-in

## 8. Decompilation steering (22)

Sources: steering.js, index.html (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] STR-01 — Edit project instructions
- [ ] STR-02 — Save instructions
- [ ] STR-03 — Default claim order
- [ ] STR-04 — Smallest functions first
- [ ] STR-05 — Largest functions first
- [ ] STR-06 — Closest to matching first
- [ ] STR-07 — Untried functions first
- [ ] STR-08 — Honor manual priorities
- [ ] STR-09 — View agent knowledge
- [ ] STR-10 — Accept knowledge
- [ ] STR-11 — Reject knowledge
- [ ] STR-12 — Retract previously accepted knowledge
- [ ] STR-13 — Automatically accept knowledge agreed by two models
- [ ] STR-14 — View agent suggestions
- [ ] STR-15 — Accept compiler suggestions
- [ ] STR-16 — Dismiss or defer suggestions
- [ ] STR-17 — View proposed function boundaries
- [ ] STR-18 — Apply proposed boundary
- [ ] STR-19 — Dismiss proposed boundary
- [ ] STR-20 — Enable/disable autopilot
- [ ] STR-21 — Distinguish single-model, agreed and accepted knowledge; count agreed only
- [ ] STR-22 — Display proposed function end, cut bytes, reason and remaining bytes; separate compiler suggestions from general suggestions

## 9. Compilers and compilation profiles (57)

Sources: steering.js, compiler-groups.js, project.js, index.html (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] CMP-01 — Display current compiler
- [ ] CMP-02 — Display compiler arguments
- [ ] CMP-03 — Display profiles by address range
- [ ] CMP-04 — Group by compiler and arguments
- [ ] CMP-05 — Group by compiler family
- [ ] CMP-06 — Group by address range
- [ ] CMP-07 — Sort by range count
- [ ] CMP-08 — Sort by verification status
- [ ] CMP-09 — Sort by ascending or descending address
- [ ] CMP-10 — Sort by compiler name
- [ ] CMP-11 — Change compiler manually
- [ ] CMP-12 — Edit flags manually
- [ ] CMP-13 — Restore default flags
- [ ] CMP-14 — Assign compiler to specific ranges
- [ ] CMP-15 — Remove range configuration
- [ ] CMP-16 — Revert previous configuration
- [ ] CMP-17 — Automatically apply proven compiler changes
- [ ] CMP-18 — Find better configurations
- [ ] CMP-19 — Limit search to flag variations
- [ ] CMP-20 — Limit search to profiles already used
- [ ] CMP-21 — Retest completed functions
- [ ] CMP-22 — Automatically apply exact matches
- [ ] CMP-23 — Start and stop comparisons
- [ ] CMP-24 — Track comparison progress
- [ ] CMP-25 — View completed function count
- [ ] CMP-26 — View improvements
- [ ] CMP-27 — View exact matches
- [ ] CMP-28 — View detailed results
- [ ] CMP-29 — Sort results by score, function or recency
- [ ] CMP-30 — View alternative profiles
- [ ] CMP-31 — Apply individual improvement
- [ ] CMP-32 — Apply improvements in bulk
- [ ] CMP-33 — Handle stale results
- [ ] CMP-34 — Compare profile with default profile
- [ ] CMP-35 — Test matched functions against default profile
- [ ] CMP-36 — Test nonmatching functions
- [ ] CMP-37 — Track and stop profile tests
- [ ] CMP-38 — View failure groups
- [ ] CMP-39 — Apply verified matches
- [ ] CMP-40 — Navigate to affected functions
- [ ] CMP-41 — Recheck configurations
- [ ] CMP-42 — Show mutually exclusive search scope options and dynamic summary
- [ ] CMP-43 — Show eligibility, function queue and current combination progress, saved/best scores and phase-specific status
- [ ] CMP-44 — Reconnect comparison job and retain partial results on stop or failure
- [ ] CMP-45 — Move only verified exact matches to default in inline profile cleanup and report busy/shared-address skips
- [ ] CMP-46 — Replace default profile while preserving necessary overrides and rescoring saved attempts
- [ ] CMP-47 — Show compatibility verdicts including empty population and stale input cases
- [ ] CMP-48 — Recheck selected nonmatches before saving exact matches and report skipped busy functions
- [ ] CMP-49 — Limit displayed alternative candidates and gate apply on score improvement or exactness
- [ ] CMP-50 — Preserve result sort, expanded rows and scroll during refresh
- [ ] CMP-51 — Apply all eligible improvements across filters and continue after individual errors
- [ ] CMP-52 — Display exact verification labels and fallback reasons, default/family badges and empty profile list variants
- [ ] CMP-53 — Display temporary removed ranges and restore compiler without restoring reopened matches
- [ ] CMP-54 — Show survey phase, alternate compiler stretches and latest twenty checks
- [ ] CMP-55 — Refresh compiler checks with summary polling and cached function lists; clear flags when compiler changes
- [ ] CMP-56 — Close profile menu and restore summary focus on action or Escape
- [ ] CMP-57 — Report switched fork source files and those retaining prior compiler to preserve matches

## 10. Project settings, saves and export (26)

Sources: steering.js, home.js, project.js (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] PST-01 — Limit scope to game's own code
- [ ] PST-02 — Extend scope to whole program, automatically analysing previously unanalysed code when available while preserving existing matches, notes and names
- [ ] PST-03 — Analyze unanalysed functions
- [ ] PST-04 — Reimport game
- [ ] PST-05 — Recheck existing functions
- [ ] PST-06 — Configure save folder
- [ ] PST-07 — Choose save folder with native picker
- [ ] PST-08 — Remember save folder
- [ ] PST-09 — Manually save progress
- [ ] PST-10 — Remove project while retaining files
- [ ] PST-11 — Remove project and files
- [ ] PST-12 — Confirm deletion
- [ ] PST-13 — Export source code
- [ ] PST-14 — Track export
- [ ] PST-15 — Open project folder from source/export dialog
- [ ] PST-16 — Measure matches with objdiff for forks
- [ ] PST-17 — Rebuild and compare game for supported projects
- [ ] PST-18 — Display prior export time, path, C function counts and new matches since export
- [ ] PST-19 — Distinguish successful export from identical rebuild and show last diagnostic
- [ ] PST-20 — Copy rebuild command after identical export
- [ ] PST-21 — Notify export outcome after dialog closes
- [ ] PST-22 — Display fork source origin and rebuild comparison including end-padding variant
- [ ] PST-23 — Reimport via native file picker and confirmation, with progress and retained-match result
- [ ] PST-24 — Save closest unmatched attempts for forks separately from normal progress
- [ ] PST-25 — Preserve save form per project and ignore results for departed project
- [ ] PST-26 — Explain scope without-source, unanalysed and assembly distinctions and display code size and folder metadata

## 11. Collaboration (30)

Sources: project.js, agents.js (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] COL-01 — Create room
- [ ] COL-02 — Share via Cloudflare tunnel
- [ ] COL-03 — Share via custom address
- [ ] COL-04 — Select port
- [ ] COL-05 — Suggested network addresses
- [ ] COL-06 — Private/public visibility
- [ ] COL-07 — Require approval for new members
- [ ] COL-08 — Generate invite link
- [ ] COL-09 — Copy invite link
- [ ] COL-10 — Rotate invite link
- [ ] COL-11 — Stop sharing
- [ ] COL-12 — List members
- [ ] COL-13 — Approve member
- [ ] COL-14 — Decline member
- [ ] COL-15 — Remove member
- [ ] COL-16 — Join room by invitation
- [ ] COL-17 — Set participant name
- [ ] COL-18 — Select local game copy
- [ ] COL-19 — Confirm legal ownership
- [ ] COL-20 — Reconnect with new link
- [ ] COL-21 — Display connection status
- [ ] COL-22 — Leave room
- [ ] COL-23 — View remote agents
- [ ] COL-24 — Handle collaboration errors
- [ ] COL-25 — Restore previously shared room while keeping members and distinguish tunnel/address restart behavior
- [ ] COL-26 — Display member online state, agent names, matched counts and up to three working functions
- [ ] COL-27 — Refresh host/guest room panels at distinct intervals and preserve focused input
- [ ] COL-28 — Validate invitation shape and participant name with contextual feedback
- [ ] COL-29 — Cover guest project during waiting, exclusion and synchronization, then refresh map
- [ ] COL-30 — Display public room address and invite-link landing page with instructions and upstream application link (retained server page)

## 12. Community projects and forks (22)

Sources: project.js (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] FRK-01 — Public decompilation repository-entry page (no browsable catalog in the current GUI)
- [ ] FRK-02 — Import from supported HTTPS Git repository URL
- [ ] FRK-03 — Inspect repository
- [ ] FRK-04 — Display project's AI policy
- [ ] FRK-05 — Confirm fork conditions
- [ ] FRK-06 — Create local fork
- [ ] FRK-07 — Identify required files
- [ ] FRK-08 — Select local game file for fork setup
- [ ] FRK-09 — Use local path
- [ ] FRK-10 — Search ROM library
- [ ] FRK-11 — Set up and build project
- [ ] FRK-12 — Build with files already in place
- [ ] FRK-13 — Check project
- [ ] FRK-14 — Retry project check
- [ ] FRK-15 — Create source files for uncovered functions
- [ ] FRK-16 — Initial progress measurement with objdiff
- [ ] FRK-17 — Validate supported HTTPS repository address formats with contextual reasons
- [ ] FRK-18 — Distinguish loading, missing, unreadable and AI-policy variants and conditional consent
- [ ] FRK-19 — Display layout, version, expected path and valid original ROM hashes
- [ ] FRK-20 — Preserve typed ROM path on library search and ignore stale search results
- [ ] FRK-21 — Offer retry setup when verified ROM already exists in project
- [ ] FRK-22 — Provide manual setup steps, copyable terminal command and optional README excerpt

## 13. Agent and model configuration (30)

Sources: pages.js, agents.js (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] MDL-01 — List agent applications
- [ ] MDL-02 — Automatically detect applications
- [ ] MDL-03 — Manually refresh detection
- [ ] MDL-04 — Install supported applications
- [ ] MDL-05 — Access application documentation
- [ ] MDL-06 — List configured accounts
- [ ] MDL-07 — Add account
- [ ] MDL-08 — Use existing configuration directory
- [ ] MDL-09 — Rename account
- [ ] MDL-10 — Remove account and stop its agents
- [ ] MDL-11 — View configuration directory
- [ ] MDL-12 — View account usage information
- [ ] MDL-13 — List API endpoints
- [ ] MDL-14 — Create endpoint
- [ ] MDL-15 — Edit endpoint
- [ ] MDL-16 — Remove endpoint
- [ ] MDL-17 — Select API provider
- [ ] MDL-18 — Configure model name
- [ ] MDL-19 — Configure API address
- [ ] MDL-20 — Configure API key
- [ ] MDL-21 — Forget saved API key
- [ ] MDL-22 — Configure endpoint name
- [ ] MDL-23 — Configure context size
- [ ] MDL-24 — Configure maximum concurrent sessions
- [ ] MDL-25 — Show removed accounts' recorded usage
- [ ] MDL-26 — Copy account-specific sign-in command and retain login files on removal
- [ ] MDL-27 — Show application version, default model, offered models and prerequisite variants
- [ ] MDL-28 — Populate model and API address when changing provider preset
- [ ] MDL-29 — Display eight existing API provider presets and distinct global/compact form defaults
- [ ] MDL-30 — Refresh agent detection at 1.5-second intervals and rerender when complete

## 14. Prompts, tools and MCP (31)

Sources: prompt-settings.js, tool-settings.js, tool-catalog.js, pages.js (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] MCP-01 — Configure global prompts
- [ ] MCP-02 — Configure per-agent prompts
- [ ] MCP-03 — Inherit global values
- [ ] MCP-04 — Override individual prompts
- [ ] MCP-05 — Preview prompt
- [ ] MCP-06 — Include project and continuation context
- [ ] MCP-07 — MCP tool catalog
- [ ] MCP-08 — View tool schemas
- [ ] MCP-09 — View tool usage statistics
- [ ] MCP-10 — Refresh usage statistics
- [ ] MCP-11 — Globally enable/disable optional tools
- [ ] MCP-12 — Disable additional tools per agent
- [ ] MCP-13 — Protect required core tools
- [ ] MCP-14 — Inherit global tool policy
- [ ] MCP-15 — Select project for manual connection
- [ ] MCP-16 — Create manual MCP connection
- [ ] MCP-17 — View connection information
- [ ] MCP-18 — View existing connections
- [ ] MCP-19 — Refresh manual connections
- [ ] MCP-20 — View tools available for connection
- [ ] MCP-21 — Restore built-in or global prompt defaults
- [ ] MCP-22 — Show placeholder guidance and disable inherited prompt editing
- [ ] MCP-23 — Apply tool presets per scope
- [ ] MCP-24 — Display enabled tool count and definition character totals
- [ ] MCP-25 — Display per-task call counts and tool parameter details
- [ ] MCP-26 — Revoke manual MCP connection
- [ ] MCP-27 — Show one-time bearer configuration and copyable client instructions
- [ ] MCP-28 — Display local MCP server transport, port and copyable URL
- [ ] MCP-29 — Enumerate all four global prompt fields and two task-specific per-agent fields
- [ ] MCP-30 — Validate prompt length, allowed placeholders and literal instruction text
- [ ] MCP-31 — Expose the four named tool presets and protect five mandatory tools

## 15. Toolchain management (21)

Sources: pages.js, project.js, home.js (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] TLS-01 — Compiler and tool catalog
- [ ] TLS-02 — Filter by category
- [ ] TLS-03 — Display category counts
- [ ] TLS-04 — Display installation status
- [ ] TLS-05 — Install toolchains
- [ ] TLS-06 — Install required compilers in bulk
- [ ] TLS-07 — Consent to proprietary tools
- [ ] TLS-08 — Configure local toolchain
- [ ] TLS-09 — Add multiple local installations
- [ ] TLS-10 — Select installation directory
- [ ] TLS-11 — Validate local installation
- [ ] TLS-12 — Remove registered installation
- [ ] TLS-13 — Prepare Linux VM
- [ ] TLS-14 — Check Linux runner
- [ ] TLS-15 — Display proprietary, platform and Linux VM toolchain metadata
- [ ] TLS-16 — Offer Install again for changed uninstalled packages and show unsupported state
- [ ] TLS-17 — Display local build, verification and abbreviated path with full path tooltip
- [ ] TLS-18 — Register local copies through inline focused form with consent, validation and job feedback
- [ ] TLS-19 — Show conditional Linux runner card by category with readiness reason
- [ ] TLS-20 — Distinguish single installation dialog, bulk notification flow and import-time installation
- [ ] TLS-21 — Report bulk compiler draft-test results after installation

## 16. Global settings and updates (31)

Sources: pages.js, base.js, index.html (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] SET-01 — Functions per session
- [ ] SET-02 — Maximum project budget
- [ ] SET-03 — Automatic autopilot after import
- [ ] SET-04 — Application appearance
- [ ] SET-05 — Configure ROM library
- [ ] SET-06 — Disable ROM library
- [ ] SET-07 — Display installed version
- [ ] SET-08 — Manually check updates
- [ ] SET-09 — Automatically check updates
- [ ] SET-10 — New-version notification
- [ ] SET-11 — Manually install update
- [ ] SET-12 — Defer update
- [ ] SET-13 — Automatically install updates
- [ ] SET-14 — Wait for idle agents before auto-update
- [ ] SET-15 — Switch GitHub branch
- [ ] SET-16 — Return to releases
- [ ] SET-17 — Confirm source switch
- [ ] SET-18 — Display update status
- [ ] SET-19 — Restart application
- [ ] SET-20 — Quit application
- [ ] SET-21 — Display and copy global project storage path
- [ ] SET-22 — Honor system theme and optional launcher system-theme override
- [ ] SET-23 — Display host platform, license, attribution and source links
- [ ] SET-24 — Hide update controls for development copies and show git pull guidance
- [ ] SET-25 — Display update source and short branch commit, manual-check status and conditional update action
- [ ] SET-26 — Show release or branch update details, optional notes/link and applicability reason
- [ ] SET-27 — Persist per-version/commit update deferral separately from ordinary dismissal
- [ ] SET-28 — Reconnect active update and reload only after version or build changes
- [ ] SET-29 — Show update installation and restart timeout failures
- [ ] SET-30 — Stop timers and display stopped overlay after explicit quit
- [ ] SET-31 — Distinguish frontend polling and backend update watcher cadence; auto-update busy condition includes starting/working helpers only

## 17. Synchronization and automatic behavior (17)

Sources: base.js, project.js, sidebar.js, map.js, agents.js, steering.js, deep-permuter.js (under `src/decompnet/app/static/`, JS under `js/`).

- [ ] SYN-01 — Automatically refresh projects
- [ ] SYN-02 — Refresh active agents
- [ ] SYN-03 — Refresh function claims
- [ ] SYN-04 — Refresh compile attempts
- [ ] SYN-05 — Refresh statistics
- [ ] SYN-06 — Periodically refresh full map
- [ ] SYN-07 — Incrementally refresh map
- [ ] SYN-08 — Refresh cross-project notifications
- [ ] SYN-09 — Refresh model costs
- [ ] SYN-10 — Refresh agent knowledge
- [ ] SYN-11 — Track long-running jobs
- [ ] SYN-12 — Reconnect to existing jobs
- [ ] SYN-13 — Stop polling when changing projects
- [ ] SYN-14 — Discard stale responses
- [ ] SYN-15 — Isolate results across projects and functions
- [ ] SYN-16 — Preserve log reading state
- [ ] SYN-17 — Limit concurrent refreshes

## Follow-up

Interface mapping, API contracts, state, synchronization, persistence, dependencies, tests and packaging remain separate audit tasks. Expand this checklist when those audits reveal additional behavior. Preserve the existing Python backend and existing tests.
