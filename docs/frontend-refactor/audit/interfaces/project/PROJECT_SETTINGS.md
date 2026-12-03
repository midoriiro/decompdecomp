# Project — Settings

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:382–479; js/steering.js:380 onward; js/compiler-groups.js.

## Compiler panel

compilerPanel visible only if project exposes compilers. compilerState, compilerAnswer (default profile disclosure and function links), compilerParts, compilerWaiting. Profile groups and range verification details preserve disclosure state within project.

- compilerViewControls when ranges exist: Group by Compiler + arguments / Compiler family / Address ranges; Sort Most ranges / Verification status / Address ascending / Address descending / Compiler name.
- Profile and range entries: compiler, arguments, address ranges, function links/counts, verification status/details, previous configurations, Remove range, Revert. Removal that invalidates matches can require native confirmation; reopen affected functions retaining best C. Error feedback and busy state.
- Per-profile action menu (where available): Compare all matches with default, Test this profile as default, Replace default with this profile, Test all non-matches. Inline comparison status, progress and Stop; separate [COMPILER_PROFILE_TEST](../compilers/COMPILER_PROFILE_TEST.md) dialog.
- compilerWaiting: suggestions with Use/Not now actions; autoAdjustRow/autoAdjust: apply proven compiler changes automatically, revert checkbox on request failure.

## Find better compiler settings

installedCompilerTest disclosure (hidden for forks), compilerRunState. Local saved-C tests, no AI tokens.
- compilerFlagsOnly and compilerUsedProfilesOnly mutually exclusive; compilerRetest optional; compilerAutoApply checked by default. compilerTestScope summarizes selection.
- testInstalledCompilers start/stop control; compilerTestError and busy/finished states.
- compilerProgress: eligibility scan and queue progress, current function, tested settings progress, saved match and best tested, finished/improved/exact counters linking to [COMPILER_RESULTS](../compilers/COMPILER_RESULTS.md), profile text. Preserve partial vs exact results and auto-apply semantics.

## Evidence and manual changes

- compilerHow / compilerEvidence: explanatory text, alternate compiler evidence, checks/status/reasons/ranges, Check again now (disabled while checking).
- Change the compiler yourself disclosure: setTcWhat, setTc, setFlagsRow/setFlags, setRanges (optional address ranges), setTcSave, setTcReset (Default flags), setTcLog. Full project and range changes differ; job progress/error, save disabled during request. Flags/reset/auto-adjust/evidence hidden for forks.

## Other panels

| Panel | Anchors | Contents / variants |
| --- | --- | --- |
| What this project covers | scopePanel, scopeSeg, scopeWhat, unanalysedRow, unanalysedGo, scopeLog | Conditional fork scope; game's own code vs whole program, excluded library/middleware counts, Analyse N unanalysed functions, disabled controls and job feedback |
| About this project | projFacts, folderBtn | Platform/game/version or game code and project metadata; open local folder |
| Reimport | reimportGame, reimportBtn, reimportWork, reimportLog | Conditional support; native file picker, ownership and destructive-impact confirmation, stops helpers; keeps matches only when target bytes unchanged, preserves notes/settings, progress/log/error |
| Save your progress | savePanel, saveTitle, saveState, saveAbout, saveAboutFork, saveFolder, saveGo, saveLog | Ordinary progress folder vs fork closest attempts in best/; remembered folder, native picker, empty-path default, Save now, saved time and result log |
| Remove project | deleteBtn | Danger zone; opens [REMOVE_PROJECT](../project-management/REMOVE_PROJECT.md), keep/delete folder choice |

Related parity: CMP-01–41, PST-01–12, PRJ-05, PRJ-14. See [COMPILER_PROFILE_TEST](../compilers/COMPILER_PROFILE_TEST.md), [COMPILER_RESULTS](../compilers/COMPILER_RESULTS.md), [SHARED_DIALOG](../application/SHARED_DIALOG.md).

Detailed workflows: [REIMPORT_PROJECT](../project-management/REIMPORT_PROJECT.md), [SAVE_PROJECT](../project-management/SAVE_PROJECT.md).

Detailed compiler workflows: [COMPILER_COMPARISON](../compilers/COMPILER_COMPARISON.md), [COMPILER_RESULTS](../compilers/COMPILER_RESULTS.md), [COMPILER_PROFILE_COMPARE](../compilers/COMPILER_PROFILE_COMPARE.md), [COMPILER_PROFILE_TEST](../compilers/COMPILER_PROFILE_TEST.md).

## Profile verification details
Source: js/steering.js:388–576,650–685,838–907.

Default profile disclosure: Default badge, flags or No arguments, function count and clickable names with status tooltip. Empty messages distinguish zero default functions and details supplied by build. Family group with multiple profiles including default uses Includes default badge and argument-profile count. Range details: file when available, count, Remove, function links; verification reason from backend said or fallback.

| State | Label | Fallback reason |
| --- | --- | --- |
| confirmed | checked | its neighbours agree |
| quirk | doubtful | its neighbours don't agree: it may be one function's quirk |
| checking | being checked | the app tries its neighbours with that compiler |
| waiting | waiting | agents try its neighbours when they take them |
| empty | not checked yet | none |

Removed range appears temporarily with removed label and Revert until subsequent unrelated redraw. Revert restores previous compiler/flags but reopened functions stay open; no restoration of previous matches. Changing selected compiler clears flags; blank flags use defaults. Whole-project fork change follows a job and reports N source file(s) built with it now; optional N file(s) kept theirs (their matches need it). Refresh overview, settings and map after completion (js/steering.js:565–575).

Evidence shows survey running/last run/not run/no map, counts tried and confirmed, alternate compiler stretches and up to 20 newest checks, verification status/ranges/compiler/reason. While checking, poll every 5s with summary=1, reuse cached default/range function lists; fetch full answer after checking ends. Discard response if project/tab changed. Check again now initiates survey. Scope text distinguishes without-source functions counted but not available to agents, unanalysed code and hand-written assembly. Choosing The whole program automatically analyses previously unanalysed code when available, creates its source files and remeasures the project, preserving existing matches, notes and names. The separate Analyse action can bring this code in without changing the selected scope. If it brings no code in, the user sees an error-style notification referring to the project feed (js/steering.js:423–471; repository-relative src/decompnet/app/forkengine.py:922–956). About facts include code bytes and folder, repository/layout for forks.

Additional parity: CMP-52–55, PST-26.

Profile action menu closes and restores summary focus before routing any of the four actions; click outside closes it, Escape closes and restores focus (js/steering.js:483–486,927–938). Additional parity: CMP-56–57.
