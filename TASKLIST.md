# Detailed Task List for Upgrading the Flutter AR Plugin to Support Latest OS Versions

This task list outlines the steps to upgrade the iOS and Android packages in your forked Flutter AR plugin (`ar_flutter_plugin_2`) to ensure compatibility with the latest operating systems (Android 15 / API 35 and iOS 18). The plugin uses ARCore for Android and ARKit for iOS, with additional dependencies for location, permissions, and 3D model handling.

**Assumptions and Prerequisites:**

- You have Flutter 3.35.4 installed (latest stable as of September 2025).
- You have access to Android Studio (for Android builds) and Xcode (for iOS builds).
- The plugin is a fork of an unmaintained repo, so updates may require manual code adjustments for deprecated APIs.
- Test on physical devices running the latest OS versions (Android 15 and iOS 18) after upgrades.
- Backup the entire project before starting (e.g., via Git branch or ZIP).

**Key Changes Overview:**

- **Flutter/Dart:** Update SDK constraints to support Dart 3.x.
- **Android:** Upgrade compile/target SDK to 35, Gradle plugin to 8.8.0, Kotlin to 2.1.0.
- **iOS:** Upgrade deployment target to iOS 15.0+, Swift to 5.9+, check ARCore fork for updates.
- **Dependencies:** Update Flutter packages (permission_handler, geolocator) and native pods (ARCore, SwiftJWT).
- **Code:** Scan for deprecated APIs and update accordingly.
- **Testing:** Validate builds, AR functionality, and permissions on latest devices.

## 1. Backup and Version Control Setup

- Create a new Git branch for upgrades: `git checkout -b upgrade-to-latest-os`.
- Commit the current state: `git add . && git commit -m "Pre-upgrade backup"`.
- (Optional) Create a ZIP backup of the entire project folder.

## 2. Update Flutter SDK and Dart Constraints

- **File:** `pubspec.yaml`
- **Changes:**
  - Update `environment` to support Dart 3.x: Change `sdk: ">=2.16.1 <3.0.0"` to `sdk: ">=3.0.0 <4.0.0"`.
  - Update `flutter` to `">=3.0.0"`.
- **Reason:** The current constraint limits to Dart 2.x, but latest Flutter requires Dart 3.x for compatibility.
- **Command:** After editing, run `flutter pub get` to update lockfile.

## 3. Update Flutter Dependencies

- **File:** `pubspec.yaml`
- **Changes:**
  - Update `permission_handler` from `^11.3.1` to `^12.0.1` (latest as of September 2025; supports Android 15 permissions).
  - Update `geolocator` from `^12.0.0` to `^14.0.2` (latest; improved location accuracy and iOS 18 support).
  - Check `vector_math` (current `^2.1.1`; latest is `^2.1.4` – update if needed).
  - Check `json_annotation` (current `^4.9.0`; still current).
- **Reason:** Older versions may not handle latest OS permission/location APIs (e.g., Android 13+ storage permissions, iOS 17+ location accuracy).
- **Command:** Run `flutter pub upgrade` after changes.

## LATER 4. Upgrade Android Build Configuration

- **File:** `android/build.gradle`
- **Changes:**
  - Update `compileSdk` from `34` to `35` (Android 15).
  - Update `targetSdkVersion` from `34` to `35`.
  - Update Gradle plugin from `8.3.2` to `8.8.0` (latest stable).
  - Update Kotlin from `1.9.10` to `2.1.0` (latest; supports new Android APIs).
  - Ensure Java compatibility: `sourceCompatibility` and `targetCompatibility` to `VERSION_17` (or `VERSION_21` if needed, but 17 is safe).
- **Reason:** Android 15 requires targetSdk 35; older Gradle/Kotlin may fail builds or miss optimizations.
- **Additional Steps:**
  - Update `android/gradle/wrapper/gradle-wrapper.properties` to use Gradle 8.10.2 (compatible with plugin 8.8.0).
  - In Android Studio, update AGP (Android Gradle Plugin) via File > Project Structure > Project.
- **Command:** Run `./gradlew clean build` in `android/` folder to validate.

## 5. Upgrade iOS Podspec and Dependencies

