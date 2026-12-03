# Agent launcher

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths below are relative to `src/decompnet/app/static/`.

Status: **draft / detailed audit pending**. Initial mapping only; not a validated or exhaustive interface inventory.

## Source anchors

index.html:189; js/agents.js:310 onward

Related parity domains in [FEATURES.md](../FEATURES.md): LCH. Exact IDs to be mapped during detailed review.

## Initial scope

Agent type, install/detect, model(s), endpoint(s), account, effort, task, count and functions per session, start validation. Audit every provider-dependent control.

## Detailed review checklist

- [ ] Verify all static and dynamically generated elements, labels and hierarchy.
- [ ] Record all controls, data fields, actions and navigation entry/exit points.
- [ ] Record conditional variants, defaults, validation, disabled/loading/empty/error states.
- [ ] Record relevant keyboard/focus behavior and existing test references.
- [ ] Cross-reference parity IDs and identify missing items without changing existing IDs.
- [ ] Review findings and validate this interface before marking complete.
