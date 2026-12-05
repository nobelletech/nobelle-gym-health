# Security model

This document describes the threat model for Nobelle Gym & Health: the Android phone app, the Wear OS app, the static web dashboard and the Google Drive sync they share. This repository is also included as a submodule of `nobelletech/PROJECTS`, whose `SECURITY_MODEL.md` covers the other projects there.

It builds on these documents and does not replace them. When they disagree, they are the owner's policy and this file should be corrected.

- `docs/architecture.md`
- `docs/google-oauth-setup.md`
- `docs/runbook.md`
- `docs/capability-matrix.md`
- `Nobelle_Gym_And_Health_Devin_Build_Brief.md`, sections 24–27

Statements are labelled as **policy** (an owner-maintained requirement from those documents), **code** (behaviour observed in the source) or **assumption** (not confirmed by the owner). Designed or planned capabilities are not treated as implemented.

## System overview

There is no Nobelle backend, Firebase, Firestore or other developer-owned store. All personal data lives in protected device storage and in the signed-in user's own Google Drive `appDataFolder`, under the `drive.appdata` scope. Personal-data AI runs on-device only (**policy**, `docs/architecture.md`).

```text
Watch session -> durable watch record -> authenticated phone transfer ->
Room (phone) -> outbox -> Drive appDataFolder (immutable event chunks) ->
other devices / web
```

Trust domains: the phone app, the watch app (a separate installation), the browser and its script origin, Google identity and Drive, Health Connect and the apps that write to it.

## Components

Security findings are tagged with these component names.

| Component | Code | Boundary |
| --- | --- | --- |
| Gym Phone | `android/phone/`, `android/core-data/`, `android/core-health/`, `android/core-coaching/`, `android/core-model/`, `android/core-media/`, `content/` | Owner-scoped Room storage, Health Connect and imported measurements, coaching and analytics, outdoor GPS sessions. Imported records and media are untrusted input. |
| Gym Wear | `android/wear/`, phone `android/phone/src/main/java/com/nobelle/phone/wear/` | Watch and phone are distinct installations. Phone-mediated, expiring, revocable enrollment gates Data Layer transfer. Watch acknowledgements are distinct from Drive upload confirmation. |
| Gym Web and Drive Sync | `web/`, `drive-sync/`, `android/core-sync/`, `android/phone/src/main/java/com/nobelle/phone/auth/`, `.github/workflows/pages.yml` | Browser and phone each authorize Drive `appDataFolder` independently. Immutable event chunks cross device and account boundaries. The web dashboard is a static GitHub Pages build. |

## Entry points

| Entry point | Authentication | Who reaches it |
| --- | --- | --- |
| `EnrollListenerService` (`/nobelle` Data Layer messages: enrollment request and revoke) | Requires a stored owner. Requests become pending until the user approves them on the phone. Revoke checks only the installation ID (**code**). | Any paired Wear node running an app signed with the same key |
| `SyncListenerService` (`/nobelle/sync` messages) | HMAC-SHA256 per event with the enrollment token, deduplicated by `operationUuid` (**code**, `docs/capability-matrix.md`) | Any paired Wear node, rejected without a valid tag |
| Wear `WearEnrollListenerService` | Data Layer path filter | Paired phone |
| `MainActivity` (launcher, Health Connect rationale intents) | Android launcher and system intents | Local user and system |
| Health Connect reads and imports (`android/core-health/`) | Health Connect permissions granted by the user | Data written by other apps on the device |
| Drive `appDataFolder` chunks (`android/core-sync/`, `web/src/google/drive.ts`, `web/src/sync/`) | Google OAuth access token, `drive.appdata` scope | The signed-in user's own devices, and anyone holding that user's Google session |
| Web dashboard (GitHub Pages, `web/`) | Google Identity Services in the browser | Anyone on the internet can load the static page. Data appears only after the user grants Drive access. |
| Phone OAuth redirect (`net.openid.appauth.RedirectUriReceiverActivity`) | AppAuth browser PKCE | Browser redirect on the device |

## Assets

- **Policy:** personal records, health readings, workout and fasting history, outdoor GPS tracks, identifiers, conversations, embeddings and derived summaries. They may exist only in protected device storage and the user's own Drive. No developer backend, remote analytics or remote personal-data AI is permitted. Downloading a model is allowed. Uploading private prompts is not. Another app's cloud policy is not Nobelle's permission to upload its data.
- **Policy:** integrity of measurement provenance, consent, deletion tombstones and evidence-linked insights, which protect safety as well as confidentiality. Medical and clinical boundaries stay explicit.
- Google OAuth access tokens, the watch enrollment token (HMAC key) and the Android Keystore keys that wrap local identity and enrollment files.
- Owner identity, which is Google OIDC `issuer + subject` (`OwnerId`). Email is never the owner key (**policy**).

## Attackers

- Another app on the same phone, limited by Android's sandbox and permission model, including apps writing misleading data into Health Connect.
- A second paired Wear device, or a lost or stolen watch whose enrollment should be revoked.
- A lost or stolen phone, and attempts to extract data through backups.
- A malicious website or script injected into the web dashboard's origin while the user has granted Drive access.
- Someone who controls a shared device and switches Google accounts, testing cross-owner isolation.
- Compromised dependencies or the GitHub Pages build workflow.

