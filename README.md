# CHESS REALM

Generated Android Trusted Web Activity (TWA) project for **CHESS REALM**.

![App icon](app/src/main/ic_launcher-playstore.png)

## Project Summary

| Field | Value |
| --- | --- |
| App name | CHESS REALM |
| Short name | Chess |
| Package ID | `chessrealm.app` |
| Website URL | https://chessrealm.app/ |
| Verified host | chessrealm.app |
| Description | Command the Eternal Board · Seven Planes of Mastery |
| Version code | 5 |
| Version name | 5.0 |
| Generated at | 2026-11-27 16:09:36 UTC |

## What This Project Contains

- Native Android wrapper for your website using Trusted Web Activity.
- App launcher icons generated from the uploaded logo.
- Manifest, strings, package ID, and TWA config updated from the builder form.
- GitHub Actions workflow to build signed release APK and Play Store AAB artifacts.
- Default keystore for immediate test builds.
- Optional production keystore support through GitHub Actions secrets.

## Download APK and AAB From GitHub Actions

1. Open this repository on GitHub.
2. Go to the **Actions** tab.
3. Open the latest **Build Android TWA (APK & AAB)** workflow run.
4. Download the artifacts:
   - `TWA-Release-APK` for direct APK testing.
   - `TWA-Release-AAB` for Google Play Console upload.

## Signing Details

This project can build immediately with the included default keystore:

| Setting | Value |
| --- | --- |
| Keystore file | `app/keystore/keystore.jks` |
| Store password | `androidpassword` |
| Key alias | `myalias` |
| Key password | `androidpassword` |

For an existing Play Store app, use the same signing key as your current app. The builder can add your JKS as encrypted GitHub Actions secrets when you enable GitHub build and upload the keystore details. It never adds the keystore file to the source code. You can also add these repository secrets manually:

- `JKS_BASE64`
- `KEYSTORE_PASSWORD`
- `KEY_ALIAS`
- `KEY_PASSWORD`

The GitHub workflow automatically uses those secrets when they are present. If they are missing, it falls back to the included default keystore for test builds.

## App Version

The project uses version code **5** and version name **5.0**. For your first release, start with version code 1. For every Play Store update, increase the last version code shown in Play Console by one. Choose a user-friendly version name such as `1.0.1`.

## Domain Verification

The generated project includes an `assetlinks.json` file for the default bundled keystore:

- `assetlinks.json`
- `.well-known/assetlinks.json`

To hide the browser toolbar and complete TWA verification, upload that file to your website:

```text
https://chessrealm.app/.well-known/assetlinks.json
```

Default SHA-256 fingerprint:

```text
8B:C3:6C:62:6F:DC:28:A7:4A:95:E6:A6:C0:8E:17:AB:F8:84:CD:EE:CC:FD:79:45:57:4C:73:75:78:0F:D8:BF
```

If you use Google Play App Signing or your own production keystore, replace the fingerprint in `assetlinks.json` with the SHA-256 fingerprint from Google Play Console before uploading it to your website.

## Local Build Commands

```bash
./gradlew assembleRelease
./gradlew bundleRelease
```

Build outputs:

- APK: `app/build/outputs/apk/release/app-release.apk`
- AAB: `app/build/outputs/bundle/release/app-release.aab`
