# Organized (sws2apps): does it already do what Congregation Handler plans?

Researched 2026-12-14 from the project's own repositories, cloned that day:

| Repo | Role | Commit read | Licence |
|---|---|---|---|
| [sws2apps/organized-app](https://github.com/sws2apps/organized-app) | The app (frontend, PWA) | `053a0c9` (2026-12-13), v3.42.0 | MIT ([LICENSE](https://github.com/sws2apps/organized-app/blob/main/LICENSE)) |
| [sws2apps/sws2apps-api](https://github.com/sws2apps/sws2apps-api) | Backend API | `4c1811a` (2026-12-03), v3.53.0 | MIT ([LICENSE](https://github.com/sws2apps/sws2apps-api/blob/main/LICENSE)) |
| [sws2apps/sws2apps-docs](https://github.com/sws2apps/sws2apps-docs) | User guide (Docusaurus, `organized/docs`) | `d180628` (2026-12-12) | MIT ([LICENSE](https://github.com/sws2apps/sws2apps-docs/blob/main/LICENSE)) |

"Verified in code" below means I read the cited file at those commits. "Docs claim" means the project says so and I did not confirm it in code. The live sites (organized-app.com, guide.organized-app.com, about.organized-app.com) and the production deployment were not reachable from the research environment, so anything about what actually runs in production is **unverified**. No code from the repos was executed.

## 1. Verdict

**Build separately, and learn from Organized. Do not adopt it, and do not fork it as a base.**

- Organized is a mature, actively maintained, MIT-licensed app that covers meeting scheduling and field service reports well. It has **no territory feature** in the code.
- It **requires the project's central server** (a Node/Express API on top of Google Firebase Auth and Firebase Storage) for accounts, roles and sync. Self-hosting is described in the docs as future work. That conflicts with the "no server stores congregation data" constraint as the owner means it.
- Its "end-to-end encryption" is real in the sense that data fields are encrypted on the device before upload, but it is weaker than the docs say: the cipher is unauthenticated AES-CBC with a single-round MD5 key derivation, and **the congregation's access-code passphrase is sent to the server in clear** inside every publisher invitation code, which gives the server what it needs to decrypt everything in the "shared" class (names, schedules, reports). The server also holds user names, emails, roles, IP addresses and congregation identity in readable form.
- **Roles are enforced by the server**, which is exactly the trust the owner's design (signed changes, dumb store) wants to remove. Replacing that means rewriting auth, roles and sync, which is most of the hard part; a fork would keep only the UI and domain logic.
- It is a **PWA only**: no native apps on any of the 5 platforms.
- Worth reusing or studying (all MIT): the domain model, the role vocabulary, the two-scope key idea, the jw.org programme parser, the print templates, and the assignment autofill logic.

## 2. What it is

**Features** (README, [organized-app/README.md](https://github.com/sws2apps/organized-app/blob/main/README.md)): midweek and weekend meeting schedules with automatic import of the programme from jw.org, assignment autofill, field service reports (personal timer, monthly report submission, auxiliary pioneer applications, delegated reports), congregation and branch reports, field service groups and publisher records, meeting attendance, speakers catalogue and exchange of visiting speakers between congregations, language groups, upcoming events, PDF export of forms S-140, S-89, S-88, S-21, and offline use.

**Territories: not implemented.** A search of `src/` for "territor" finds only an icon, an illustration, a count field in the branch analysis report and translation strings such as "Congregation territories management" in a role description ([src/locales/en/congregation.json](https://github.com/sws2apps/organized-app/blob/main/src/locales/en/congregation.json)). There is no territory table in the local database ([src/indexedDb/tables/](https://github.com/sws2apps/organized-app/tree/main/src/indexedDb/tables)). The user guide mentions territories as something users will be able to see ([faq/security.md](https://github.com/sws2apps/sws2apps-docs/blob/main/organized/docs/faq/security.md), [faq/features.md](https://github.com/sws2apps/sws2apps-docs/blob/main/organized/docs/faq/features.md)); that is ahead of the code. A dated roadmap is **unverified**.

**Platforms: PWA only.** The README says "Organized is a Progressive Web App (PWA) that runs in any modern browser". The FAQ says "Currently, the app is not available in any app stores" and that native wrapper apps are being worked on ([faq/general.md](https://github.com/sws2apps/sws2apps-docs/blob/main/organized/docs/faq/general.md)). The app repo contains no Capacitor, Tauri, Electron or similar wrapper ([package.json](https://github.com/sws2apps/organized-app/blob/main/package.json)).

**Maturity** (git history and GitHub API, 2026-12-14):

- First commit 2022-02-24; tag `v1.0.0` 2022-09-25; `v2.0.0` 2022-11-22; `v3.0.0` 2024-12-01; latest `v3.42.0` 2026-12-12. 341 tags. The GitHub repo itself was created 2023-02-25, so the earlier history was carried over from a predecessor repo.
- 2026 releases: v3.35.0 (18 Jan), v3.36.0, v3.37.0, v3.37.1 (Feb), v3.38.0 (3 Jul), v3.38.1 (Aug), v3.39.0, v3.40.0, v3.40.1 (Sep), v3.41.0 (5 Oct), v3.42.0 (12 Dec). Roughly monthly, with a gap from late February to July.
- 5,686 commits, of which about 2,900 are bots (dependabot, semantic-release). 23 distinct author names in `git shortlog`, several of them the same person; human commits are concentrated in two or three people (`rhahao`/`sws2apps-admin`, `ux-git`).
- 202 stars, 46 forks, 61 open issues and pull requests combined (GitHub's `open_issues_count`).
- Translated through Crowdin; READMEs in 10 languages.
- Usage numbers (congregations, users, countries) are shown in the README as live badges read from the production API; the values are **unverified**.

**Who is behind it.** "Scheduling Workbox System" (sws2apps), described as volunteer Jehovah's Witnesses from several countries working in their spare time, funded by donations ([faq/team.md](https://github.com/sws2apps/sws2apps-docs/blob/main/organized/docs/faq/team.md)). It is not an official product of the organisation; the README tells users to get approval from their body of elders and to check branch guidance first.

## 3. Licence

All three repos are MIT, with no additional restrictions found in the LICENSE files or `package.json` (`"license": "MIT"` in both the app and the API). Copyright holder is "Scheduling Workbox System". MIT permits using, forking and copying code into a differently licensed project, provided the copyright notice is kept. The programme parser [`meeting-schedules-parser`](https://github.com/sws2apps/organized-app/blob/main/package.json) is a separate npm dependency from the same team; its licence was not checked (**unverified**).

## 4. Architecture and stack (verified in manifests and source)

**App** ([package.json](https://github.com/sws2apps/organized-app/blob/main/package.json)): React 19, TypeScript, Vite, MUI 9 with Emotion, Jotai for state, TanStack Query, React Router, i18next. Local storage is **IndexedDB through Dexie 4** ([src/indexedDb/appDb.ts](https://github.com/sws2apps/organized-app/blob/main/src/indexedDb/appDb.ts)). PDFs with `@react-pdf/renderer`. Offline through a Workbox service worker ([workbox.config.ts](https://github.com/sws2apps/organized-app/blob/main/workbox.config.ts)). Sync runs in a web worker ([src/services/worker/](https://github.com/sws2apps/organized-app/tree/main/src/services/worker)). Encryption with `crypto-es`. Sign-in through the Firebase client SDK. Error reporting to Sentry. Tests are Cypress end-to-end tests.

**Backend** ([package.json](https://github.com/sws2apps/sws2apps-api/blob/main/package.json), [docs/architecture.md](https://github.com/sws2apps/sws2apps-api/blob/main/docs/architecture.md)): Node 24, Express 5, TypeScript, `firebase-admin`. It uses Firebase Authentication for identities and **Firebase Storage as its database**: each user and each congregation is a set of text blobs under `v3/users/<id>/…` and `v3/congregations/<id>/…`, each blob encrypted again with a server-held key before upload ([src/platform/firebase/storage.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/platform/firebase/storage.ts), [src/platform/encryption/encryption.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/platform/encryption/encryption.ts)). Congregations are held in an in-memory cache loaded at startup ([src/modules/congregations/README.md](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/congregations/README.md)). It also sends email (nodemailer), looks up IP location (`geoip-lite`) and logs to Better Stack (`@logtail/node`).

**Hosting.** The API is deployed to Koyeb by its CD workflow ([.github/workflows/deploy.yml](https://github.com/sws2apps/sws2apps-api/blob/main/.github/workflows/deploy.yml)); production host is `api-v3.organized-app.com` per the README badges. The app's `vercel.json` allows connections to `*.organized-app.com`, a Koyeb staging host, Firebase/Google identity endpoints, jw.org and Better Stack ([vercel.json](https://github.com/sws2apps/organized-app/blob/main/vercel.json)). Firebase project region is **unverified**.

## 5. Data handling and encryption

### What is on the device

Everything the user is allowed to see, in IndexedDB, **not encrypted at rest**: Dexie is used without an encryption layer, and the two congregation passphrases are stored in the settings row as typed ([useCongregationMasterKey.tsx](https://github.com/sws2apps/organized-app/blob/main/src/features/app_start/vip/congregation_create/congregation_master_key/useCongregationMasterKey.tsx): `'cong_settings.cong_master_key': tmpMasterKey`). The README's "multiple layers of on-device encryption" and the FAQ's "app PIN code" have no counterpart I could find in the code (a PIN icon exists, no PIN feature): treat both as docs claims, **not verified**.

### How encryption works (verified in code)

- Two scopes, set per field in a table ([src/constants/table_encryption_map.ts](https://github.com/sws2apps/organized-app/blob/main/src/constants/table_encryption_map.ts)): `shared` (encrypted with the **access code** key; most data, including person names, contact details, assignments, schedules, reports, attendance), `private` (encrypted with the **master key** key; birth dates, disqualification notes, visiting-speaker data), and `public` (not encrypted).
- When a congregation is created, the client generates a random 32-byte key for each scope, encrypts it with a passphrase the admin types (master key: at least 16 characters; access code: at least 8), and uploads the wrapped key to the server. The data fields are then encrypted with the random key ([useCongregationMasterKey.tsx](https://github.com/sws2apps/organized-app/blob/main/src/features/app_start/vip/congregation_create/congregation_master_key/useCongregationMasterKey.tsx), [useCongregationAccessCode.tsx](https://github.com/sws2apps/organized-app/blob/main/src/features/app_start/vip/congregation_create/congregation_access_code/useCongregationAccessCode.tsx), [backupUtils.ts `dbExportDataBackup`](https://github.com/sws2apps/organized-app/blob/main/src/services/worker/backupUtils.ts)).
- The cipher is `AES.encrypt(data, passphrase)` from `crypto-es` 3.1.3 with default settings ([src/services/encryption/index.ts](https://github.com/sws2apps/organized-app/blob/main/src/services/encryption/index.ts)). In that library a string key selects the OpenSSL-compatible password mode: **AES-256-CBC, key and IV derived with EvpKDF = MD5, 1 iteration, 8-byte salt, no authentication tag** (read in the published package: `dist/cipher-core.mjs`, `dist/evpkdf.mjs`, defaults "hasher: MD5, iterations: 1"). Consequences: the wrapped keys on the server are protected only by the passphrase with a fast hash, so an 8-character access code is open to offline guessing by whoever holds the blob; and ciphertexts are not integrity-protected, so the server could alter records undetected.
- Changes are **not signed**. Nothing ties a record to the device or person that wrote it.
- The server wraps every stored blob a second time with its own key (`SEC_ENCRYPT_KEY`). That protects against someone reading the storage bucket without the API's secret; it does not protect against the operator.

### What goes to the server and what it can read

Readable by the server (verified in [user.types.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/users/types/user.types.ts), [congregations.types.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/congregations/types/congregations.types.ts)):

- Each user's first and last name, email (in Firebase Auth), global role, congregation roles, the id of the person record they are bound to and of persons they act as delegate for, MFA secret, and every session with IP address, city/country from the IP, browser and OS.
- Congregation name, number, country, circuit, Kingdom Hall address and coordinates, meeting days and times, and the list of member accounts with roles.
- Record identifiers and the per-dataset change timestamps used for sync. `person_uid` and event ids are `public` fields.

Encrypted before upload: the field values listed as `shared` or `private` above.

**Could the server read the encrypted data? For the `shared` scope, yes, as the code stands.** A publisher's invitation code is built on the admin's device as `<country><congregation prefix>-<random id>-<access code passphrase>` ([useInvitationCode.tsx, `codeNew += \`-${congLocalAccessCode}\``](https://github.com/sws2apps/organized-app/blob/main/src/features/congregation/app_access/user_details/invitation_code/useInvitationCode.tsx)). The publisher's device posts the whole code to `POST /api/v3/pockets/signup` ([src/services/api/pocket.ts](https://github.com/sws2apps/organized-app/blob/main/src/services/api/pocket.ts)). The server splits off the last segment and uses it to decrypt the wrapped access-code key it stores ([invitation-code.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/pockets/invitation-code.ts), [pocket-invitation.service.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/pockets/pocket-invitation.service.ts), [pocket-authentication.service.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/pockets/pocket-authentication.service.ts)). So on every publisher sign-up the server process holds, in memory, the key to all `shared` data of that congregation. I found no code that stores or logs it, but the design depends on the operator not doing so.

For the `private` scope the passphrase stays on devices in normal use. One exception: deleting a congregation sends the master key to the server, which checks it by decrypting the wrapped key ([useDeleteAccount.tsx](https://github.com/sws2apps/organized-app/blob/main/src/features/my_profile/security/delete_account/useDeleteAccount.tsx), [congregation-administration-security.service.ts `deleteAuthorizedCongregation`](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/congregation-administration/services/congregation-administration-security.service.ts)). The server also hands the wrapped master key to any member whose role is in a list of ten roles ([master-key-roles.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/domain/users/master-key-roles.ts)).

### Docs claims against the code

| Docs claim | Source | What the code shows |
|---|---|---|
| "only end-to-end encrypted information passes through our secure servers – completely unreadable by anyone, including our team" | README | Names, emails, roles, IPs, congregation identity are plaintext. The access-code passphrase reaches the server at publisher sign-up. |
| "Without knowing your encryption key, no one on the Internet can access your congregation data, including the Organized app team" | [faq/security.md](https://github.com/sws2apps/sws2apps-docs/blob/main/organized/docs/faq/security.md) | True for the `private` scope in normal use. Not true for `shared` (see above). |
| "multi-layered industry-standard encryption techniques" | same | AES-256-CBC with MD5 single-round key derivation and no authentication is the legacy OpenSSL default, not current practice. |
| "We collect only the bare essentials (name, email, device ID and IP address)" | README | Consistent with the server types, plus IP-derived location, roles and congregation metadata. |
| "stealing the encryption code alone would not be enough" because access is restricted to authorised users | same | Consistent: the server gates downloads by account and role. That is a server-trust control, not a cryptographic one. |

## 6. Accounts and roles (verified in code)

- **Two account types.** "VIP" (baptized brothers) sign themselves up with Google, GitHub, Microsoft or Yahoo OAuth or a passwordless email link through Firebase Auth, with optional TOTP or email one-time codes ([src/services/firebase/auth.ts](https://github.com/sws2apps/organized-app/blob/main/src/services/firebase/auth.ts), [auth module README](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/auth/README.md), [mfa README](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/mfa/README.md)). "Pocket" accounts (publishers, students) have no login: they are created by an admin and activated once with an invitation code, then identified by a signed session cookie ([pockets README](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/pockets/README.md)).
- **Joining a congregation.** A VIP account is self-created but has no access until a congregation admin adds it or approves its join request ([congregation-administration README](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/congregation-administration/README.md)). Creating a congregation is open to any signed-in VIP; the server checks the name against an external congregation directory service run by the same team ([congregation-creation.service.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/congregations/services/congregation-creation.service.ts), `APP_CONGREGATION_API` in [.env.example](https://github.com/sws2apps/sws2apps-api/blob/main/.env.example)). So accounts are not admin-only by invitation, though congregation access is admin-granted.
- **Role model.** 16 roles: admin, coordinator, secretary, service_overseer, field_service_group_overseer, midweek_schedule, weekend_schedule, public_talk_schedule, attendance_tracking, publisher, view_schedules, elder, ms, group_overseers, language_group_overseers, duties_schedule ([app-role.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/domain/users/app-role.ts)). They map to capabilities such as `scheduleEditor`, `reportEditorRole`, `personViewer` ([user-capabilities.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/domain/users/user-capabilities.ts)).
- **Enforcement is on the server.** On download, the server decides by role which datasets to return, and for publishers which person records and which fields of them ([users-backup.service.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/users/services/users-backup.service.ts)). On upload, it accepts each dataset only from roles allowed to edit it ([congregation-backup.service.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/backups/congregation-backup.service.ts)). Cryptographically there are only two tiers (access code, master key); everything finer is the server's decision. The client also hides UI by role, which is not a security boundary.
- There is a global operator role (`admin` in `UserGlobalRoleType`) with an administration module for users, congregations and feature flags, and a separate console app ([administration module](https://github.com/sws2apps/sws2apps-api/tree/main/src/modules/administration), [sws2apps-console](https://github.com/sws2apps/sws2apps-console)).

## 7. Sync model (verified in code)

- The feature is called "backup". A web worker compares per-dataset timestamps with the server, downloads the datasets that changed, decrypts them, merges into IndexedDB, re-encrypts the local state and uploads it; up to 3 tries, 10 seconds apart ([backupAction.ts](https://github.com/sws2apps/organized-app/blob/main/src/services/worker/backupAction.ts), [backupUtils.ts](https://github.com/sws2apps/organized-app/blob/main/src/services/worker/backupUtils.ts)).
- **Conflicts:** last writer wins per field. Most fields are stored as `{ value, updatedAt }` and the merge keeps the newer `updatedAt` (`syncFromRemote` in `backupUtils.ts`). Deletions are `_deleted` flags. Timestamps come from device clocks. The server does the same merge only for congregation settings ([incoming-data-merge.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/backups/incoming-data-merge.ts)); other datasets are stored as uploaded.
- The backend's own design note records that concurrent uploads to the same blob can silently drop a change, "the last writer wins", with a fix proposed and not yet implemented as of 2026-09-06 ([docs/proposals/per-file-persistence-queue.md](https://github.com/sws2apps/sws2apps-api/blob/main/docs/proposals/per-file-persistence-queue.md)).
- **Offline:** the app works on local data without a connection; sign-in, sync, submitting reports to the secretary and speaker exchange need the server (docs claim, [faq/general.md](https://github.com/sws2apps/sws2apps-docs/blob/main/organized/docs/faq/general.md); consistent with the code paths read). The docs also say a single user can use the app on one device without syncing.
- **Server required:** yes, for accounts and any sharing between devices. There is no device-to-device or bring-your-own-storage path.
- **Self-hosting:** not supported for users. The FAQ answers "We are currently working on this. With future updates, you will be able to run Organized on your own server with your own database" ([faq/security.md](https://github.com/sws2apps/sws2apps-docs/blob/main/organized/docs/faq/security.md)). Technically the API can be run locally against Firebase emulators for development ([LOCAL_ENVIRONMENT_SETUP.md](https://github.com/sws2apps/organized-app/blob/main/LOCAL_ENVIRONMENT_SETUP.md)); a production self-host would need one's own Firebase project, mail account and a replacement for the team's congregation directory service, none of which is documented.

## 8. Accessibility and performance

- **Accessibility.** No stated accessibility target, audit or statement in the READMEs, contribution guide or user guide. The only mention is one line in the instructions for AI coding agents: "Use semantic HTML, ARIA labels, and ensure keyboard navigation and screen reader support" ([agents.md](https://github.com/sws2apps/organized-app/blob/main/agents.md)). No automated accessibility checks in dependencies or CI (no axe, no jsx-a11y lint plugin in `package.json`). The source has 79 `aria-` attributes across about 1,560 `.tsx` files; MUI components add their own, so this is a weak signal, but it suggests accessibility has not been worked on systematically. Actual screen-reader behaviour is **unverified**.
- **Performance.** Docs claim "fast performance" and that a PWA "even work[s] on less-powerful or niche devices" (README). In the code: sync runs off the main thread in a worker, which helps. Against that, the stack is heavy for old devices (React, MUI with runtime CSS-in-JS, client-side PDF rendering, Swiper, Lottie), and whole datasets are decrypted and re-encrypted in JavaScript on each sync. No performance budget or low-end device testing was found. Measured performance is **unverified**.

## 9. Gaps against the owner's constraints

| Constraint | Organized | Gap |
|---|---|---|
| No server ever holds readable congregation data | Central server holds accounts, names, emails, roles, IPs, congregation identity in clear, and can obtain the `shared` key | **Fails** |
| Signed, end-to-end-encrypted changes | Field-level encryption, weak key derivation, no authentication, no signatures | **Fails** on signing and integrity |
| Sync through a dumb store (relay, WebDAV, S3) | Sync through an API that understands roles and datasets, on Firebase | **Fails**; not pluggable |
| Accounts created only by admins via one-time invitations | Publishers: yes (but the code embeds the access code). Brothers: self-signup with OAuth or email, then admin approval | Partly |
| Strict admin-assigned roles | Yes, 16 roles, admin-assigned, enforced by the server | Meets the feature, not the trust model |
| Native on Windows, macOS, Linux, iOS, Android | PWA in a browser; store apps "being worked on" | **Fails** |
| Fast on old devices | Unmeasured; heavy web stack | Unknown, at risk |
| Accessibility paramount | No evidence of systematic work | Unknown, likely weak |
| Meetings and programme sharing | Strong | Meets |
| Preaching hours | Strong | Meets |
| Territories | Absent | **Fails** |
| Easy sync for non-technical users | Sign in and it syncs; two passphrases to manage | Meets (because of the central server) |

## 10. Options

**A. Adopt as-is.**
For: free, works today, maintained, translated, covers meetings and reports. Against: fails the central constraint (their server, Firebase), no territories, no native apps, encryption weaker than advertised, dependent on a small volunteer team and its hosting.
Only sensible if the owner drops the no-server constraint.

**B. Contribute upstream.**
For: territories and accessibility work would benefit an existing user base; the team invites contributions. Against: the owner's core requirements (no trusted server, signed changes, dumb store, native shells) are architectural and contradict how Organized works; upstream has stated a different direction (self-hostable server, native wrappers around the PWA). Small fixes are realistic, for example reporting that the invitation code carries the access code, or moving to an authenticated cipher. The larger changes are not.

**C. Fork.**
For: MIT allows it; a large React UI, domain logic, forms and translations come for free. Against: the parts to replace are auth (Firebase), role enforcement (server), sync (dataset upload with last-writer-wins) and storage layout, and the UI is written against those assumptions (account types, "backup" flow, key prompts). It also fixes the stack to React + MUI + IndexedDB, which the owner has not chosen and which may not meet the accessibility and old-device constraints. The fork would diverge at once and carry about 1,560 component files the owner did not write.

**D. Build separately, learn from it (recommended).**
For: keeps the design the constraints require; stack stays the owner's choice. Against: all features must be built, including the ones Organized already has.
What to take from Organized:

- The domain model: person records with per-field timestamps, assignment codes, field service groups, report shapes, the branch report calculations ([src/definition/](https://github.com/sws2apps/organized-app/tree/main/src/definition), [src/services/app/](https://github.com/sws2apps/organized-app/tree/main/src/services/app)).
- The role vocabulary and capability mapping as a starting list ([user-capabilities.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/domain/users/user-capabilities.ts)).
- The idea of separate key scopes for general and sensitive data, done with one key per scope, an authenticated cipher and a real password KDF or no passwords at all.
- The jw.org programme import (`meeting-schedules-parser`) and the print templates ([src/views/](https://github.com/sws2apps/organized-app/tree/main/src/views)).
- The autofill logic ([src/services/app/autofill.ts](https://github.com/sws2apps/organized-app/blob/main/src/services/app/autofill.ts)).
- Lessons to avoid: secrets inside invitation codes, device-clock last-writer-wins without signatures, role checks that live only on a server, lost updates from whole-blob writes.
- An import path from an Organized export would ease migration for congregations already on it ([export code](https://github.com/sws2apps/organized-app/tree/main/src/features/congregation/settings/import_export)).

## 11. Not verified

- Anything on the live sites: organized-app.com, guide.organized-app.com, about.organized-app.com, the privacy policy, the status page.
- That production runs the code in the repos, and where the Firebase project and Koyeb service are located.
- User, congregation and country counts.
- Whether the server logs request bodies (which would capture invitation codes). The logging middleware was not read in full.
- Real-world accessibility and performance on old devices.
- Status and timeline of native wrapper apps, self-hosting and territories.
- Licence of `meeting-schedules-parser` and of the `sws2apps-console` source (GitHub lists the latter as MIT).
- How the visiting-speaker key exchange between congregations works in detail (`speakers_key`, per-congregation access keys in [congregations.types.ts](https://github.com/sws2apps/sws2apps-api/blob/main/src/modules/congregations/types/congregations.types.ts)).