These are candidate attackers drawn from the code and documents. The owner has not yet confirmed which are in or out of scope. A rooted or fully compromised OS and a compromised Google account are unresolved assumptions, not dismissed risks.

## Existing controls

**Code:**

- `EncryptedOwnerStore` keeps only the `OwnerId` and a Drive-consent marker, encrypted with an AES-GCM AndroidKeyStore key in `noBackupFilesDir`. Tokens are never persisted on the phone.
- `WatchEnrollmentStore` encrypts enrollment records with `EnrollKeystoreCipher`, uses owner-scoped hashed filenames and writes atomically.
- Phone and watch manifests set `android:allowBackup="false"`. The phone also declares `dataExtractionRules`.
- `OutdoorTrackService` and `PlanReminderReceiver` are not exported.
- Web `auth.ts` keeps the access token in module memory, and `web/src/sync/store.ts` keeps restored personal data in memory only, never in `localStorage`, `sessionStorage` or cookies.
- Drive access in web and Android is confined to `appDataFolder` (`spaces: "appDataFolder"`).
- The Pages workflow receives only the public OAuth client ID as a repository variable. No OAuth client secret exists in the web app or APK (**policy**, `docs/google-oauth-setup.md`).

**Policy, not all verified:** per-owner local data, permission and capability checks, expiring and revocable watch enrollment, immutable operation IDs and deletion tombstones. On-device AI insights are designed with a deterministic template fallback and are not implemented yet (`docs/capability-matrix.md`).

## Security invariants

**No remote personal data (CWE-359, CWE-201).** Personal data leaves the device only as Drive `appDataFolder` content under the user's own token. Code must not add analytics SDKs, crash reporters that capture personal fields, remote inference calls or any developer-owned endpoint. Network calls with personal payloads go only to Google Drive API endpoints through `DriveStore` implementations (`AndroidDriveStore`, `web/src/google/drive.ts`).

**Owner isolation (CWE-639).** Every local record and stored file is scoped to `OwnerId` (`issuer + subject`), and stores derive filenames from the owner (as `WatchEnrollmentStore` does). Remote events applied by `RemoteEventApplier` must belong to the signed-in owner. Keying data by email, or reading another owner's rows after an account switch, breaks this invariant.

**Watch authentication (CWE-306, CWE-345).** Workout events from the watch are accepted only with a valid HMAC tag under the current enrollment token and are deduplicated by `operationUuid`. Enrollment requests take effect only after approval on the phone. *Gap:* `EnrollListenerService.handleRevoke` deletes the enrollment when the installation ID matches, without authenticating the message or checking that it came from the enrolled node, so another paired Wear device running the genuine app can revoke enrollment and interrupt sync. It cannot read or change health data. The invariant that should hold is that revoke messages carry the same authentication as sync events, or at least come from the enrolled `sourceNodeId`.

**Token handling (CWE-522, CWE-312).** OAuth access tokens live in memory only (`DriveTokenHolder` on the phone, module state in `web/src/google/auth.ts`) and are never written to disk, URLs, service-worker caches or logs. Background sync obtains tokens silently through Play Services (`SilentDriveTokenProvider`). Scopes stay at `drive.appdata`. Requesting a broader Drive scope breaks this invariant.

**XSS in the web dashboard (CWE-79).** React escapes rendered values by default. Drive chunk contents are untrusted data, since any device of the user can write them. `dangerouslySetInnerHTML`, `innerHTML` or rendering URLs from chunk data bypass the default escaping and would expose the in-memory token.

**Untrusted imports (CWE-20, CWE-502).** Health Connect records, imported files, media, Data Layer messages and Drive chunks are untrusted. Wire formats are decoded with typed kotlinx.serialization decoders (for example `EnrollWire`), and enrollment messages are dropped on schema-version mismatch (**code**). Imported measurements keep their provenance and are never presented as Nobelle-recorded data (**policy**).

**Local storage and backups (CWE-530).** Sensitive local files live in `noBackupFilesDir`, wrapped with AndroidKeyStore keys. Backups stay disabled. Room databases rely on the Android app sandbox and are not separately encrypted (**code**: no database encryption is configured).

**Exported components (CWE-926).** Only components that a platform contract requires are exported: Data Layer listeners filtered to `/nobelle` paths, the launcher activity and Health Connect intents, and the AppAuth redirect. New services and receivers default to `exported="false"`.

**Supply chain (CWE-1357).** The Pages build runs `npm ci` from `web/package-lock.json` with `pages: write` and `id-token: write` permissions only. Its actions are pinned by major version tag.

## Out of scope and accepted risk

- **Policy:** remote personal-data inference and developer-owned storage are prohibited. They are requirements, not accepted risks.
- **Policy:** browser and Wear capability limits and medical or clinical boundaries must stay explicit to users.
- No additional accepted risks. Debug features are not blanket exclusions when a path from a relevant attacker to real data exists.

## Open questions

1. Which assets matter most: health-data confidentiality, measurement integrity, or both equally?
2. Is a second paired Wear device on the same phone a realistic attacker, or out of scope?
3. Are there accepted risks beyond the documented capability limits?
