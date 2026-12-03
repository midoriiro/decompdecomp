# Compare profile matches with default

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/steering.js:692–718, renderCompilerParts, profile stop handler.

Entry non-default profile action menu only in Compiler + arguments grouping, non-fork. Compare all matches with default action disabled while that group's comparison runs. Uses profile from first range (toolchain, flag_list or whitespace split flags). POST /api/compiler/cleanup slug/profile. Opens group, keeps state keyed by slug and group ID.
Inline progress inside profile disclosure: Only exact byte matches move to the project default. Drafts and non-matches keep their settings. Status initially Comparing matched functions against the default…, then last job log line or fallback. Progress max total or 1, value done if available else indeterminate. Stop button cancels associated job. Other group actions use separate [COMPILER_PROFILE_TEST](COMPILER_PROFILE_TEST.md).
Completion message: N moved to default · N kept their settings · N busy/shared-address skips · N comparisons; toast on same project (match style if changed). Error message in card. Finish clears running, rerenders and reloads compiler answer when same slug. This is a mutating cleanup, not a read-only test.

Parity: CMP-34, CMP-37, CMP-45.

Menu behavior common to all four profile actions: close menu and focus its summary before dispatch; outside click closes, Escape closes and restores focus (js/steering.js:483–486,927–938; tests/gui_compiler_groups.js:59–78). Additional parity: CMP-56.
