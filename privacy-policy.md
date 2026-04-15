# Privacy Policy for Ragdoll

Last updated: 2026-04-14

## 1. Scope

This Privacy Policy explains how Ragdoll (the "App") handles information when you use the Android and Desktop versions.

Ragdoll is a client app for personal/self-hosted media servers (including Lyrion Music Server integrations) and local music libraries.

## 2. Information We Process

Ragdoll primarily processes data on your device.

### A) Information you configure
- Media server profile details, such as server name and base URL.
- Authentication mode and credential references.
- Credentials you enter (for example username/password or token), stored locally in secure storage.

### B) Local library information
- Library root identifiers (for example Android tree URIs or desktop folder paths you select).
- Track/library metadata needed for indexing and browsing (for example title, artist, album, genre, duration, URI/path references, and artwork references).

### C) App-owned local data
- Local playlists and playlist items.
- Local settings (for example theme, selected library source, mix size, equalizer state).
- Cached browse/favorites/playback metadata to support offline-first and faster loading.

### D) Optional network lookup data
- If you enable metadata enrichment in the App settings, the App may send track lookup fields (title, artist, album, duration bucket) to MusicBrainz to resolve canonical metadata. This feature can be disabled at any time from within the App. When enabled, MusicBrainz — a US-based nonprofit — acts as an independent data controller and their own privacy policy governs how they handle that data.

## 3. What We Do Not Do

- We do not require a Ragdoll cloud account.
- We do not run ad networks in the App.
- We do not sell personal data.
- We do not include Firebase Analytics, Crashlytics, Sentry, or similar telemetry SDKs in this repository state. If any telemetry SDK is added in a future version, we will notify users in advance and clearly indicate the purpose for which it is being used.

## 4. How Information Is Used

The legal basis for processing under Argentine Law 25.326 is the performance of the service you have requested by installing and using the App.

We use processed information to:
- connect to your configured media server(s),
- authenticate requests you initiate,
- browse libraries and favorites,
- control playback and queue operations,
- persist your local playlists and settings,
- provide offline-first behavior and local cache fallback,
- enrich local metadata when enabled by you.

## 5. Data Sharing and Recipients

Depending on how you use the App, data may be transmitted to:
- your configured media server(s) (for example LMS/compatible providers),
- MusicBrainz (metadata lookup requests only, and only if you have enabled this feature).
- platform/OS services required for storage, notifications, or media playback.

Ragdoll does not operate a central backend in this repo state that receives your in-app data by default.

## 6. Storage and Security

- App data is stored locally using SQLDelight-backed databases.
- Android credentials are stored in encrypted shared preferences backed by Android Keystore.
- Desktop credentials are stored encrypted at rest in user preferences using an app-managed key.
- Secrets are intended to remain local and are not meant to be logged.

**Important:** If you configure a server URL using plain `http://` instead of `https://`, your traffic will be transmitted without transport encryption over the network path. We strongly recommend using `https://` for all server connections.

## 7. Permissions (Android)

Ragdoll currently declares these Android permissions:
- `INTERNET` (server communication),
- `FOREGROUND_SERVICE` and `FOREGROUND_SERVICE_MEDIA_PLAYBACK` (playback service),
- `POST_NOTIFICATIONS` (media/foreground notifications, where applicable).

For local library access on Android, folder access is granted via system picker and persisted read-only URI permission.

This list reflects the current release and may be updated as features change.

## 8. Retention and Deletion

Data is retained on your device until you remove it.

Examples:
- Removing a server profile removes associated secure credential entries.
- Removing a local library root deletes its indexed local-library database rows.
- You can also clear app data or uninstall to remove locally stored data.

## 9. Children's Privacy

The App is not directed to children under 13, and we do not intentionally collect personal data from children.

## 10. Your Rights (Habeas Data)

Under Argentine Law 25.326, you have the following rights over your personal data:

- **Access:** You may request information about what personal data is held about you.
- **Rectification:** You may request correction of inaccurate or incomplete data.
- **Deletion:** You may request erasure of your personal data.
- **Confidentiality:** You may request that your data not be shared with third parties.

Because most data processed by Ragdoll is local-device data under your direct control, these rights are usually exercised directly in-app or by deleting local app data.

For formal requests, contact: aggressive.cats@gmail.com.

You may also file a complaint with the Agencia de Acceso a la Información Pública (AAIP), the Argentine data protection authority, at [www.argentina.gob.ar/aaip](https://www.argentina.gob.ar/aaip).

## 11. International Processing

If you connect to external services (for example self-hosted servers or MusicBrainz), data may be processed in jurisdictions outside Argentina, depending on those services. In the case of MusicBrainz, data is processed in the United States. By enabling metadata enrichment, you acknowledge this international transfer.

## 12. Changes to This Policy

We may update this policy from time to time. The "Last updated" date will reflect the latest revision.

## 13. Contact

Data controller / publisher: Aggressive Cats
Contact: aggressive.cats@gmail.com
Governing law: República Argentina — Ley 25.326 de Protección de los Datos Personales

