# Local toolchain copies

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: js/pages.js:176–195,198–238; app.css:1065–1070.

## Registered copies

Each t.copies row shows checkmark, build or your copy fallback, optional verification text, path abbreviated to last three components (both slash types), full path tooltip, Remove action with id and folder. Multiple copies possible. Remove disables button, POST /api/toolchain/remove with id/folder, reload state/catalog; error toast and reenable. No explicit confirmation in inspected handler. Registration removal, not a UI action to delete source files.

## Inline registration form

Choose your folder (not installed) / Add a copy (installed) appends local-form inside card; one form per card. Text input name=folder, spellcheck false, Windows Visual Studio example, label allows actual folder or parent; focus on open. This is manual path entry, no native picker in this form. Proprietary only: unchecked accept checkbox, explains reads user's own copy in place, never copies/uploads. Use this folder submit, Cancel removes form. Empty trimmed path refocuses input without submission; unchecked required consent gives error toast. Submit disabled during job, inline pre.joblog revealed, Checking your folder; POST /api/toolchain id, folder, accept_license:true; followJob; success toast Your copy is set up. and reload; failure log, reenable submit. Preserve form/error states; no new install mechanism proposed.

Parity: TLS-08–12, TLS-17–18. Related [COMPILERS_TOOLS](COMPILERS_TOOLS.md).
