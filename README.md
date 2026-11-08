# Flutitude

A Flutter iOS app that shows your current GPS altitude in feet. A splash image appears first, then a single altitude screen.

## Development and CI

On Windows, run `flutter pub get`, `flutter analyze`, and `flutter test`. Push your changes to GitHub: the **iOS build** workflow runs those checks and builds an unsigned iOS Simulator app on a GitHub-hosted Mac for every push and pull request. It can also be started manually. The workflow pins Flutter 3.47.8 to match this project.

## TestFlight setup

GitHub Actions can build and upload a signed app without a persistent Mac. This requires an [Apple Developer Program membership](https://developer.apple.com/programs/), a matching App Store Connect app, and the following one-time setup:

1. Register the bundle ID `com.otternion.flutitude` in the Apple Developer portal and create an app with the same bundle ID in App Store Connect. If you use another bundle ID, update both the Xcode project and the `provisioningProfiles` entry in [the workflow](.github/workflows/ios.yml).
2. Create an **Apple Distribution** certificate and export it together with its private key as a password-protected `.p12`. An existing certificate is usable only if you have its private key; otherwise create a new certificate. Create and download an **App Store Connect** provisioning profile for that bundle ID and certificate. You may need a Mac or access to existing exported signing credentials for the certificate setup.
3. Create an App Store Connect API key with permission to upload builds (for example, App Manager), and record its key ID and issuer ID. Download its `.p8` private key; Apple allows it to be downloaded only once.
4. In GitHub, open the repository's **Settings → Secrets and variables → Actions** and add these repository secrets:

   | Secret | Value |
   | --- | --- |
   | `IOS_DISTRIBUTION_CERTIFICATE_BASE64` | Base64-encoded `.p12` file |
   | `IOS_DISTRIBUTION_CERTIFICATE_PASSWORD` | Password used to export the `.p12` |
   | `IOS_APP_STORE_PROFILE_BASE64` | Base64-encoded App Store Connect provisioning profile |
   | `APP_STORE_CONNECT_API_KEY_BASE64` | Base64-encoded `.p8` API key |
   | `APP_STORE_CONNECT_KEY_ID` | API key ID |
   | `APP_STORE_CONNECT_ISSUER_ID` | App Store Connect issuer ID |

   On PowerShell, convert each file with `[Convert]::ToBase64String([IO.File]::ReadAllBytes("C:\path\to\file"))` and paste the result into its secret. Treat the output and original files as sensitive; never commit them.
5. In **Actions → iOS build → Run workflow**, select a trusted branch and enter a positive build number that has not already been uploaded for the version in `pubspec.yaml`. Use a higher number for each subsequent upload. The workflow runs checks, signs the app, and uploads it to App Store Connect; it does not automatically submit the app for App Review or enable testers.
6. Wait for Apple to process the build, then configure testers under **TestFlight** in App Store Connect. External testing may require Apple's beta review.

GitHub-hosted Mac usage may incur Actions charges, depending on your repository and plan. Rotate the certificate, provisioning profile, and API key secrets when they expire or are revoked. Device GPS behavior still requires testing on a physical iPhone.

Location data is never stored, logged, or sent anywhere.
