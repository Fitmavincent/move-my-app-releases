# Move My App downloads

This public repository contains the official macOS installers for
[Move My App](https://movemyapp.netlify.app), which moves large app data and
developer caches to an external drive and leaves a verified link behind. The
application source remains in a separate private repository.

## Download

Download the newest package from the
[latest Move My App release](https://github.com/Fitmavincent/move-my-app-releases/releases/latest):

- `MoveMyApp-<version>.dmg` — universal application for Apple Silicon and
  Intel Macs, macOS 14 Sonoma or later.
- `MoveMyApp-<version>.dmg.sha256.txt` — its SHA-256 checksum.

Open the DMG and drag **Move My App** into **Applications**.

## Publisher trust

The app is signed with an Apple Developer ID and notarised by Apple, and the
notarisation ticket is stapled to the DMG, so a downloaded copy opens without
approval in **System Settings → Privacy & Security**.

Move My App has no updater and makes no network requests. To update, download
the newer DMG and replace the app in Applications; moved items and their
records stay where they are.

## Verify a download

```sh
shasum -a 256 -c MoveMyApp-<version>.dmg.sha256.txt
spctl --assess --type open --context context:primary-signature --verbose=2 MoveMyApp-<version>.dmg
```

## Release process

Releases are built and published locally by an authenticated maintainer; this
repository runs no workflows. In the private source repository,
`scripts/release.sh <version>` builds the universal app, signs it with the
Developer ID certificate, notarises and staples the DMG. The DMG and its
checksum file are then uploaded to a `v<version>` release here.
