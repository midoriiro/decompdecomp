# Collaboration — host

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/project.js:291–305,497–618.

## Entry and configuration
Header Decompile together or room pill opens team drawer, initial network-loading message. Unready fork shows setup-first explanation and Join a team's room. Guest variant: [COLLABORATION_GUEST](COLLABORATION_GUEST.md). GET /api/collab; errors displayed inline.

Host introduction explains identical legally owned games on each computer, host verifies shared matches, only work travels; forks share git-tracked tree and follow commits, not game or extracted files.

| Control | Behavior |
| --- | --- |
| mode | Quick tunnel (Cloudflare; disabled when unsupported), or An address you control (LAN, Tailscale, own domain); selected from backend mode |
| addrBox | Shown only for address mode |
| addrPort | Numeric listening port, backend value or 6481 |
| addrIn | Address teammates use, remembered value |
| data-addr | Backend-provided labelled suggestions fill address |
| visSeg | Private: invite link / Public: anyone with the address |
| apprChk | I let each new member in |
| startShare | Start sharing |
| shareLog | Job output / errors |

If was_sharing, notice explains room previously shared and members keep place. POST /api/collab/start with slug, mode, visibility, approve, address, port (6481 fallback), keep=was_sharing. beginWork disables start, _working prevents rerender, follow job; refresh host info, success toast; error log and restore action. Controlled address reopens after restart; tunnel changes address.

## Active host
Copyable link labelled Invite link or The room's address based on visibility; mode-specific restart guidance and join menu instructions. Waiting to join shown only with pending requests, name/Let in/Decline. In the room heading member count and online count, Nobody yet fallback. Member row dot, name, agent names or no agents yet, matched count, up to three working function names, Remove. Private/Public and approval switches remain editable.

POST /api/collab/manage: approve, decline, remove, settings, rotate; refresh host data, errors toast. Remove native confirm warns agents stop working with room; New invite link native confirm explains existing members stay and old invitations for new members cease working. Stop sharing POST /api/collab/stop directly, no explicit confirmation in inspected handler; rerender host. Host refresh every 5s while team open; skip focused input, rerender only when returned info sharing; clear interval when closed. No unrelated changes proposed.

Parity: COL-01–15, COL-24–27.

Opening the room address or invite link in a browser displays the separate [ROOM_INVITE_LANDING](ROOM_INVITE_LANDING.md) page. Additional parity: COL-30.
