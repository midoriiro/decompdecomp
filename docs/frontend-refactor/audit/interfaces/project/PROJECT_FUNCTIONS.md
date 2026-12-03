# Project — Functions

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:286–308; js/function.js:324 onward; js/project.js (setTab/openProject); js/steering.js (togglePrio).

## Controls and list

- fnSearch: search by function name and hexadecimal address; fork source file included, ROM segment searched only if no name/address results among filtered rows; placeholder includes / shortcut. Search resets visible row limit; no autocomplete/spellcheck.
- fnFilter: All, To do, Working, Tried, Matched, Polished, ★ First; each has count and selected radio state. First and star column/hint only when priorities supported; fallback to All when unavailable.
- starHint: agents take starred functions before others.
- fnRows: focusable rows; click or Enter opens inspector; selected function highlighted. Star button toggles priority independently without opening inspector; aria-pressed, label/title, filled/empty star. Available for eligible open functions or already starred rows.
- fnShown and fnMore: displayed count or shown/total; Initially 200 rows; Show more adds 500 rows and hides at end. Empty search and no-starred-functions messages distinct.

## Table columns

| Column | Sort key | Display |
| --- | --- | --- |
| ★ | none | Conditional priority button |
| Address / File | vram (map index i) | Hex address or source unit for fork |
| Function | name | Symbol name |
| Instructions | insns | Instruction count |
| Best | best | 100% for match; otherwise shared floored score percentage (see [FUNCTION_INSPECTOR](../function-inspector/FUNCTION_INSPECTOR.md)) or dash if no best |
| Tries | attempts | Compile attempts, zero when none |
| Last improved | last_improved | Relative date of last best-score improvement; exact timestamp tooltip |
| Last checked | last_checked | Relative date of last candidate check including errors; exact timestamp tooltip |
| Status | status | Status rank |

Click sortable header to sort; repeated click reverses direction. New numeric/score/date sort descending, other columns ascending; tie-break by map index in the current direction. Initial sort map index ascending. Status ascending: working, tried, to do, matched (including polished), set aside (including not C). Missing date shows Never; relative dates in seconds/minutes/hours/days. Sorted/descending styling. Relative dates refreshed every 15 seconds on visible Functions view without rebuilding rows. Status variants: to do, tried, working (agent name when known), matched (matched-by tooltip), polished, set aside, not C. Search and filter changes reset limit; project opening resets query/filter/limit.

Related parity: FNC-01–12, FNC-16–17, FNC-35–38. See [FUNCTION_INSPECTOR](../function-inspector/FUNCTION_INSPECTOR.md).

Additional parity: FNC-45–48. Existing regression: tests/test_gui.py (search name/address before segment).
