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
- `appcast.xml` — the update feed the app reads; you don't need to download it.

Open the DMG and drag **Move My App** into **Applications**.

## Publisher trust

The app is signed with an Apple Developer ID and notarised by Apple, and the
notarisation ticket is stapled to the DMG, so a downloaded copy opens without
approval in **System Settings → Privacy & Security**.

## Updates

Move My App updates itself with [Sparkle](https://sparkle-project.org). About
once a day it reads `appcast.xml` from the latest release here; you can also
choose **Move My App → Check for Updates…**. That is the only network request
it makes: no account, no analytics, and Sparkle's system profiling is off.

An update is installed only if it is signed with the publisher's update key,
whose public half is built into the app, and it must also carry the same
Developer ID signature. Moved items and their records stay where they are
across updates. You can also update by hand: download the newer DMG and replace
the app in Applications.

## Verify a download

```sh
shasum -a 256 -c MoveMyApp-<version>.dmg.sha256.txt
spctl --assess --type open --context context:primary-signature --verbose=2 MoveMyApp-<version>.dmg
```

## Release process

Releases are built and published locally by an authenticated maintainer; this
repository runs no workflows. In the private source repository,
`scripts/release.sh <version>` builds the universal app, signs it with the
Developer ID certificate, notarises and staples the DMG, then signs it with the
update key and writes `appcast.xml`. The DMG, its checksum file and the appcast
are then uploaded to a `v<version>` release here.
