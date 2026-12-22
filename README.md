# MeireiRun releases

Signed Android builds of **MeireiRun**, an offline-first Python IDE with
NumPy, pandas, Matplotlib and OpenCV built in.

This repository contains release binaries and notes only.

## Install

1. Open the [latest release](https://github.com/smithded/meireirun-releases/releases/latest)
   on your phone and download the `.apk`.
2. Allow your browser or file manager to install unknown apps when Android asks.
3. Open the APK and confirm.

Once installed, MeireiRun checks for updates daily and installs them from
inside the app.

## Requirements

- Android 7.0 or later
- A **64-bit** device (arm64). Phones running a 32-bit Android build are not supported.

## Verify a download

Each release lists the APK's SHA-256. The release signing certificate
fingerprint will be published here with the first release:

```
SHA-256: (published with v1.0.0)
```

```sh
sha256sum MeireiRun-1.0.0.apk
apksigner verify --print-certs MeireiRun-1.0.0.apk
```

## For the app: update manifest

Every release carries an `update.json` asset, always reachable at:

```
https://github.com/smithded/meireirun-releases/releases/latest/download/update.json
```

Format: [docs/update-manifest.md](docs/update-manifest.md).
