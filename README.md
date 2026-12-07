<!-- SPDX-FileCopyrightText: 2026 The TotalDrop Contributors -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# TotalDrop Homebrew / Linuxbrew Tap

Official [Homebrew](https://brew.sh/) and Linuxbrew tap for **TotalDrop** (`totaldrop-cli`) — direct, end-to-end encrypted file, folder, and text transfers without accounts or cloud storage.

## Install

Once the first `cli-v*` GitHub release is published:

```sh
brew tap totaldrop-app/tap
brew install totaldrop-cli
```

Or in one command:

```sh
brew install totaldrop-app/tap/totaldrop-cli
```

## Security & Provenance

Every formula in `Formula/` installs prebuilt static binaries directly from official [TotalDrop GitHub Releases](https://github.com/totaldrop-app/totaldrop/releases) and verifies exact `SHA-256` digests matching `SHA256SUMS` and Sigstore OIDC build provenance (`.sigstore.json`).

## License

`GPL-3.0-or-later` — see [LICENSE](LICENSE).
