# Mobile Release Automation (Fastlane + GitHub Actions)

This project uses **Fastlane** and **GitHub Actions** (`.github/workflows/release.yaml`) to build, sign, and distribute Android (`com.tewelde.rijksmuseum`) and iOS (`com.tewelde.rijksmuseum` / **Heirloom**) releases.

---

## Required GitHub Secrets

Configure these under **Settings → Secrets and variables → Actions → Repository secrets**.

### Shared (Android & iOS)

| Secret | Required For | Expected Value |
| --- | --- | --- |
| `SECRETS_BASE64` | Android & iOS builds (already used by `deploy.yaml`) | Base64-encoded contents of `secrets.properties` containing `rijksmuseum.api.key`, `rijksmuseum.keystore.password`, `rijksmuseum.key.alias`, and `rijksmuseum.key.password`. |

### Android

| Secret | Required For | Expected Value |
| --- | --- | --- |
| `ANDROID_KEYSTORE_BASE64` | `android-firebase`, `android-play` | Base64-encoded `keystore/rijksmuseum.jks` release keystore file. |
| `PLAY_SERVICE_ACCOUNT_BASE64` | `android-play`, `android-promote-prod` | Base64-encoded Google Play Console service account JSON key (decoded to `release/play-account.json`). |
| `FIREBASE_APP_ID_ANDROID` | `android-firebase` | Firebase Android App ID (e.g. `1:1234567890:android:abcdef123456`). |
| `FIREBASE_SERVICE_ACCOUNT_BASE64` | `android-firebase` | Base64-encoded Firebase service account JSON key with *Firebase App Distribution Admin* role (decoded to `release/firebase-app-distribution.json`). |
| `FIREBASE_TESTER_GROUPS` *(optional)* | `android-firebase` | Comma-separated Firebase tester group aliases (defaults to `testers`). |

### iOS

