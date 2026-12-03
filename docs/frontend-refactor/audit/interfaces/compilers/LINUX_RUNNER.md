# Prepare or check Linux compiler runner

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/pages.js:240–250; js/base.js:114–196.

Entry conditional Local Linux compiler runner card in [COMPILERS_TOOLS](../global-settings/COMPILERS_TOOLS.md). Ready or reason from backend, Check Linux runner / Prepare Linux runner both call prepareLinuxVm. Dialog Prepare Linux compiler runner with tall linuxVmLog. Shared beginWork status Preparing local Linux runner…, indeterminate progress, POST /api/linux-vm empty body, follow job. On success reload state and renderTools, completion Linux runner ready. Failure inline error/log and Copy log when available; cleanup progress. No manual CPU/memory/network settings or explicit cancel-job control in this dialog.

Parity: TLS-13–14, TLS-19.
