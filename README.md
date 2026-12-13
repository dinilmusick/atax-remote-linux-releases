# ATAX Remote — Linux / CLI Releases

Public binary-only release channel for **ATAX Remote for Linux / CLI**.

> **Note:** This repository distributes packaged release archives, installer scripts, and release metadata only. The application source code is maintained in a private repository.

## Download & Install

1. Check [`latest.json`](./latest.json) or visit the [GitHub Releases](https://github.com/dinilmusick/atax-remote-linux-releases/releases) page to download `atax-remote-linux.tar.gz` or `install-atax-remote.sh`.
2. Verify the SHA-256 checksum (see below).
3. Extract and run the installer:

```bash
tar -xzf atax-remote-linux.tar.gz
./install-atax-remote.sh
```

## SHA-256 Verification

Verify the downloaded archive against the `sha256` field in [`latest.json`](./latest.json) or the release notes:

```bash
sha256sum atax-remote-linux.tar.gz
```

Confirm the output hash matches the published `sha256` digest exactly.

## Release Metadata (`latest.json`)

Automated clients and update checkers can poll `latest.json` on the `main` branch for the latest `versionName`, `downloadUrl`, `installerUrl`, `sha256`, `releaseNotes`, and `publishedAt` timestamp.