| Secret | Required For | Expected Value |
| --- | --- | --- |
| `APP_STORE_CONNECT_API_KEY_KEY_ID` | `ios-testflight`, `ios-submit-prod` | App Store Connect API Key ID (10-character key ID). |
| `APP_STORE_CONNECT_API_KEY_ISSUER_ID` | `ios-testflight`, `ios-submit-prod` | App Store Connect API Issuer ID (UUID). |
| `APP_STORE_CONNECT_API_KEY_KEY` | `ios-testflight`, `ios-submit-prod` | Base64-encoded contents of the `.p8` App Store Connect API private key file (`is_key_content_base64: true`). |
| `MATCH_GIT_URL` *(optional)* | `ios-testflight` | Git repository URL storing encrypted Fastlane Match certificates and provisioning profiles (defaults to `https://github.com/fethij/ios-certificates.git`). |
| `MATCH_GIT_BASIC_AUTHORIZATION` | `ios-testflight` | Base64-encoded `username:personal_access_token` for accessing the Match certificates repository (defaults to `https://github.com/fethij/ios-certificates.git`). |
| `MATCH_PASSWORD` | `ios-testflight` | Passphrase used by Fastlane Match to decrypt certificates/profiles. (If blank locally, `fastlane ios build` falls back to an unsigned build.) |
| `MATCH_GIT_BRANCH` *(optional)* | `ios-testflight` | Branch name in the Match repository (defaults to Match's default `master`/`main`). |
| `APPLE_TEAM_ID` *(optional)* | `ios-testflight` | Apple Developer Team ID (defaults to `X8922P27A9`). |
| `TESTFLIGHT_DISTRIBUTE_EXTERNAL` *(optional)* | `ios-testflight` | Set to `true` to wait for processing and distribute to external TestFlight testers (defaults to `false`, internal only). |
| `TESTFLIGHT_GROUPS` *(optional)* | `ios-testflight` | Comma-separated external TestFlight tester group names (used only when `TESTFLIGHT_DISTRIBUTE_EXTERNAL=true`). |

### Encoding Secrets to Base64

```bash
# macOS
base64 -i keystore/rijksmuseum.jks | pbcopy
base64 -i release/play-account.json | pbcopy
base64 -i AuthKey_XXXXXXXXXX.p8 | pbcopy

# Linux
base64 -w 0 keystore/rijksmuseum.jks
base64 -w 0 release/play-account.json
base64 -w 0 AuthKey_XXXXXXXXXX.p8

# Match Git basic auth header value
printf 'x-access-token:%s' "$GITHUB_PAT" | base64
```

---

## Triggering Releases in GitHub Actions

### 1. Automatic Tag Release (`v*`)

Pushing a version tag (for example `v1.0.6`) automatically triggers `.github/workflows/release.yaml` and runs:
- **`android-play`**: Builds `:androidApp:bundleRelease` and uploads the AAB + ProGuard mapping to the Google Play `internal` track (`draft` status).
- **`ios-testflight`**: Builds & signs `iosApp/iosApp.xcodeproj` (scheme `iosApp`, `Release` config) and uploads `Heirloom.ipa` to TestFlight.

```bash
git tag v1.0.6
git push origin v1.0.6
```

### 2. Manual Dispatch (`workflow_dispatch`)

Go to **Actions → Release Mobile Apps → Run workflow** and choose a `target`:

- `all` — Runs both `android-play` and `ios-testflight`.
- `android-firebase` — Builds `:androidApp:assembleRelease` and uploads the APK to Firebase App Distribution.
- `android-play` — Builds `:androidApp:bundleRelease` and uploads the AAB + mapping to the selected `play_track` (`internal`, `alpha`, `beta`, `production`) with `play_release_status` (`draft`, `completed`, `halted`, `inProgress`).
- `android-promote-prod` — Promotes an existing Google Play release from `play_promote_from_track` (default `beta`) to `production`.
- `ios-testflight` — Syncs Match profiles, archives `Heirloom.ipa`, and uploads it to TestFlight.
- `ios-submit-prod` — Updates App Store Connect release notes (`submit_for_review: false`, `automatic_release: false` so submission and release remain manual).

Optional inputs: `release_notes`, `version_name`, and `build_number`.

---

## Running Fastlane Locally

1. Install Ruby dependencies:
   ```bash
   bundle install
   ```
2. Ensure `secrets.properties` and the relevant credentials (`keystore/rijksmuseum.jks`, `release/play-account.json`, `release/firebase-app-distribution.json`, or iOS Match/App Store Connect env vars) are present locally.
3. Run the desired lane:

### Android Lanes

```bash
# Build & upload APK to Firebase App Distribution
./gradlew :androidApp:assembleRelease --no-configuration-cache
FIREBASE_APP_ID_ANDROID="1:...:android:..." bundle exec fastlane android publish_firebase

# Build & upload AAB to Google Play (internal track, draft status by default)
./gradlew :androidApp:bundleRelease --no-configuration-cache
bundle exec fastlane android publish_play

# Promote beta track to production
bundle exec fastlane android promote_prod
```

### iOS Lanes (macOS only)

```bash
# Sync App Store certificates and provisioning profiles
bundle exec fastlane ios certs

# Build & archive Heirloom.ipa (unsigned if MATCH_PASSWORD is unset)
bundle exec fastlane ios build

# Build, sign, and upload to TestFlight
bundle exec fastlane ios release_testflight

# Prepare App Store release metadata (does not auto-submit or auto-release)
bundle exec fastlane ios submit_prod
```

---

## Versioning

- **Android**: `versionCode` and `versionName` are defined in `androidApp/build.gradle.kts`.
- **iOS**: `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` default in `iosApp/Configuration/Config.xcconfig` (referenced by `iosApp/iosApp/Info.plist`), and can be overridden at build time via `RIJKSMUSEUM_VERSION_NAME` and `RIJKSMUSEUM_BUILD_NUMBER`.
