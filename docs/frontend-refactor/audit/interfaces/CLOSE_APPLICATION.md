# Close/quit confirmations

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths below are relative to `src/decompnet/app/static/`.

## Source anchors

js/steering.js:83 onward; js/pages.js:411 onward

Related parity domains in [FEATURES.md](../FEATURES.md): NAV, SET.

## Interface scope

Native close with active work versus explicit quit; keep working, stop and quit, cancel. Audit separate variants.
