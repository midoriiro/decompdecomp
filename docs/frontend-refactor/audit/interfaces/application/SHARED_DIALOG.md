# Shared dialog container and overlays

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: index.html:622–629; js/steering.js:1–82; js/base.js (copyText).

dialog overlay hidden, drawer-card narrow role=dialog aria-modal=true aria-labelledby=dialogTitle, header title and accessible Close button data-close, dialogBody. dialog() replaces content, clears cached HTML, sets S.dialogKind, opens and wires copy controls. Opening stores previous focus if hidden, body locked, focuses first visible input/textarea/select or close if focus outside. Backdrop or data-close closes. Restore connected visible previous element; unlock only when both generic dialog and function inspector closed. Closing inspector releases claim and clears selection. closeAll closes both. No explicit Tab focus trap in inspected handler.
Escape priority launcher, notification center, generic dialog, function inspector. Enter/Space activate nonbutton role=button; j/k navigate inspector, / focuses function search (routes Functions when needed); typing fields and modifier keys exempt from navigation shortcuts. cmdBox code plus Copy, clipboard write changes text to Copied for 1500ms. Other copyText helper supports asynchronous ClipboardItem and writeText fallback. Native confirmations and pickers belong to domain-specific workflows. Shared job UI: [JOB_PROGRESS](JOB_PROGRESS.md).
Parity: NAV-18–19, NAV-27.

Native host variants and common file selection: [NATIVE_DIALOGS](NATIVE_DIALOGS.md).
