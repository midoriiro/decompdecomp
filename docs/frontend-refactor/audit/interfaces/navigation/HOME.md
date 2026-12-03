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
- Compiler choice depends on platform, architecture, toolchains and install status; options may be grouped, disabled or automatic. ROM disc image may hide selection and explain automatic detection. Missing compiler note and optional install-all consent, checked by default only when none of the missing packs is proprietary. The optional bulk-install checkbox is independent of the required pack consent and does not gate Start decompiling.
- Scope only where library code can be excluded; defaults to game rather than whole program. Backend-provided platform-specific choices in importOptions (e.g. Xbox link-time code generation).
- Ownership required; missing proprietary pack consent required where shown; platform import_error disables start. Cancel resets selection. Install pack before import when required.
- Upload progress switches to analysis job; latest log line shown as step, elapsed timer cleared at finish. Success refreshes project list and routes to project; failure persists details, allows full log retrieval, report copy and retry.

## Existing project cards

Normal cards: platform, last activity, color, title, game code/region/compiler or fork origin/version/setup state, progress bar, percentage and matched/total C functions. Progress error displayed in metadata/tooltip. Missing folder: error and Remove project action (record-only deletion). Broken project: unknown platform marker and failure reason, still a link. Returning layout puts existing projects first. Initial project fetch failure uses cached list.

## Related interfaces

[IMPORT_PATH](../project-management/IMPORT_PATH.md), [RESTORE](../project-management/RESTORE.md), [REMOVE_MISSING_PROJECT](../project-management/REMOVE_MISSING_PROJECT.md), [JOIN_ROOM](../collaboration-and-forks/JOIN_ROOM.md), [PUBLIC_DECOMPS](PUBLIC_DECOMPS.md), [INSTALL_TOOLCHAIN](../compilers/INSTALL_TOOLCHAIN.md), [SHARED_DIALOG](../application/SHARED_DIALOG.md). Related parity: IMP-01–29, PRJ-24, FRK-02, COL-16. Runtime verification remains pending.

## Existing dynamic import options and compiler detection
Source: js/home.js:190–228,302–304,380–384,423–489; src/decompnet/consoles/xbox/__init__.py:55–58 (repository-relative); tests/test_gui.py:336–379.
The Xbox ltcg choice is Link-time code generation (/GL, /LTCG), with auto: Detect it from the program (recommended); on: The game was built with it: build units through a harness; off: The game wasn't: build every unit on its own. First option selected. PC 32-bit programs select the Visual C++ pack using Rich Header product/build data or linker version; 64-bit uses its dedicated pack (msvc2015 fallback). Early file drop loads state before identification, so compiler lists and PC pack table are available. Compiler choices filtered by executable target architecture; 32-bit programs do not offer x64-only compilers. All missing console compilers offered for ROM mode, and PS1/PS2/PSP for unidentified PlayStation disc; unsupported compiler options disabled.
Additional parity: IMP-34–36.
