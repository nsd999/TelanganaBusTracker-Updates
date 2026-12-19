# PrajaYatri — public OTA distribution

This repository is intentionally public because installed PrajaYatri apps must download signed APKs and the OTA manifest without authentication. Application source code, Worker source, website source, signing keys and credentials are maintained separately in the private source repository.

## Stable OTA manifest URL

`https://github.com/nsd999/TelanganaBusTracker-Updates/releases/latest/download/latest.json`

The manifest contains the exact versioned APK URL and SHA-256 digest. The Android app validates the manifest over HTTPS and verifies the downloaded APK checksum before requesting Android's package installer.

## Release assets

New releases created by the private repository's **Signed Android Release** workflow attach:

- `PrajaYatri-<version>.apk` — signed production APK.
- `latest.json` — manifest describing that exact APK.

Older releases may contain the historical `app-debug.apk` asset. Keep those releases and assets intact because older installed app builds may still reference them. The passenger website detects both the current versioned filename and the legacy filename.

## Compatibility and security

- Keep the package name `city.nsd.telanganabustracker.debug` unchanged.
- Sign every release with the same persistent production keystore.
- Never upload keystores, passwords, API tokens or private source code here.
- Do not delete historical releases or rename their assets.
- Android requires the user to approve APK installation; the app cannot silently install updates on ordinary consumer devices.

## Publishing

The private source repository builds the APK, verifies the signer and package identity, computes SHA-256, generates `latest.json`, then publishes both assets here using the `UPDATE_REPO_TOKEN` GitHub Actions secret. This repository is a distribution channel only, not the source of truth.
