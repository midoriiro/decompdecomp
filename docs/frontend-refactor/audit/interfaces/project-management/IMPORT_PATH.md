# Local file or folder import

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: js/home.js:584–614; index.html (pathPick, dropBusy, dropError).

## Entry and purpose
Home pathPick or folder dropped onto import area (optional explanation why path import is needed). Dialog title Use a file or folder on this computer. Reads large disc images or Windows game EXE/folder in place rather than uploading through browser; finds own DLLs and reports included/excluded ones.

## Form
| Anchor | Control / behavior |
| --- | --- |
| ppPath | Manual path input, monospace, example /home/me/games/my-game.iso |
| data-pick=file | File…; native picker Your copy of the game |
| data-pick=folder | Folder…; native picker The game's folder |
| ppScope | Conditional when any console sets_aside; game's own code default vs whole program, library/middleware exclusion explanation |
| ppOwn | Unchecked ownership and personal-use consent |
| ppGo | Start decompiling, disabled until consent |
| data-close | Cancel closes dialogue |

Native picker disables its button, fills field and dispatches input when path returned; cancel leaves value unchanged, failure toast, button reenabled. Start trims path; blank returns without request. Closes dialog then runImport with confirmed=1, encoded path and optional scope. Analysing your game… and existing home busy/error/result states, see [HOME](../navigation/HOME.md). No compiler selection at this stage because game not yet identified.

Parity: IMP-04–05, IMP-11, IMP-16, IMP-18–23, IMP-30.
