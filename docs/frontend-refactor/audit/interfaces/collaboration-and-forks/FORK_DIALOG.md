# Community repository fork dialog

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/project.js:715–780.

Entry [PUBLIC_DECOMPS](../navigation/PUBLIC_DECOMPS.md): HTTPS repository addresses on github.com, gitlab.com, codeberg.org or git.* host, owner/repo with optional .git/trailing slash; inline reason for SSH, malformed or unsupported addresses, Enter invokes valid button. Fork name derived from repository basename.

Fork <name> dialogue links repository, forkPolicy loading, POST /api/fork/policy before clone.
| Policy | UI / Fork it |
| --- | --- |
| loading | Reading what project says about AI and contributions…; disabled |
| missing | Bad notice backend error; disabled |
| error | Could not read policy; review README/contribution rules yourself; enabled |
| lean=no | Refusal warning, literal quotes with file names, forkOk checkbox promises private fork/no AI contributions; enabled only checked |
| lean=silent | File names or none; ask team before submitting AI work; enabled |
| lean=rules | Allows AI with own rules; literal quotes/file names; enabled |
| other | What project says about AI; literal quotes/file names; enabled |

Explains own game supplied next, provider sees worked functions, trusted build scripts, local decomp-wtf branch, never pushes automatically. forkGo disables on start; POST /api/fork repo/name/platform/version, forkWork indeterminate and forkLog, follow job; success close/reload state/nav/route slug. Error hides bar, shows log, restores button subject to consent. Cancel closes panel, not explicit job cancellation. No game ownership checkbox here. See [FORK_SETUP](FORK_SETUP.md).

Parity: FRK-01–06, FRK-17–18.
