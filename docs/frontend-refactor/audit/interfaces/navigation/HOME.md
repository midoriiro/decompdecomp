# Home

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:67–163; js/home.js:5–740; js/project.js (platform status); js/sidebar.js (project colors and navigation).

## Static structure

- bridgesNotice: conditional notice listing removed legacy MCP bridges; Dismiss persists bridges_removed_seen (may reappear if save fails).
- Hero: Matching decompilation introduction, supported-game description, three explanatory steps (Drop your game, Free matches first, Agents do the rest).
- Privacy statement: game stays local; AI provider sees code/assembly worked on.
- Quick start cards: Continue a public decomp (#/catalog), Try the demo (demoBtn), Join a team (joinBtn).
- recent / projects: Your projects cards, hidden when empty; returning layout when projects exist.

## Import area (drop)

| State | DOM anchor | Controls and contents |
| --- | --- | --- |
| Idle | dropIdle | Hidden multiple file input file; clickable/keyboard (Enter/Space) drop zone; drag highlight; platform row N64, PS1, PS2, PS4, PSP, GameCube, Wii, PC, Xbox, DS, GBA; conditional recommended/beta legend; pathPick |
| Selected | dropPicked | romFile, romTitle, romFacts, romStatus; ownership consent; compilerPick, compilerNote, allAccept, scopePick, importOptions, mwAccept; analyse, cancelPick |
| Busy | dropBusy | Spinner, busyTitle, busyStep, busyTime (elapsed after 3s), impUp upload progress, impWork analysis progress, collapsible jobLog |
| Error | dropError | errName, errMsg, collapsible errLog with trace; errBack, errCopy, errLogLink, upstream Report it link |

Folder drop redirects to path dialog with explanation. Multiple files select one game plus compatible sidecars (Windows PDB/MAP; PS4 functions.jsonl). Unsupported formats show specific error toasts; invalid file does not enter selected state. Native file/folder path pickers allow typing, disable during request, dispatch input on result and show errors.

## Selected-game variants and validation

- N64 facts: game code, region, size, format, entry, guessed IDO or GCC/KMC. Other platforms: platform, format, size, game ID or entry/from disc, project layout, compatible symbol files if any.
- Recommended/beta status and feedback link; PC folder/DLL guidance and romByPath action when applicable.
- Compiler choice depends on platform, architecture, toolchains and install status; options may be grouped, disabled or automatic. ROM disc image may hide selection and explain automatic detection. Missing compiler note and optional install-all consent; proprietary consent not preselected.
- Scope only where library code can be excluded; defaults to game rather than whole program. Backend-provided platform-specific choices in importOptions (e.g. Xbox link-time code generation).
- Ownership required; missing proprietary pack consent required where shown; platform import_error disables start. Cancel resets selection. Install pack before import when required.
- Upload progress switches to analysis job; latest log line shown as step, elapsed timer cleared at finish. Success refreshes project list and routes to project; failure persists details, allows full log retrieval, report copy and retry.

## Existing project cards

Normal cards: platform, last activity, color, title, game code/region/compiler or fork origin/version/setup state, progress bar, percentage and matched/total C functions. Progress error displayed in metadata/tooltip. Missing folder: error and Remove project action (record-only deletion). Broken project: unknown platform marker and failure reason, still a link. Returning layout puts existing projects first. Initial project fetch failure uses cached list.

## Related interfaces

[IMPORT_PATH](../project-management/IMPORT_PATH.md), [RESTORE](../project-management/RESTORE.md), [REMOVE_MISSING_PROJECT](../project-management/REMOVE_MISSING_PROJECT.md), [JOIN_ROOM](../collaboration-and-forks/JOIN_ROOM.md), [PUBLIC_DECOMPS](PUBLIC_DECOMPS.md), [INSTALL_TOOLCHAIN](../compilers/INSTALL_TOOLCHAIN.md), [SHARED_DIALOG](../application/SHARED_DIALOG.md). Related parity: IMP-01–29, PRJ-24, FRK-02, COL-16. Backend-driven option enumeration and runtime verification remain pending.
