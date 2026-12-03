# Close/quit confirmations

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths below are relative to `src/decompnet/app/static/`.

Status: **draft / detailed audit pending**. Initial mapping only; not a validated or exhaustive interface inventory.

## Source anchors

js/steering.js:83 onward; js/pages.js:411 onward

Related parity domains in [FEATURES.md](../FEATURES.md): NAV, SET. Exact IDs to be mapped during detailed review.

## Initial scope

Native close with active work versus explicit quit; keep working, stop and quit, cancel. Audit separate variants.

## Detailed review checklist

- [ ] Verify all static and dynamically generated elements, labels and hierarchy.
- [ ] Record all controls, data fields, actions and navigation entry/exit points.
- [ ] Record conditional variants, defaults, validation, disabled/loading/empty/error states.
- [ ] Record relevant keyboard/focus behavior and existing test references.
- [ ] Cross-reference parity IDs and identify missing items without changing existing IDs.
- [ ] Review findings and validate this interface before marking complete.
