# Stack options for Congregation Handler

> **Superseded in part (2026-12-24).** The sync, transport and permissions recommendation below (iroh, signed operation log, peer-validated roles) was replaced by `docs/adr/0001-self-hosted-server-with-device-side-encryption.md`. The framework comparison still stands.

Researched 2026-12-14. Version numbers and dates come from the package registries (npm, crates.io, pub.dev, NuGet, Maven Central) on that day. Other claims cite the project's own repository file. Where a claim could not be checked against a primary source from the research environment (most vendor doc sites were unreachable; only GitHub raw files and registries were), it is marked **unverified**.

Nothing here is decided. This file is input for the owner's stack decision (see `CLAUDE.md`, "Stack").

## 1. Recommendation

### Primary stack

| Layer | Choice | Status of the choice |
|---|---|---|
| App shell | **Tauri 2** (2.13.1), Rust core, UI in HTML/CSS/TypeScript with a small framework | Stable on all 5 platforms per its README |
| Storage | **SQLite** on each device, written through a **signed, append-only operation log** | SQLite is mature; the log format is ours or p2panda's |
| Transport | **iroh 1.x** (1.7.0): direct QUIC connections dialled by public key, mDNS on the local network, optional relay | 1.x stable API |
| Sync and roles | Signed role certificates rooted in the congregation's founding key; every peer validates every operation against the author's role; one encryption key per data scope. Build on **p2panda** crates (0.8.3) if a spike confirms they hold up, otherwise hand-build the same design on iroh | p2panda is pre-1.0 and says so; no alternative is production-ready either (section 6) |

Why, tied to the constraints:

- **Accessibility.** A web UI is exposed to assistive technology through the platform's web engine, and semantic HTML plus ARIA is the most documented accessibility model there is. On Linux, WebKitGTK contains its own AT-SPI implementation ([WebKit source](https://github.com/WebKit/WebKit/tree/main/Source/WebCore/accessibility/atspi)), which is what Orca reads. Of the frameworks compared, only Flutter, Uno and Avalonia have a Linux accessibility bridge at all; Compose Multiplatform documents Linux as "Not supported". How well each system webview works with each screen reader is **unverified** here and must be tested (section 7).
- **No server.** The Rust core talks to iroh, SQLite and the crypto libraries directly, with no foreign-function bridge. Every serious serverless sync and access-control library found is written in Rust (iroh, p2panda, Keyhive, Subduction, Loro, Automerge, Yrs).
- **Solo developer with AI agents.** HTML/CSS/TypeScript and Rust both have large ecosystems and automated accessibility test tooling exists for web UIs.
- **Reversibility.** All data, sync and permission logic sits in a Rust crate with no UI dependency. If the shell turns out wrong, the runner-up reuses the same core.

What it costs:

