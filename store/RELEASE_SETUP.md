# Store builds: one-time setup

The workflow in `.github/workflows/build-apps.yml` builds store-ready apps once the secrets below are added in GitHub: **Settings → Secrets and variables → Actions → New repository secret**. Until then it keeps building the sideload APK and unsigned IPA as before.

Keys and passwords go only into GitHub secrets. Never commit them, paste them in chat or email them.

Do this on a computer you trust, not a phone.

## Android: signed bundle for Google Play

1. Create an upload key (needs Java; `keytool` comes with it). It asks for a password, your name and so on:

   ```
   keytool -genkeypair -v -storetype PKCS12 -keystore calcforge-upload.jks -alias upload -keyalg RSA -keysize 4096 -validity 10000
   ```

2. Turn the key file into text for GitHub:

   - Linux: `base64 -w0 calcforge-upload.jks > keystore.txt`
   - macOS: `base64 -i calcforge-upload.jks -o keystore.txt`
   - Windows PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("calcforge-upload.jks")) | Set-Content keystore.txt`

3. Add these repository secrets:

   | Secret | Value |
   |---|---|
   | `ANDROID_KEYSTORE_BASE64` | the whole contents of `keystore.txt` |
   | `ANDROID_KEYSTORE_PASSWORD` | the password you chose |
   | `ANDROID_KEY_ALIAS` | `upload` |
   | `ANDROID_KEY_PASSWORD` | optional; leave it out, a PKCS12 key uses the same password |

4. Delete `keystore.txt`. Keep `calcforge-upload.jks` and its password backed up in two safe places, such as a password manager and an offline drive. Every future update must be signed with this key.

5. Run **Actions → Build apps → Run workflow**. The signed bundle is in the run's artifacts as `android-play-store-bundle` (`ScientificCalculator-N.aab`). Upload that file in Play Console.

6. Keep **Play App Signing** on when Play Console offers it (it's the default for new apps). Google then holds the real app signing key, and if the upload key is ever lost, Play Console support can reset it.

## iOS: signed build for App Store Connect

Needs a paid Apple Developer Program membership.

1. In App Store Connect, create the app with bundle ID `io.github.eferurhobo.scicalc` (register that ID first under Certificates, Identifiers & Profiles → Identifiers if it isn't offered).
2. Create an API key: App Store Connect → **Users and Access → Integrations → App Store Connect API → Team Keys**, with **Admin** access (cloud signing from the command line needs it). Download the `.p8` file; Apple only lets you download it once.
3. Add these repository secrets:

   | Secret | Value |
   |---|---|
   | `ASC_KEY_P8` | the full text of the `.p8` file, including the BEGIN and END lines |
   | `ASC_KEY_ID` | the key's Key ID |
   | `ASC_ISSUER_ID` | the Issuer ID shown above the keys list |
   | `APPLE_TEAM_ID` | your 10-character Team ID (developer.apple.com → Account → Membership) |

4. Run **Actions → Build apps → Run workflow** and tick **Upload the signed iOS build to App Store Connect**. The build then appears in TestFlight after Apple processes it. This does not submit it for review; that is a separate step in App Store Connect.

Without the tick, the workflow still signs the app and saves `ios-app-store` (the IPA) as a run artifact.

## Version numbers

Each workflow run sets version `1.0.<run number>` and build number / versionCode `<run number>`, so every upload has a higher number than the last.
