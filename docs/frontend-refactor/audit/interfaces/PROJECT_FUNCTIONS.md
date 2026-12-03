# Project — Functions

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:286–308; js/function.js:324 onward; js/project.js (setTab/openProject); js/steering.js (togglePrio).

## Controls and list

- fnSearch: search by function name, address or file; placeholder includes / shortcut. Search resets visible row limit; no autocomplete/spellcheck.
- fnFilter: All, To do, Working, Tried, Matched, Polished, ★ First; each has count and selected radio state. First and star column/hint only when priorities supported; fallback to All when unavailable.
- starHint: agents take starred functions before others.
- fnRows: focusable rows; click or Enter opens inspector; selected function highlighted. Star button toggles priority independently without opening inspector; aria-pressed, label/title, filled/empty star. Available for eligible open functions or already starred rows.
- fnShown and fnMore: displayed count or shown/total; Show more increases row limit and hides at end. Empty search and no-starred-functions messages distinct.

## Table columns

| Column | Sort key | Display |
| --- | --- | --- |
| ★ | none | Conditional priority button |
| Address / File | vram (map index i) | Hex address or source unit for fork |
| Function | name | Symbol name |
| Instructions | insns | Instruction count |
| Best | best | 100% for match; score percentage or dash |
| Tries | attempts | Compile attempts, zero when none |
| Last improved | last_improved | Relative date of last best-score improvement; exact timestamp tooltip |
| Last checked | last_checked | Relative date of last candidate check including errors; exact timestamp tooltip |
| Status | status | Status rank |

Click sortable header to sort; repeated click reverses direction. New numeric/score/date sort descending, other columns ascending; tie-break by map index. Sorted/descending styling. Relative dates refreshed every 15 seconds on visible Functions view without rebuilding rows. Status variants: to do, tried, working (agent name when known), matched (matched-by tooltip), polished, set aside, not C. Search and filter changes reset limit; project opening resets query/filter/limit.

Related parity: FNC-01–12, FNC-16–17, FNC-35–38. See [FUNCTION_INSPECTOR](FUNCTION_INSPECTOR.md).
