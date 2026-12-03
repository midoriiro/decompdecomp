# Guest room waiting and synchronization cover

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: index.html (roomCover); js/project.js:260–290; app.css (covered).

Project covered class hides tabs and content for guest waiting, out or syncing; header remains accessible. Offline and connected do not cover. roomCoverTitle / roomCoverText / roomCoverSpin / roomCoverBar:
| State | Title and detail | Spinner / bar |
| --- | --- | --- |
| waiting | Waiting for the host to let you in; member name, opens automatically on approval | spinner |
| out | You're not in this room; host error, ask new invite or leave via header | none |
| syncing | Getting the host's work; error Trying again… or received of total updates or matches/names/notes fallback | spinner; bar if total nonzero |
Total=received+behind, width=received/total*100. Cover removal triggers refreshMap. No separate retry button: retry message is automatic. See [PROJECT](../project/PROJECT.md), [COLLABORATION_GUEST](COLLABORATION_GUEST.md).

Parity: COL-21, COL-24, COL-29.
