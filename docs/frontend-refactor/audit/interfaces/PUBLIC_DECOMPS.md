# Public decompilation repository entry

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:164–174; js/project.js:713–782.

## Existing interface

There is **no browsable community catalog** in this revision. The source explicitly notes the old decomp.dev listing is gone. The internal view ID catalog is retained.

| Element | Anchor | Behavior |
| --- | --- | --- |
| Page header | .page-head | Public decomps / Continue a public decomp |
| Introductory text | .page-head paragraph | Contribution/AI policy checked before cloning; local fork, no automatic push or PR |
| Repository address | repoUrl | HTTPS repository address, trimmed |
| Look at it | repoFork | Disabled until valid format; opens fork dialog |
| Inline validation | repoWhy | role=status; empty on blank or valid input; specific feedback for SSH, unsupported/malformed addresses |
| Keyboard submit | repoUrl keydown | Enter triggers button click |

Accepted formats: HTTPS GitHub, GitLab, Codeberg or git.* host, owner/repository, optional .git and trailing slash; SSH or malformed addresses rejected. Format validation is not repository existence verification. Entry points: Home quick-start card and New project menu. Valid address derives repository name and opens [FORK_DIALOG](FORK_DIALOG.md), which owns policy fetch, consent, clone progress/errors and successful project navigation. No separate catalog list, search filters or loading state on this page itself.

Related parity: FRK-02–05; FRK-01 corrected in FEATURES.md to repository-entry page (stable ID retained). Runtime verification deferred.