- Five different web engines (WebView2, WKWebView on macOS and iOS, WebKitGTK, Android System WebView), each with its own bugs, performance and age. On old Android and iOS devices the engine is as old as the OS allows. Performance on low-end devices is **unverified** and is the main risk of this choice.
- Tauri's mobile targets are newer than its desktop targets; several official plugins list mobile support as unknown ("?") in the [plugins table](https://github.com/tauri-apps/plugins-workspace/blob/v2/README.md).
- Linux needs webkit2gtk 4.1, so Ubuntu 22.04 or newer ([Tauri README](https://github.com/tauri-apps/tauri/blob/dev/README.md)).
- The permission layer is partly our own code on top of pre-1.0 libraries, with no security audit.

### Runner-up

**Flutter (3.50) + the same Rust core through `flutter_rust_bridge` (2.13.0) + the same sync and permission design.**

- Gains: one rendering engine on all platforms, so behaviour and performance are the same everywhere and do not depend on the OS webview; the most mature mobile story of the options; supports Android API 24+, iOS 15+, Ubuntu 20.04+ ([supported platforms](https://github.com/flutter/website/blob/main/sites/docs/src/content/reference/supported-platforms.md)).
- Costs: Flutter draws its own UI and exposes a parallel semantics tree, so accessibility quality depends on that bridge on each platform. The Linux bridge exists (ATK, [engine source](https://github.com/flutter/flutter/blob/master/engine/src/flutter/shell/platform/linux/fl_accessible_node.cc)) but its quality with Orca is **unverified**. A Dart-to-Rust bridge adds a build step and a second language. CRDT libraries have no first-party Dart bindings.

Choose Flutter over Tauri if the spike in section 7 shows the webview is too slow on the oldest target phones, or if a webview screen-reader defect cannot be worked around.

### The part no stack solves today

Read permissions cannot be taken back from a device that already holds the data, and no library that enforces roles cryptographically without a server is production-ready (section 6). The recommendation is a deliberately simple design that can be replaced by Keyhive or p2panda's higher-level API once either is stable.

## 2. Framework comparison

Status words are the projects' own where quoted. "A11y" lists the platform accessibility API the framework bridges to; real screen-reader quality needs hands-on testing.

| | Windows | macOS | Linux | iOS | Android | Linux screen reader (Orca) | Windows screen readers | Version (date) | Licence |
|---|---|---|---|---|---|---|---|---|---|
| **Tauri 2** | Stable (10+) | Stable (10.15+) | Stable (webkit2gtk 4.1) | Stable | Stable (8+) | Via WebKitGTK's AT-SPI code | Via WebView2 (**unverified**) | 2.13.1 (2026-12-12); 3.0.0-alpha.7 | MIT or Apache-2.0 |
| **Flutter** | Stable (10, 11) | Stable (12+) | Stable (Debian 10+, Ubuntu 20.04+) | Stable (15+) | Stable (API 24+) | ATK bridge in engine; quality **unverified** | Engine bridge; docs name Narrator and NVDA | 3.50.3 | BSD-3-Clause (**unverified**) |
| **React Native** | Microsoft fork, 0.85.4 | Microsoft fork, 0.83.2 | No maintained target | Stable, 0.89.0 | Stable, 0.89.0 | None | **unverified** | see cells | MIT |
| **Compose Multiplatform** | Stable (JVM) | Stable (JVM) | Stable (JVM) | Stable | Stable | **"Not supported"** | "Supported via Java Access Bridge", off by default | 1.13.0 (2026-12-01) | Apache-2.0 (**unverified**) |
| **.NET MAUI** | Yes (WinUI 3) | Mac Catalyst | **None** | Yes | Yes | n/a | **unverified** | 11.0.20 | MIT (**unverified**) |
| **Avalonia** | Yes | Yes | Yes | README: supported; package description: "experimental" | same as iOS | AT-SPI package since 12.0 | **unverified** | 12.2.1 | MIT (**unverified**) |
| **Uno Platform** | Yes (Skia) | Yes (Skia) | Yes (Skia, X11) | Yes | Yes | "✔" via AT-SPI2, with listed gaps | "✔" Narrator via UIA | 7.0.65 | Apache-2.0 |

Performance and footprint on low-end devices: no project publishes comparable first-party numbers, so the table has no such column. All statements about relative speed or memory in this file are **unverified** and should be settled by the spike.

## 3. Sync and storage comparison

"Server" means any machine that is not a congregation member's device.

| Option | What it is | Needs a server? What the server holds | Bindings relevant here | Version (date) | Licence | Maturity |
|---|---|---|---|---|---|---|
| **Automerge** | JSON-like CRDT | No (bring your own transport) | Rust, JS/Wasm, C; Swift and Java wrappers | JS 3.5.0, Rust 0.12.0 (2026-09) | MIT | JS "stable"; Rust API described as low level |
| **Yjs / Yrs** | CRDT, text-centred | No (bring your own transport) | JS; Rust (Yrs), Wasm, C FFI; .NET; Swift "WIP"; Kotlin repo "not active" | yjs 13.6.33; yrs 0.28.2 | MIT | Yjs mature; Yrs pre-1.0 |
| **Loro** | CRDT (map, list, text, tree) | No (bring your own transport) | Rust, JS/Wasm, Swift, React Native, Python; C# and Go by community; Dart by community (3 releases) | 1.21.1 (2026-12-14) | MIT | 1.x |
| **cr-sqlite** | CRDT extension for SQLite | No | SQLite loadable extension | npm wasm 0.16.0 (2023-12) | MIT (**unverified**) | No npm release in 3 years |
| **p2panda** | Signed append-only logs, sync, discovery, groups, encryption | No; uses iroh underneath | Rust; experimental Node/Python/Go and GObject | 0.8.3 (2026-12-08) | MIT or Apache-2.0 | Pre-1.0, "not yet considered stable for production use" |
| **Keyhive + Subduction** | Capabilities, group key agreement and encrypted sync for Automerge | No central server; an optional relay stores and forwards ciphertext | Rust, Wasm/TypeScript | keyhive_core 0.14.1; subduction_core 0.22.0 | Apache-2.0; MIT or Apache-2.0 | "pre-alpha", "DO NOT use in production" |
| **Evolu** | SQLite + CRDT, end-to-end encrypted | **Yes**: relay stores encrypted changes | TypeScript only (web, React Native, Expo, Electron, Node) | 8.30.0 (2026-11-21) | MIT | Released |
| **Jazz** | Relational sync database | **Yes**: runs "as part of your backend" | TypeScript | 2.0.0-beta.10 | MIT | Beta, new API |
| **ElectricSQL** | "Real-time sync for Postgres" | **Yes**: Postgres holds the data | TypeScript client | client 1.5.28 | Apache-2.0 | Released |
| **PowerSync** | Syncs client SQLite with a backend database | **Yes**: backend database holds the data | Dart/Flutter, JS, others | Dart 2.6.5; JS 2.5.1 | Apache-2.0 | Released |
| **Ditto** | Proprietary sync SDK | Licence and cloud terms **unverified** | Flutter (5 platforms), JS, others | 5.3.0 (2026-12-11) | Proprietary ("SEE LICENSE") | Commercial |
| **iroh** (transport) | QUIC connections by public key, hole punching, relay fallback | Relay and address lookup recommended; relay "temporarily rout[es] encrypted traffic" | Rust; Swift, Kotlin, Python, Node (1.0 surface); Dart/Flutter by community | 1.7.0 (2026-12-10) | MIT or Apache-2.0 | 1.x |
| **libp2p** (transport) | Modular p2p networking stack | Depends on configuration | Rust, JS, Go | rust 0.57.1; js 3.5.6 | MIT (Rust) | Rust pre-1.0 |

Ruled out by the hard constraint "no server stores congregation data": ElectricSQL, PowerSync and Jazz (plaintext on a backend), and Evolu unless the owner accepts a relay that *stores* ciphertext.

## 4. Frameworks in detail

### Tauri 2

- Uses the OS webview: "WKWebView on macOS & iOS, WebView2 on Windows, WebKitGTK on Linux and Android System WebView on Android" ([README](https://github.com/tauri-apps/tauri/blob/dev/README.md)). The README's status badge says "stable" and its platform table lists Windows 10+, macOS 10.15+, webkit2gtk 4.1 on Linux, iOS/iPadOS, Android "7 and above (currently 8 and above)".
- The backend is a Rust binary; the UI is any HTML/JS/CSS front end (same README).
- Tauri 3 is in alpha (3.0.0-alpha.7, 2026-12-13). Its changelog adds a selectable webview runtime: `tauri-runtime-wry` (system webview) or `tauri-runtime-cef` (bundled Chromium) ([changelog, v3 branch](https://github.com/tauri-apps/tauri/blob/v3/crates/tauri/CHANGELOG.md)). A bundled engine would remove the per-platform engine differences at the cost of a larger app; which platforms the CEF runtime covers is **unverified**.
- Accessibility: whatever the system webview exposes. WebKit has an AT-SPI backend in its source tree (link in section 1). WebView2/UI Automation, WKWebView/VoiceOver and Android WebView/TalkBack behaviour: **unverified** from primary sources here.
- Footprint: the docs say Tauri "by default provides very small binaries" ([size guide](https://github.com/tauri-apps/tauri-docs/blob/v2/src/content/docs/concept/size.mdx)); no numbers given. Runtime memory depends on the webview: **unverified**.
- Official plugins cover SQL, deep links, barcode/QR scanning, biometrics and NFC; the last three are mobile-only ([plugins table](https://github.com/tauri-apps/plugins-workspace/blob/v2/README.md)).

### Flutter

- Version 3.50.3 ([changelog](https://github.com/flutter/flutter/blob/master/CHANGELOG.md)). Supported: Android API 24 to 37, iOS 15 to 27, Windows 10/11 (x64, Arm64), macOS 12+, Debian 10 to 13, Ubuntu 20.04 to 24.04 LTS ([supported platforms](https://github.com/flutter/website/blob/main/sites/docs/src/content/reference/supported-platforms.md)). Intel Mac support is being phased out (same page).
- Renders with its own engine. Impeller is the only renderer on iOS, default on Android API 29+ with an OpenGL fallback below that, and default on macOS since 3.47 ([Impeller page](https://github.com/flutter/website/blob/main/sites/docs/src/content/perf/impeller.md)).
- Accessibility: the docs name TalkBack and VoiceOver on mobile, Narrator and NVDA on Windows, VoiceOver on macOS and Orca on Linux ([assistive technologies](https://github.com/flutter/website/blob/main/sites/docs/src/content/ui/accessibility/assistive-technologies.md)). The Linux embedder implements ATK objects ([source](https://github.com/flutter/flutter/blob/master/engine/src/flutter/shell/platform/linux/fl_accessible_node.cc)); the Windows embedder has an accessibility bridge ([source](https://github.com/flutter/flutter/blob/master/engine/src/flutter/shell/platform/windows/accessibility_bridge_windows.cc)). JAWS on desktop is only mentioned for Flutter web. How complete these bridges are: **unverified**.
- Rust interop: `flutter_rust_bridge` 2.13.0 supports "Android, iOS, Windows, Linux, MacOS, and Web" ([README](https://github.com/fzyzcjy/flutter_rust_bridge/blob/master/README.md)). It is a community project.
- The 3.50 changelog refers to standalone `material_ui` and `cupertino_ui` packages, so the widget libraries are moving out of the SDK; agents trained on older Flutter will produce outdated imports.

### React Native

- Core is iOS and Android only, at 0.89.0 (2026-12-09). Windows and macOS come from Microsoft's out-of-tree forks: `react-native-windows` 0.85.4 and `react-native-macos` 0.83.2 (npm). The forks trail core by four and six minor versions; whether one codebase must pin to the oldest is likely but **unverified**.
- Linux: the official list of out-of-tree platforms has no Linux desktop target except "React Native Skia", listed under community ([out-of-tree platforms](https://github.com/facebook/react-native-website/blob/main/docs/out-of-tree-platforms.md)). Its README says "Only Linux (Ubuntu 18) is supported in the mean time" ([README](https://github.com/react-native-skia/react-native-skia/blob/main/README.md)). Treat Linux as unsupported.
- Accessibility docs cover VoiceOver and TalkBack ([accessibility](https://github.com/facebook/react-native-website/blob/main/docs/accessibility.md)). Windows and macOS screen-reader support in the forks: **unverified**. Linux: none.
- React Native for Windows now renders through Windows App SDK composition instead of UWP XAML ([new architecture](https://github.com/microsoft/react-native-windows-samples/blob/main/docs/new-architecture.md)), so its Windows accessibility is its own implementation and not XAML's.
- Verdict: fails the Linux requirement.

### Kotlin Multiplatform + Compose Multiplatform

- Compose Multiplatform UI is Stable on Android, iOS and Desktop (JVM) ([stability table](https://github.com/JetBrains/kotlin-multiplatform-dev-docs/blob/master/topics/overview/supported-platforms.md)); Gradle plugin 1.13.0.
- Desktop accessibility, quoted from the docs: macOS "Fully supported", Windows "Supported via Java Access Bridge", Linux "Not supported". Java Access Bridge "is disabled by default" and has to be switched on or bundled ([desktop accessibility](https://github.com/JetBrains/kotlin-multiplatform-dev-docs/blob/master/topics/compose/compose-desktop-accessibility.md)).
- Desktop runs on the JVM, so each desktop app ships a Java runtime; memory and start-up cost on old PCs is **unverified**.
- Verdict: fails accessibility on Linux by its own documentation.

### .NET MAUI, Avalonia, Uno

- **MAUI** targets Android, iOS, macOS (Mac Catalyst) and Windows; Linux is not listed ([supported platforms](https://github.com/dotnet/docs-maui/blob/main/docs/supported-platforms.md)). Fails the 5-platform requirement.
- **Avalonia** 12.2.1 lists "Windows, macOS, Linux, iOS, Android and WebAssembly" ([README](https://github.com/AvaloniaUI/Avalonia/blob/master/readme.md)), but the NuGet package description still says "experimental support for Android, iOS and WebAssembly". An AT-SPI package (`Avalonia.FreeDesktop.AtSpi`) has shipped since 12.0 and is wired into the X11 backend ([source](https://github.com/AvaloniaUI/Avalonia/blob/master/src/Avalonia.X11/X11Platform.cs)). Mobile maturity and mobile accessibility: **unverified**.
- **Uno Platform** 7.0 documents accessibility per platform: Windows, macOS, Web and Linux (X11) are marked done; **Android (TalkBack) and iOS (VoiceOver) are marked "WIP"** for its Skia renderer; on Linux "menus, trees and tooltips are currently exposed with a generic role" ([accessibility overview](https://github.com/unoplatform/uno/blob/master/doc/articles/features/accessibility/index.md)).
- Verdict: both .NET options that reach Linux have their weak point on mobile, which is where most congregation members will use the app. The .NET route also has no first-party bindings for the Rust sync libraries except Yrs ([y-crdt README](https://github.com/y-crdt/y-crdt/blob/main/README.md)).

### Not compared in depth

Rust-native UI toolkits (Slint, Dioxus, egui) can use AccessKit, which has adapters for UI Automation, NSAccessibility, AT-SPI, Android and iOS ([AccessKit README](https://github.com/AccessKit/accesskit/blob/main/README.md)). The README says the adapters "don't yet support all types of UI elements". Their mobile maturity was not researched.

## 5. Data and sync options in detail

### CRDT libraries (Automerge, Yjs/Yrs, Loro)

- All three merge concurrent edits without a server and leave transport, identity and permissions to the application. None signs operations or enforces who may write what.
- **Automerge**: the JS package is called stable; the Rust API is "low level" because it is designed to back the JS wrapper ([README](https://github.com/automerge/automerge/blob/main/README.md)). Swift wrapper ([automerge-swift](https://github.com/automerge/automerge-swift)) and Java wrapper at 0.0.7 ([automerge-java](https://github.com/automerge/automerge-java)). The Rust port of automerge-repo, `samod`, says "don't use this anywhere serious yet" ([README](https://github.com/alexjg/samod/blob/main/README.md)). The pub.dev package named `automerge` is a 0.0.0 placeholder from a third party.
- **Yrs**: bindings list in the [y-crdt README](https://github.com/y-crdt/y-crdt/blob/main/README.md). YSwift is "WIP" ([README](https://github.com/y-crdt/yswift/blob/main/README.md)); the Kotlin repo is "currently not active" ([README](https://github.com/y-crdt/ykt/blob/main/README.md)).
- **Loro**: "You can now use it in Rust, JS (via WASM), and Swift" ([README](https://github.com/loro-dev/loro/blob/main/README.md)); UniFFI bindings for Swift, Python, React Native, plus community C# and Go ([loro-ffi](https://github.com/loro-dev/loro-ffi/blob/main/README.md)). Performance claims: **unverified**.
- Fit: this app's data is mostly records (publishers, reports, assignments, territories), not collaborative text. Per-field last-writer-wins inside a signed operation log covers most of it; a CRDT library is worth adding only for the parts that need real merging (for example two people editing the same meeting programme offline). With a Rust core, any of the three is usable; with a Dart or Kotlin UI and no Rust core, none has solid first-party bindings.

### cr-sqlite

Merges SQLite databases that took independent writes ([README](https://github.com/vlcn-io/cr-sqlite/blob/main/README.md)). The last npm release of its Wasm build is 0.16.0 from December 2023. Whether the project is still maintained: **unverified**; treat as dormant.

### p2panda

- A set of Rust crates for local-first apps: signed append-only logs (`p2panda-core`), networking, discovery and sync on top of iroh (`p2panda-net`, including mDNS discovery), group management (`p2panda-auth`), group encryption (`p2panda-encryption`, `p2panda-spaces`) ([README](https://github.com/p2panda/p2panda/blob/main/README.md), [p2panda-net](https://github.com/p2panda/p2panda/blob/main/p2panda-net/README.md)).
- Every crate carries the notice that the APIs "are not yet considered stable for production use" until 1.0.
- Language bindings are experimental and cover Node.js, Python, Go and GObject only ([p2panda-ffi](https://github.com/p2panda/p2panda-ffi/blob/main/README.md)). In practice it needs a Rust core, which the primary stack has.
- It is the only option found that combines serverless transport, signed data, per-member access levels and group encryption in one project with regular releases (0.8.3, six days before this research).

### Keyhive, Subduction, Beelay (Ink & Switch / Automerge)

- **Beelay** is superseded: Keyhive's README calls Subduction "the successor to Beelay", and the Beelay repo describes itself as experimental ([Beelay README](https://github.com/automerge/beelay/blob/main/README.md)).
- **Keyhive**: "pre-alpha", "DO NOT use this release in production applications", "has not had a security audit" ([README](https://github.com/inkandswitch/keyhive/blob/main/README.md)).
- **Subduction**: "early release preview... DO NOT use for production use cases"; syncs encrypted data over WebSocket, HTTP long-poll or iroh ([README](https://github.com/inkandswitch/subduction/blob/main/README.md)).
- Both are actively released (crates dated 2026-11-28 and 2026-12-10) and have npm packages for automerge-repo integration, all on alpha or pre-release tags.

### Server-based sync engines (Evolu, Jazz, ElectricSQL, PowerSync, Ditto)

- **Evolu**: relays "store and forward changes they can't read" and see owner ID, timestamps, a session ID and approximate sizes ([privacy](https://github.com/evoluhq/evolu/blob/main/apps/web/src/app/%28docs%29/docs/privacy/page.mdx)). Direct peer-to-peer sync is "on our roadmap" ([relay](https://github.com/evoluhq/evolu/blob/main/apps/web/src/app/%28docs%29/docs/relay/page.mdx)). TypeScript only. Its sharing model is whoever holds the owner secret can read and change everything, which is not role-based.
- **Jazz 2.0** (beta): "runs in your existing cloud as part of your backend", with permissions declared in server-side code ([README](https://github.com/garden-co/jazz/blob/main/README.md)). Not compatible with the constraint.
- **ElectricSQL**: "Real-time sync for Postgres" ([README](https://github.com/electric-sql/electric/blob/main/README.md)). Not compatible.
- **PowerSync**: "keeps a client-side SQLite database in sync with your backend database" ([README](https://github.com/powersync-ja/powersync-service/blob/main/README.md)). Not compatible.
- **Ditto**: proprietary licence (npm and pub.dev metadata). The pub.dev description says it syncs "with or without an internet connection". Pricing, whether a cloud account is mandatory and what its peer-to-peer transports are: **unverified**. A closed-source dependency holding all congregation data is a poor fit even if the terms allow it.

### Transports

| Transport | What it needs | Notes |
|---|---|---|
| **iroh** | For internet sync: a relay and an address-lookup service (public ones exist; both can be self-hosted). For LAN-only: nothing | "Dial by public key"; tries a direct connection and hole punching, falls back to relays ([README](https://github.com/n0-computer/iroh/blob/main/README.md)). The relay "temporarily rout[es] encrypted traffic until a direct, P2P connection is feasible" ([relay README](https://github.com/n0-computer/iroh/blob/main/iroh-relay/README.md)). mDNS lookup is a separate crate, `iroh-mdns-address-lookup` 0.6.1 ([repo](https://github.com/n0-computer/iroh-address-lookups)). What metadata a relay can observe (addresses, endpoint IDs, traffic volume): **unverified**. |
| **libp2p** | Similar infrastructure for NAT traversal | More parts to assemble; rust-libp2p is pre-1.0 ([repo](https://github.com/libp2p/rust-libp2p)). No advantage over iroh found for this app. |
| **WebRTC** | A signalling server and usually STUN/TURN servers | Available in webviews and via `flutter_webrtc` (all 5 platforms on pub.dev). Needs more server infrastructure than iroh, not less. Details **unverified**. |
| **Local network (mDNS)** | Devices on the same network, and a network that lets clients see each other | Works with no server at all. Guest Wi-Fi with client isolation blocks it (**unverified**, general networking knowledge). |
| **QR code / pairing code** | Camera or typing | Not a sync transport; the way to exchange public keys and invitations. Tauri has a mobile barcode-scanner plugin. |
| **Bluetooth** | Nothing external | No maintained cross-platform library for all 5 platforms was found; **unverified**. Not recommended as a base. |
| **File in the user's own cloud drive** | A cloud drive account | The drive is a third-party server storing the data. Acceptable only if the file is encrypted and the owner accepts that reading of the constraint. Useful as a manual backup/export path regardless. |

## 6. Role-based permissions without a trusted server

### The problem

With a server, the server checks the user's role on every request. Without one, every device holds data and runs code its owner controls, so:

1. **Write permission** can be enforced by everyone else: each operation is signed by its author, and every other device refuses operations the author's role did not allow. A modified app can still write whatever it wants locally, but nobody accepts it.
2. **Read permission** can only be enforced by never giving a device the plaintext: either the data is not sent to it, or it is sent encrypted under a key the device does not have.
3. **Revocation** is weaker than on a server. A removed member keeps everything their device already decrypted. Other devices learn of the removal only when the removal reaches them, and two admins can make conflicting changes while offline.

### What exists

| Approach | What it gives | Status |
|---|---|---|
| **Keyhive** (Ink & Switch) | A capability graph of signed delegations and revocations that is itself a CRDT, a group key agreement (BeeKEM) and encryption that keeps CRDT history usable ([design](https://github.com/inkandswitch/keyhive/blob/main/design/README.md)). Access levels include Relay, Read and Edit. Identity and key recovery are explicitly out of scope. | Research preview. "pre-alpha", unaudited. The [threat model](https://github.com/inkandswitch/keyhive/blob/main/design/threat_model.md) lists open gaps (labelled G1 to G3), for example a revoked member being able to re-seat a key. It also states that telling Read from Edit on content "is the CRDT layer's responsibility", and that it "cannot distinguish a genuinely old operation that arrives late from a back-dated one". |
| **p2panda-auth** | Groups whose members have levels `Pull`, `Read`, `Write`, `Manage`, with optional conditions such as a path; only `Manage` members can change the group; concurrent conflicting changes resolve the same way everywhere, by default with a cautious "strong removal" rule ([README](https://github.com/p2panda/p2panda/blob/main/p2panda-auth/README.md)). | Pre-1.0, released (0.8.3). No audit found (**unverified**). |
| **p2panda-encryption / p2panda-spaces** | Group key agreement without a server; a "data encryption" scheme where a group shares a symmetric key that is replaced when a member is removed ([README](https://github.com/p2panda/p2panda/blob/main/p2panda-encryption/README.md)); spaces tie encryption to auth groups and support nested groups for multi-device users ([README](https://github.com/p2panda/p2panda/blob/main/p2panda-spaces/README.md)). | Pre-1.0. The encryption README says the "high-level, easy-to-use integration layer" combining auth and encryption is still being worked on. |
| **UCAN** | A specification (v1.0.0) for signed, delegable capability certificates, with a revocation sub-specification ([spec](https://github.com/ucan-wg/spec/blob/main/README.md)). | The spec is published. It defines tokens, not sync, storage, key distribution or how peers agree on revocations offline. Implementations found are old or JS-only: Rust crate `ucan` last stable 0.4.0 (2023-06); npm `iso-ucan` 3.0.0 (2026-10). |
| **@localfirst/auth** | A signed chain of team membership and roles, with invitations and key rotation; TypeScript. | README: "This project is no longer maintained" ([README](https://github.com/local-first-web/auth/blob/main/README.md)), although npm shows 7.0.0 in 2026-10. A useful design reference. |
| **MLS (RFC 9420), e.g. `openmls` 0.9.2** | Standardised group key agreement. | Production-grade libraries exist, but MLS assumes a service that puts group changes in one order, which a serverless app lacks (**unverified** here; from the RFC). This is why Keyhive and p2panda built their own variants. |
| **Per-role encryption keys, hand-built** | One symmetric key per data scope, given to each authorised device by encrypting it to that device's public key; replaced when someone loses access. | Built from standard, audited primitives. The protocol around them would be ours and unaudited. |

### What is realistically achievable now

A design that uses only stable primitives and keeps the research-grade parts replaceable:

1. **Identity.** Each device generates a key pair. A person is a small group of device keys. The congregation is created by one founding key, which signs the first admin.
2. **Role certificates.** Admins sign statements "person X has role R from this point" and "role R is withdrawn from X". These form a hash-linked log that every device holds and can verify back to the founding key. This is the structure p2panda-auth, Keyhive and @localfirst/auth all use.
3. **Write enforcement.** Every data operation is signed and names the latest role-log entry its author had seen. Each device checks: was the author allowed to do this, given the role log? If not, drop it. This is reliable for honest devices and is the main protection the app needs (for example, a publisher cannot alter someone else's report or the territory assignments).
4. **Read scoping.** Split the data into a few scopes that match real roles (for example: programme visible to all; territories; service reports; personal and contact data). Each scope has its own key, and devices sync only the scopes they hold keys for. Keep the number of scopes small; every scope adds key-distribution work.
5. **Removal.** Withdraw the role, generate new keys for the affected scopes and distribute them to the remaining members. State plainly in the UI that a removed person keeps what their device already had.
6. **Conflicts between admins.** Adopt one fixed rule (for example p2panda's default: when in doubt, the removal wins) and keep the number of admins small.
7. **Recovery.** Decide what happens when the last admin device is lost. No library solves this; Keyhive lists recovery as out of scope. Options are a printed recovery key or a rule that N elders together can appoint a new admin.

Limits to state to the owner: this stops accidental and casual misuse and keeps relays and outsiders from reading anything. It does not stop a member with legitimate read access from copying data, and it is not audited cryptography. If congregation data needs protection against a determined insider or against device seizure, the answer is to store less, not to add more cryptography.

Use p2panda-auth and p2panda-spaces for steps 2 to 6 if the spike shows they work on all five platforms; they implement this design. Keep them behind an interface in the Rust core so they can be replaced by hand-written code or, later, by Keyhive.

## 7. Before committing: a two-week spike

1. One real screen (a meeting programme with a list, a form and a dialog) in Tauri and in Flutter. Test each with VoiceOver (macOS, iOS), TalkBack, NVDA, Narrator and Orca. Record what fails.
2. Run both on the oldest phone and PC the owner wants to support. Measure cold start, scroll smoothness and memory.
3. In Rust: two devices sync a signed log over iroh on the same Wi-Fi (mDNS) with no relay, then across networks with a relay. Build it for Android and iOS, not only desktop.
4. Try p2panda-auth for: add a member, change a role, remove a member while another device is offline.

## 8. Open questions for the owner

1. **Is a relay that forwards end-to-end-encrypted traffic without storing it acceptable?** If yes: iroh's public or a self-hosted relay gives sync across the internet. If no: sync works only between devices on the same local network (for example at the Kingdom Hall), by QR/file exchange, or through an always-on member device; iroh still works in that mode with mDNS only. Evolu is excluded either way because its relay stores data.
2. **Is a lookup service that stores only device network addresses (no congregation data) acceptable?** iroh's internet mode uses one (public, self-hosted, or the BitTorrent DHT variant).
3. **May an always-on congregation-owned device (a hall PC or an elder's desktop) act as a peer that others sync with?** Without one, two members' devices exchange data only when both are online at the same time; phones in particular rarely are (mobile background limits: **unverified**).
4. **Is an encrypted backup file in a member's own cloud drive acceptable?** It is a third-party server storing ciphertext.
5. **Who must not see what?** A concrete list of roles and what each may read and write. If every appointed brother may read everything and only writes are restricted, the design drops to steps 1 to 3 above and gets much simpler.
6. **How strong must removal be?** Is "a removed person keeps what they already had, gets nothing new" acceptable?
7. **What are the oldest devices to support?** Concrete models or OS versions (for example Android 8 phones, Windows 10 PCs with 4 GB RAM, iOS 15). This decides between Tauri and Flutter more than anything else.
8. **Which Linux?** Tauri 2 needs webkit2gtk 4.1 (Ubuntu 22.04+); Flutter supports Ubuntu 20.04+.
9. **How many congregations and devices per congregation?** Tens of devices is easy for any option; hundreds changes the sync design.
10. **Is the project open source, and under which licence?** Relevant for dependencies and for whether a security review by outsiders is possible.
11. **How is a lost admin device recovered?** (Section 6, step 7.)
12. **Is JW-specific data import needed** (from NW Publisher or Hourglass exports)? Not a stack question, but it affects the data model early.

## 9. What could not be verified

Collected from the **unverified** marks above:

- Screen-reader behaviour of WebView2, WKWebView and Android System WebView; completeness of Flutter's desktop accessibility bridges; Windows/macOS accessibility of the React Native forks; Avalonia accessibility outside Linux.
- Any performance, memory or app-size figure for any framework on low-end devices.
- Licences marked unverified in the tables (Flutter, Compose Multiplatform, MAUI, Avalonia, cr-sqlite).
- Whether React Native desktop forks force one shared core version; platform coverage of Tauri 3's CEF runtime.
- Ditto's licence terms, cloud requirement and transports; cr-sqlite's maintenance status.
- What metadata an iroh relay or address-lookup server can observe; WebRTC infrastructure details; availability of a cross-platform Bluetooth library; Wi-Fi client isolation behaviour; iOS/Android background execution limits.
- MLS's ordering requirement (stated from memory of RFC 9420); whether p2panda has had a security audit.
- Mobile maturity of Rust-native UI toolkits.
