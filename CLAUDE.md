# Congregation Handler

An admin app for Jehovah's Witnesses congregations, meant to replace apps like NW Publisher and Hourglass.

## What it does

- Meeting planning and sharing the programme
- Tracking preaching hours
- Territory handling
- Users have roles; permissions and access follow from the role

## Hard constraints

- **The server never holds readable personal data.** Each congregation self-hosts one server for accounts, roles and sync. Everything that can be encrypted is encrypted on the device, with random keys that exist only on devices: never derived from a password, never sent to the server. See `docs/adr/0001-self-hosted-server-with-device-side-encryption.md`.
- **No central service.** The project hosts nothing for congregations.
- **Admins create every account and approve every new device.** Nobody signs up. Login is a username and password, optionally with an authenticator app. No email addresses.
- **Only elders can read more than a person's first name and surname.**
- **The app never holds** free-text notes, addresses, or anything about householders. A territory is only an outline on the map, assigned to members.
- **Sync between devices must be easy** for a non-technical user to set up and keep working.
- **Runs on device on 5 platforms:** Windows, macOS, Linux, iOS and Android.
- **Performance on slow, older devices is a priority.** Weigh every dependency and feature against it.
- **Accessibility is paramount.** Treat an accessibility failure as a bug, not polish.
- **The UI is modern.**

## Stack

- **Apps:** Tauri 2, interface in Svelte and TypeScript.
- **Server:** Rust, one program with a SQLite file.
- **Shared Rust library** for encryption and data formats, used by the apps and the server.
- **Encryption:** libsodium. Never write cryptography for this project.
- **Oldest devices supported:** Android 10, iOS 16, Windows 10, macOS 12, Ubuntu 22.04 or equivalent.

See `docs/adr/0002-tauri-svelte-apps-and-rust-server.md`. The choice is confirmed only once the first slice described there passes. Ask before adding a dependency or changing any of this.

## Shipping

How work ships: `docs/agents/shipping.md`.

## Agent skills

### Issue tracker

Issues and specs live in GitHub Issues on grimfeld/congregation-handler (via `gh`). See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