- **File:** `ios/ar_flutter_plugin_2.podspec`
- **Changes:**
  - Update `platform` from `:ios, '13.0'` to `:ios, '15.0'` (minimum for iOS 18 compatibility; ARKit requires 15+ for latest features).
  - Update `swift_version` from `'5.0'` to `'5.9'` (or `'6.0'` if your Xcode supports it; iOS 18 prefers 5.9+).
  - Check `ARCoreNanoPbUpdated/CloudAnchors` (current `~> 1.46.0.2`); confirm if the fork has updates (check GitHub repo for nanopb compatibility with Firebase 11+). If updated, bump version.
  - Check `SwiftJWT` (no version specified; latest is `3.6.200` – add `~> 3.6.200` if needed).
  - `GLTFSceneKit` is at `0.3.0` (2021; no updates needed unless issues arise).
- **Reason:** iOS 18 requires higher deployment target; older Swift versions may cause compilation errors.
- **Additional Steps:**
  - In Xcode, ensure the project uses Swift 5.9+ (via Build Settings > Swift Language Version).
  - Run `pod update` in `ios/` folder after changes.
- **Command:** Run `pod install` in `ios/` to update Pods.

## 6. Update Android Manifest (if needed)

- **File:** `android/src/main/AndroidManifest.xml`
- **Changes:** No major updates needed, but ensure `<uses-feature android:glEsVersion="0x00030000" />` is present (required for AR).
- **Reason:** Android 15 may enforce stricter AR permissions; verify camera and location permissions.

## 7. Scan and Update Code for Deprecated APIs

- **Android (Kotlin):**
  - Search for deprecated ARCore APIs (e.g., `ArCoreApk` methods; use `ArCoreApk.getInstance().checkAvailability()` instead of old checks).
  - Update any `LocationManager` or permission requests to use latest APIs (e.g., for Android 13+ granular permissions).
- **iOS (Swift/Objective-C):**
  - Search for deprecated ARKit APIs (e.g., `ARSCNView` session management; use `ARSession` delegates properly).
  - Update location/permission handling for iOS 17+ (e.g., `CLLocationManager` accuracy authorization).
- **Flutter (Dart):** Check for deprecated `permission_handler` or `geolocator` methods (e.g., use `PermissionStatus.isGranted` consistently).
- **Tools:** Use Android Studio's "Inspect Code" or Xcode's warnings to find deprecations. Run `flutter analyze` for Dart issues.
- **Reason:** Latest OS versions deprecate old APIs; failing to update may cause crashes or rejections.

## 8. Build and Test the Plugin

- **Flutter Build:** Run `flutter build apk --debug` (Android) and `flutter build ios --debug` (iOS) to check for compilation errors.
- **AR Functionality Test:** Use the `examples/` folder (e.g., `objects_on_planes.dart`) to test AR rendering, anchors, and gestures.
- **Permissions Test:** Ensure camera, location, and storage permissions work on Android 15/iOS 18.
- **Device Testing:** Deploy to physical devices (Pixel 9/Android 15, iPhone 16/iOS 18) via `flutter run`.
- **Integration Test:** Run `flutter test` for unit tests; add tests for new OS features if needed.
- **Fix Issues:** If builds fail, iterate on API updates (e.g., replace deprecated calls with new ones).

## 9. Documentation and Release Preparation

- Update `README.md` and `CHANGELOG.md` with upgrade notes (e.g., "Now supports Android 15 and iOS 18").
- Update `pubspec.yaml` version (e.g., from `0.0.3` to `0.0.4`).
- Publish to pub.dev if desired: Run `flutter pub publish --dry-run` first.
- Tag the release: `git tag v0.0.4 && git push origin v0.0.4`.

## 10. Post-Upgrade Validation and Monitoring

- Monitor for runtime issues (e.g., AR tracking failures on new OS).
- Check for dependency updates quarterly (e.g., via Dependabot or manual checks).
- If issues arise (e.g., ARCore fork incompatibilities), consider switching to official ARCore or filing issues upstream.

**Estimated Time:** 2-5 days, depending on code conflicts and testing.
**Risks:** Deprecated APIs may require significant refactoring; test thoroughly to avoid breaking AR experiences.
**Resources:**

- Flutter: https://flutter.dev/docs/development/packages-and-plugins
- Android: https://developer.android.com/studio/releases
- iOS: https://developer.apple.com/documentation/arkit
- ARCore: https://github.com/google-ar/arcore-ios-sdk

If you encounter specific errors during these steps, provide the output for targeted fixes.
