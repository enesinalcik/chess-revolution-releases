# Chess: Revolution Android APK Releases

This repository hosts the current official Android APK release for **Chess: Revolution**.

## Official APK Naming & Distribution Standard

- **Filename Format:** `Chess_Revolution_v<versionName>_vc<versionCode>.apk`
  - Current release: **`Chess_Revolution_v2.1.3_vc6.apk`** (`versionName: 2.1.3`, `versionCode: 6`, `applicationId: com.enes.chessrevolution`)
  - Future pattern example: `Chess_Revolution_v2.1.4_vc7.apk`
- **GitHub Release Tag:** Matches `v<versionName>` (e.g., `v2.1.3`).
- **Single Active APK Policy:** Only the currently approved APK release is retained in GitHub Releases. Once a new release asset is uploaded and download-verified (size + SHA-256), older APK releases and tags are removed so old APK download URLs no longer serve outdated builds.
- **Website & QR Resolution:** The web download button (`https://www.chessrevo.com/`) queries `https://api.github.com/repos/enesinalcik/chess-revolution-releases/releases/latest` and links directly to the versioned `.apk` asset (`browser_download_url`). Both the fallback manifest (`version-manifest.json`) and the ECC-H QR artwork target the exact versioned release URL (`https://github.com/enesinalcik/chess-revolution-releases/releases/download/v2.1.3/Chess_Revolution_v2.1.3_vc6.apk`).
- **Preservation:** Source code, legal repositories, and main repository Git history are preserved independently and never deleted during release cleanup.

## Branded Download QR Artwork

- Hosted SVG artwork: `assets/android-download-qr.svg` (self-contained ECC-H SVG with obsidian/gold frame and centered app emblem).
- Current encoded target: `https://github.com/enesinalcik/chess-revolution-releases/releases/download/v2.1.3/Chess_Revolution_v2.1.3_vc6.apk`
