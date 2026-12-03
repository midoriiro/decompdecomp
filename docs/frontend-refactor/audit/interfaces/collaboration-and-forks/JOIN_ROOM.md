# Join a team's room

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/project.js:634–684.

Entry New project > Join a team's room, home or unready fork team panel. Explains own identical copy, local path, no game sent; GameCube/Wii/PC source tree from host, built locally with own copy/compilers.

| Anchor | Control / validation |
| --- | --- |
| jLink | Invite link or public room address; HTTP(S) host, optional /join/ token at least four ASCII alphanumeric/underscore/hyphen characters, optional #room= identifier and trailing slash |
| jName | 1–24 ASCII letters, digits, hyphen or underscore, maxlength 24 |
| jPath | Nonempty trimmed local file path; native Choose… picker |
| jOwn | Legal ownership and keep room output private |
| jGo | Join disabled until all checks pass |
| jWhy | First validation problem in link/name/path/consent order; hidden text until link or name entered |
| jLog | Job log |

Input/change revalidates. Start checks again; beginWork disables inputs and Join, clears error. POST /api/collab/join query encoded link/name/path/confirmed=1, empty blob, no game upload. Follow job; close only if same log, loadNav, route to result slug, Joined the room toast. Error log, restore controls and revalidate. See [ROOM_COVER](ROOM_COVER.md).

Parity: COL-16–19, COL-24, COL-28.

Opening the room address or invite link in a browser displays the separate [ROOM_INVITE_LANDING](ROOM_INVITE_LANDING.md) page. Additional parity: COL-30.
