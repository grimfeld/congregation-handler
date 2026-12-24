# 2. Tauri 2 and Svelte for the apps, Rust for the server

Date: 2026-12-24
Status: accepted (approved by the owner), to be confirmed by the first slice below

## Context

ADR 1 put sync and roles on a self-hosted server, so the apps need only a local database, encryption and network requests. The framework choice comes down to the interface: accessibility, and speed on old devices. The comparison is in `docs/research/stack-options.md`.

Oldest devices to support: Android 10, iOS 16, Windows 10, macOS 12, Ubuntu 22.04 or an equivalent Linux distribution.

## Decision

- **Apps:** Tauri 2, with the interface in Svelte and TypeScript.
- **Server:** Rust, one program with a SQLite file and no separate database.
- **Shared library:** the encryption and data-format code is one Rust library used by the apps and the server.
- **Encryption:** libsodium, not project-written cryptography.

Reasons:

- HTML with ARIA is the accessibility model screen readers are most tested against. Flutter's Linux screen-reader support is untested.
- At these device minimums the web engine is current on Android and Windows (it updates separately from the operating system) and is the 2022 Safari engine on iOS 16.
- Svelte ships little code to the device.
- A single-program server keeps one-click self-hosting realistic.

## Unproven, and how it gets tested

None of this is measured yet. The first piece of work is a thin slice on a cheap Android 10 phone:

1. one real screen, fast enough to use;
2. the same screen read correctly by TalkBack;
3. a key stored in the phone's secure hardware (and the same on iOS);
4. a sync round-trip with the server.

If the slice fails on Tauri, Flutter replaces it as the app framework. The Rust server and the shared library stay.

## Consequences

- Five different system web engines to test against.
- Tauri's mobile support is newer than its desktop support.
- Linux support starts at Ubuntu 22.04 because Tauri needs it.
