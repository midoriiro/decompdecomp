# Fork setup — automatic

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/project.js:801–884.

Unready fork project panel; Looking at the project… while GET /api/fork/needs, inline error on failure. n.auto chooses automatic vs [FORK_MANUAL_SETUP](FORK_MANUAL_SETUP.md).
## Metadata
Repository (URL stripped protocol or made by decompdecomp), Layout (manifest: decompdecomp manifest; dtk: dtk-template (configure.py + ninja); configure: configure.py + ninja; splat: splat + make; objdiff: objdiff project; custom: its own setup; other raw), Version or dash, Game goes to path or see README, Original ROM SHA-1 (version) for each valid 40-hex hash. fsFolder Open project folder.
## Automatic form
Last step / Add your copy of the game; backend what/help. fsOwn legal ownership/personal use; fsGo Choose the game file… disabled until consent, native picker fills path and starts if selected. fsPath manual path, fsPathGo Use path requires consent (toast otherwise), nonempty trimmed path; POST /api/fork/setup slug/path/confirmed:true. fsBuild Just build if game already in place; POST same route slug only. Build may download project tools. fsLog, indeterminate Building project workbar. Shared run disables buttons/inputs, sets usingGame; follow job, success toast and loadNav/openProject; failure log, reenable, reapply consent.
## ROM search
fsFind Search ROM library, fsFound result, fsFindLog; POST /api/fork/find-rom slug and follow job; beginWork disables search. Ignore results after slug/token changed or usingGame. Found external path fills only empty field, status found version by SHA-1, confirm ownership then Use path; no automatic build. Verified ROM already in project clears path, fsBuild becomes primary Retry setup. No match shows reason/fallback. Error log if still current. Preserve manual path during search.

Parity: FRK-07–16, FRK-19–21.
