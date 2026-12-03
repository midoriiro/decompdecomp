# Function inspector — Diff

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:562–571; js/function.js (showFnTab, setWhich, refreshFn, renderDiff, loadDiff, insnHtml).

## Controls and display

- diffWhich: Latest attempt / Best attempt; latest label becomes In the source now for forks. Selector shown on Diff when function not matched and best differs; best initially selected in that case, latest otherwise. Explicit selection retained on refresh.
- diffSum: attempt kind (Matching C, Best attempt, Latest attempt, In the source now), percentage, raw score if available, identical target instruction count, byte-identical only for 100% and score zero; legend operands/different/moved.
- diff: target and candidate side by side, target instruction numbering, difference marker, mnemonic styling, changed operand tokens highlighted, explanatory tooltips.
- diffProblems: list of reported problems, cleared on new render.

| Marker | Meaning |
| --- | --- |
| space | Identical |
| r | Registers differ |
| s | Stack offset differs |
| i | Operand differs |
| vertical bar | Different instruction |
| less-than | Missing in candidate |
| greater-than | Extra in candidate |
| o | Moved instruction |

## Folding and states

Runs of more than ten identical instructions are folded with contextual rows (three at internal boundaries, no leading/trailing context at the outer edge). Entirely identical diff is not folded. Clicking the fold button reveals the hidden rows and removes the button: no manual refold control exists. Loading text Compiling… when no existing diff; no attempt message, server message, compile failure with error log, API failure, matching and partial results. Cache key includes function, selected attempt, number of scores and status; errors clear cache, response checked against current function detail. Preserve existing behavior without implying new refold feature.

Parity: FNC-20–24, FNC-16. Existing tests: tests/gui_function.js verifies selector/default/request behavior.
