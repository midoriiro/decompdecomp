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
