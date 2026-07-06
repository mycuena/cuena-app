# Cuena App Releases

This repository is the public release channel for Cuena desktop application builds.
It is intentionally lightweight: source code is not stored here. The repository
only provides a stable GitHub Releases location for downloadable installers and
updater metadata.

## Latest macOS download

Open the latest release page:

- https://github.com/mycuena/cuena-app/releases/latest

Direct download links:

- Apple Silicon Macs: https://github.com/mycuena/cuena-app/releases/latest/download/Cuena-0.2.4-arm64.dmg
- Intel Macs: https://github.com/mycuena/cuena-app/releases/latest/download/Cuena-0.2.4.dmg

If you are not sure which file to choose:

- Choose `arm64.dmg` for Apple Silicon Macs, including M1, M2, M3, and newer.
- Choose the plain `.dmg` file for Intel Macs.

## Release assets

Each release may include these macOS artifacts:

| Asset | Purpose |
| --- | --- |
| `Cuena-<version>-arm64.dmg` | Installer for Apple Silicon Macs |
| `Cuena-<version>.dmg` | Installer for Intel Macs |
| `Cuena-<version>-arm64-mac.zip` | Apple Silicon updater package |
| `Cuena-<version>-mac.zip` | Intel updater package |
| `latest-mac.yml` | Electron updater metadata |
| `*.blockmap` | Differential update metadata |

The `.dmg` files are the user-facing installers. The `.zip`, `.yml`, and
`.blockmap` files are used by the in-app updater.

## Installing on macOS

Cuena macOS builds are ad-hoc signed and are not Apple-notarized yet. If macOS
blocks the app on first launch:

1. Open the downloaded `.dmg`.
2. Drag `Cuena.app` into `Applications`.
3. In `Applications`, right-click or Control-click `Cuena.app` and choose `Open`.
4. Confirm the macOS prompt.
5. If macOS still blocks it, open `System Settings > Privacy & Security` and use
   `Open Anyway` for Cuena.

This approval is usually only needed the first time you open the app.

## Auto-update metadata

Cuena desktop builds can read updater metadata from:

- https://github.com/mycuena/cuena-app/releases/latest/download/latest-mac.yml

The app build must be packaged with this update base URL:

```text
https://github.com/mycuena/cuena-app/releases/latest/download/
```

## Versioning

Release tags use semantic version-style names such as:

```text
v0.2.4
```

A release tag should match the app version embedded in the packaged desktop
application.

## Notes for maintainers

When publishing a new macOS build:

1. Build the desktop app with the GitHub Releases update URL.
2. Verify both DMG files with `hdiutil verify`.
3. Verify both ZIP files with `unzip -t`.
4. Upload the DMG, ZIP, `latest-mac.yml`, and blockmap files to the matching
   GitHub Release.
5. Confirm `latest-mac.yml` is downloadable from the `/releases/latest/download/`
   URL.

