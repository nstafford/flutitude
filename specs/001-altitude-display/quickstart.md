# Quickstart: Validating Altitude Display

## Windows / VS Code (development)
Prerequisite: install the Flutter SDK and add it to PATH; run
`flutter doctor`.

1. One-time scaffold (if not done): `flutter create --platforms=ios --project-name flutitude .`
2. `flutter pub get`
3. `flutter analyze` — expect no issues.
4. `flutter test` — expect all unit/widget tests to pass (units, splash, each location state).
5. Commit everything including `ios/` and `pubspec.lock`, then push.

## GitHub Actions / TestFlight

Push to GitHub to run analysis, tests, and an unsigned simulator build on a hosted Mac.
Follow the [TestFlight setup](../../README.md#testflight-setup) to configure signing and
manually upload a build. Install it through TestFlight on a physical iPhone for real GPS
validation. Apple must process the build before it becomes available to testers.

## Expected outcomes (maps to spec)
- Windows can verify analysis and tests; GitHub Actions verifies the iOS build and signs
  manual TestFlight releases. Real-GPS behavior below requires a physical iPhone.
- App stays in portrait; accuracy line "± N ft" appears when reported; no update for 30 s shows
  "Waiting for GPS".
- Splash image shows ~2 s, then the main screen (US2, FR-001/002).
- With permission and a fix, altitude appears in feet within 10 s and updates as you move (US1).
- Deny permission, disable Location Services, and go indoors: each shows its message, never a
  stale number (US3, FR-008/009).
- Outdoors on a device, altitude is within the reported accuracy of a known elevation (SC-003).
