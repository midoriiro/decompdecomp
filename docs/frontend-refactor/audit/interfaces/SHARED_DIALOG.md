# Shared dialog container and overlays

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths below are relative to `src/decompnet/app/static/`.

Status: **draft / detailed audit pending**. Initial mapping only; not a validated or exhaustive interface inventory.

## Source anchors

index.html:622–629; js/steering.js; js/base.js

Related parity domains in [FEATURES.md](../FEATURES.md): NAV. Exact IDs to be mapped during detailed review.

## Initial scope

Generic dialog container, backdrop, focus/keyboard, close, toasts, native pickers, loading/errors and confirmations. Audit common behaviors without duplicating domain content.

## Detailed review checklist

- [ ] Verify all static and dynamically generated elements, labels and hierarchy.
- [ ] Record all controls, data fields, actions and navigation entry/exit points.
- [ ] Record conditional variants, defaults, validation, disabled/loading/empty/error states.
- [ ] Record relevant keyboard/focus behavior and existing test references.
- [ ] Cross-reference parity IDs and identify missing items without changing existing IDs.
- [ ] Review findings and validate this interface before marking complete.
