# Function inspector — Set aside and reopen

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:544–552; js/function.js (refreshFn, fnBadge).

## Native reason prompt

Entry: More actions (fnActionsMenu) > Set aside: no C makes it (fnSetAside), only for open functions. Closes menu before native prompt. Prompt asks why no C makes the named function, optional reason; default hand-written assembly. Cancel returns without mutation; empty reason is allowed. Confirmation POST /api/setaside with slug/name/why, success toast, refresh detail and full map; errors toast. This is native prompt, not shared HTML dialog.

## Set-aside banner and reopen

fnAside shown when set_aside truthy; fnAsideWhy explains agents are not handed it and displays reason. Badge distinguishes set aside / not C for assembly status. Give it back to the agents (fnReopen) POST /api/reopen with slug/name; success toast, refresh detail and full map; errors toast. No separate reopen confirmation in inspected handler.

Parity: FNC-18–19, FNC-44. Related [FUNCTION_INSPECTOR](FUNCTION_INSPECTOR.md), [SHARED_DIALOG](SHARED_DIALOG.md).
