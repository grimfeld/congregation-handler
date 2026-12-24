# 1. Self-hosted server per congregation, with data encrypted on the device

Date: 2026-12-24
Status: accepted (decided by the owner in conversation; details marked "open" are not decided)

## Context

The first rule was "no server stores congregation data", with device-to-device sync. Research (`docs/research/stack-options.md`) showed what that costs: two devices sync only when both are online, read permissions cannot be taken back, and no library that enforces roles without a server is production-ready. `docs/research/organized.md` shows an existing app that keeps a central server and leaves names, emails and the key to most data readable by it.

Two facts make a middle path possible. The personal data is small and changes rarely. And the server does not need to read any content to do its job: it only needs to know which role may fetch or change which collection.

## Decision

1. **One server per congregation, self-hosted.** It handles accounts, roles, access control and sync. There is no central service: the project hosts nothing for congregations.
2. **Everything that can be encrypted is encrypted on the device**, with keys the server never receives: names and personal details, schedules and assignments, hour reports, territory outlines.
3. **Keys are random and exist only on devices.** They are never derived from a password and never sent to the server. The password proves identity to the server; the key decrypts what the server returns.
4. **Two levels of read access:**
   - members key: first name and surname, held by every member's device;
   - elders key: everything else about a person, held only by elders' devices.
   The server also refuses to send elders' data to an account without that role.
5. **A key is replaced** when someone who held it leaves or loses the role.
6. **Admins create every account.** Nobody signs up. Login is a username and a strict password, optionally with an authenticator app. No email addresses.
7. **A new device needs an admin's approval.** A password alone shows nothing readable; the device receives its keys on approval.
8. **Data the app never holds:** free-text notes; addresses or anything about householders. A territory is only an outline on the map, assigned to members.

What the server can read: account IDs and roles, password hashes, authenticator secrets, which role may access what, and the sizes and times of changes.

## Consequences

- Roles are strict and removal is immediate, because the server enforces access.
- A stolen server database gives encrypted data and no key.
- The server data is pseudonymous, not anonymous: in a small congregation, IDs can be matched to people by someone who knows it. Whoever hosts the server still holds personal data about religion in the legal sense.
- Each congregation needs a volunteer who keeps its server updated and backed up.
- The apps need a local copy of the data to work offline.
- This replaces the device-to-device sync (iroh) and mailbox relay designs discussed in `docs/research/stack-options.md`. That file's framework comparison still stands.

## Open

- Usernames must not put real names on the server: generated usernames, or stored only in scrambled form.
- Recovery when every elder loses their devices (a printed recovery key was proposed).
- Which roles count as admin, and whether granting a role needs a second admin.
- App framework (Tauri 2 or Flutter) and the server's stack.
- Which hosts get a one-click deployment.
- Map tiles: fetching them from a map provider tells that provider the congregation's area.
- An independent security review before real congregations rely on it.
