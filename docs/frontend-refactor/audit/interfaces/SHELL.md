# Application shell and navigation

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths below are relative to `src/decompnet/app/static/`.

Status: **draft / detailed audit pending**. Initial mapping only; not a validated or exhaustive interface inventory.

## Source anchors

index.html:16–66; js/base.js; js/sidebar.js

Related parity domains in [FEATURES.md](../FEATURES.md): NAV. Exact IDs to be mapped during detailed review.

## Initial scope

Sidebar, mobile bar, routes, project list/filter, New project menu, theme/update/quit actions. Audit responsive and keyboard states.

## Detailed review checklist

- [ ] Verify all static and dynamically generated elements, labels and hierarchy.
- [ ] Record all controls, data fields, actions and navigation entry/exit points.
- [ ] Record conditional variants, defaults, validation, disabled/loading/empty/error states.
- [ ] Record relevant keyboard/focus behavior and existing test references.
- [ ] Cross-reference parity IDs and identify missing items without changing existing IDs.
- [ ] Review findings and validate this interface before marking complete.
