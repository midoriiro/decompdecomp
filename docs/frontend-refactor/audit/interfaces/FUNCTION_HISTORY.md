# Function inspector — History

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:610–621; js/function.js (renderFnChart, refreshFn, noteAdd).

## Compilation history

fnChartWrap hidden with no scores. fnChart SVG plots every compile in order; 0/50/100% grid, point for score, step line for best score to date, failure crosses below zero, exact-match point, agent colors cycle through four classes. Each point tooltip contains agent, clock time, score / byte-identical / didn't compile. fnChartNote summarizes compile count, best percentage or exact match, failures and agent names. Responsive width read when rendered, redraw on inspector expansion. No separate tabular attempt list is present in this pane.

## Cross-references

fnXref displays conditional calls and called by groups using d.calls and d.called_by. Each reference is a button opening the referenced function; click strips suffix beginning at + before opening. Neither group rendered when empty. These are textual links, not a graph. Preserve both directions and navigation within inspector.

## Notes

fnNotes groups Your notes (agent === you) and Notes from agents; no heading for empty group. Rows show author, clock time and text.
noteText textarea and noteAdd action: note for next agents who claim function; trim and ignore empty; POST /api/note with project/function/text; clear input on success, toast and refresh; error toast on failure.

Parity: FNC-31–34, FNC-39, FNC-42–43. 
