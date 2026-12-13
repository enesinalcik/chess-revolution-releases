# Chess: Revolution Android APK Releases

This repository hosts official Android APK release assets.

## Mandatory APK asset naming and publishing rule

- Every newly built Android APK intended for public direct download must be attached to a **new GitHub Release** in this repository.
- The release asset filename must always be exactly: `Chess_Revolution.apk`.
- Use a distinct version tag/release for every app version (for example, `v2.1.4`). Never overwrite or delete older releases; retain release history for rollback and traceability.
- Before publishing, verify the APK's `applicationId`, `versionName`, and `versionCode` against the build and release notes.
- The stable download endpoint is:
  `https://github.com/enesinalcik/chess-revolution-releases/releases/latest/download/Chess_Revolution.apk`
- Website buttons and QR codes must use only this stable endpoint, never a version-specific asset URL.
- After creating a release, verify that the stable endpoint resolves to the newly published APK and that the downloaded file size/checksum matches the uploaded asset.
- Do not publish a release or change production distribution without explicit release approval from Enes. Building an APK does not itself authorize publishing it.
- Do not remove previous release assets as part of an update.

## Branded download QR artwork

- Hosted SVG artwork: `assets/android-download-qr.svg`
- Public artwork URL: `https://raw.githubusercontent.com/enesinalcik/chess-revolution-releases/main/assets/android-download-qr.svg`
- The artwork encodes the stable APK endpoint above. Its QR matrix and logo are currently loaded from external image URLs; for production website integration, prefer replacing these remote image references with a self-contained/static QR asset and verify physical-device scanning.
