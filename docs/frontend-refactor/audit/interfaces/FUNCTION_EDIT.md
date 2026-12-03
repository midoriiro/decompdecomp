# Function inspector — Edit

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:572–586; js/function.js (highlightAsm, highlightC, refreshFn, setEditor, paintEditor, tryIt, giveBack).

## Editor

| Anchor | Contents |
| --- | --- |
| fnAsm | Target assembly from game; address, opcode, labels and comment styling |
| fnSrcKind | Matching C / Best attempt so far / Latest attempt / In the source now (fork) / Machine draft (m2c) / No C yet |
| copySrc | Copies current textarea contents, Copied toast |
| editor, fnSrc, fnEdit | Highlighted pre over editable textarea; C keywords/types, numbers and comments; horizontal/vertical scroll synchronization; no spelling/autocomplete/autocapitalize |
| tryBtn, tryHint | Compile and compare; Ctrl+Enter or Cmd+Enter |
| tryMsg | Busy/result/error feedback |

Missing source on unmatched function initialized with write-function comment; input marks dirty, periodic detail refresh preserves dirty text. Tab inserts four spaces unless Shift held; repaint syntax overlay and synchronize scroll. Changing function resets dirty state and result message.

## Compilation lifecycle

No operation when name/source missing, whitespace-only source or button disabled. Disable button during /api/try and show Compiling…; always reenable afterward. Exact match: clear local manual claim, Byte-identical saved and credited to you message, match toast. Nonmatch: retain manual claim; show first result line or score. Compile error: show failure and up to eleven following diagnostic lines. API failure: error message. Successful request clears dirty/diff cache, selects latest, refreshes detail; when score exists switches to Diff. Manual claim is associated with compile attempt (not simply opening editor); giveBack releases when moving away or closing inspector. Release errors ignored by existing UI.

Parity: FNC-22, FNC-25–30, FNC-35, FNC-40–41. 
