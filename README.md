# SoquShield releases

This repository carries the signed Android APK of each SoquShield release. It holds no source code.

SoquShield is the Soqucoin wallet for Android and iOS. Google Play and the App Store carry the same builds.

## Install the APK

1. Open the latest release on the Releases page.
2. Download the `.apk` file. Take `SHA256SUMS` too when the release has one.
3. Check the file's SHA-256 against `SHA256SUMS` or the release notes.
4. Open the APK on your phone to install it.

Releases from 2.4.1 on carry `SHA256SUMS`. Older releases give each file's SHA-256 in their notes.

Every APK since 2.0.0 is signed with the same key. A new release installs over the one you have.
The signing certificate's SHA-256 digest is
`f274e1a60220ff095f9a4451cd0ac956450e9a0e3b619d44c1da10058830ede5`.
Run `apksigner verify --print-certs` on the APK to see it.

## Obtainium

Add `https://github.com/soqucoin/soqushield-releases` as the app's source.
If you added `soqucoin/soqushield` before, replace it with this address.

## Earlier releases

Releases 2.0.0 to 2.8.0 were first published at `soqucoin/soqushield`.
They're copied here with the same tags, notes and files. Each file's SHA-256 is unchanged.

Soqucoin Labs Inc.
