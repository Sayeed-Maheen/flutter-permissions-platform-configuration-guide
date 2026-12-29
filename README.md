# Flutter Permissions & Platform Configuration Guide

> A production-focused reference for configuring, requesting, auditing, and shipping Android and iOS permissions in Flutter apps.

**Baseline:** `permission_handler ^13.1.0` · Android API 24–36 · iOS 15–18+ (always verify breaking changes in each plugin's changelog before upgrading)  
**Platforms:** Android & iOS  
**Scope:** Native configuration, API-level differences, runtime handling, store compliance, debugging, and production checklists

---

## Table of Contents

1. [Core Mental Model](#1-core-mental-model)
2. [Permission Lifecycle & UX](#2-permission-lifecycle--ux)
3. [Android Configuration](#3-android-configuration)
4. [iOS Configuration](#4-ios-configuration)
5. [Runtime Handling in Flutter](#5-runtime-handling-in-flutter)
6. [Feature-by-Feature Reference](#6-feature-by-feature-reference)
7. [Common Flutter Packages](#7-common-flutter-packages)
8. [Debugging & Release Gotchas](#8-debugging--release-gotchas)
9. [Security, Privacy & Store Compliance](#9-security-privacy--store-compliance)
10. [Testing Checklist](#10-testing-checklist)
11. [Recommended Project Structure](#11-recommended-project-structure)
12. [Production Checklist & Team Record](#12-production-checklist--team-record)
13. [References](#13-references)

---

## 1. Core Mental Model

Flutter does not bypass OS security controls. Installing a plugin (e.g., `camera`, `geolocator`, `permission_handler`) never grants access on its own.

Four separate layers are often confused:

| Layer | Purpose | Example |
|---|---|---|
| **Flutter package** | Dart bridge to native platform APIs | `camera`, `geolocator`, `local_auth` |
| **Static declaration** | Tells the OS what the app may access | `AndroidManifest.xml` `<uses-permission>`, `Info.plist` usage keys |
| **Capability / Entitlement** | Non-permission platform setup | Push Notifications, Associated Domains, `UIBackgroundModes`, `FlutterFragmentActivity` |
| **Runtime permission** | Prompts the user when the OS requires explicit consent | Camera, Location, Notifications (Android 13+/iOS), Microphone |

---

## 2. Permission Lifecycle & UX

Follow **ask-in-context** — never batch-request permissions on app launch.

```text
User triggers feature
  -> Check current OS status
       |-- Granted / Limited / Provisional -> Proceed (respect scope for limited)
       |-- Denied                          -> Explain why -> Request permission
       |-- Permanently denied              -> Show rationale dialog -> User confirms -> Open App Settings
       |-- Restricted (OS/parental policy) -> Explain unavailability / offer fallback
```

Rules that prevent rejections and churn:

- **Explain before prompting** when the need is not obvious from the tapped action.
- **Handle denial gracefully** without blocking unrelated features or looping system dialogs.
- **Never cache permission status as permanent truth.** Users revoke access in OS Settings — always re-check on action and on `AppLifecycleState.resumed` (see [Section 5.4](#54-re-checking-on-app-resume)).
- **Request the minimum scope required.** Prefer system pickers over broad storage/gallery permissions.

---

## 3. Android Configuration

Primary file: `android/app/src/main/AndroidManifest.xml`

Always declare `<uses-permission>` directly under `<manifest>`, never inside `<application>`.

### 3.1 Common Android Permissions & API-Level Matrix

| Capability | Manifest Declaration | API-Level / Gotcha |
|---|---|---|
| Camera | `android.permission.CAMERA` | Add `<uses-feature android:name="android.hardware.camera" android:required="false"/>` so camera-less devices aren't filtered out on Google Play. |
| Microphone | `android.permission.RECORD_AUDIO` | Pair with `FOREGROUND_SERVICE_MICROPHONE` on Android 14+ (API 34) if recording in background. |
| Foreground location | `ACCESS_COARSE_LOCATION` + `ACCESS_FINE_LOCATION` | On **Android 12+ (API 31)**, declaring/requesting `FINE` requires `COARSE` as well. |
| Background location | `ACCESS_BACKGROUND_LOCATION` | On **Android 11+ (API 30)**, request foreground location *first*, then background in a separate step. Requires Play Console declaration + prominent disclosure. |
| Notifications | `android.permission.POST_NOTIFICATIONS` | Runtime permission starting **Android 13 (API 33)**. |
| Exact alarms | `SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM` | Android 12–14+. `USE_EXACT_ALARM` is restricted to alarm/calendar core apps on Google Play. |
| Photos / Videos | `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` | **Android 13+ (API 33)**. Restricted on Google Play unless gallery/editor is core functionality — prefer Android Photo Picker. |
| Partial media access | `READ_MEDIA_VISUAL_USER_SELECTED` | **Android 14+ (API 34)** for "Select photos and videos" mode. |
| Audio files | `READ_MEDIA_AUDIO` | **Android 13+ (API 33)**. |
| Legacy storage | `READ_EXTERNAL_STORAGE` (`maxSdkVersion="32"`), `WRITE_EXTERNAL_STORAGE` (`maxSdkVersion="28"` or `"29"`) | Only needed if supporting pre-Android 13 / scoped storage edge cases. |
| Bluetooth (Android 12+) | `BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`, `BLUETOOTH_ADVERTISE` | Add `android:usesPermissionFlags="neverForLocation"` on `BLUETOOTH_SCAN` if you don't derive location, avoiding Location justification on Play. |
| Bluetooth (Android ≤11) | `BLUETOOTH`, `BLUETOOTH_ADMIN` (`maxSdkVersion="30"`) | Pair with `ACCESS_FINE_LOCATION` (`maxSdkVersion="30"`) for BLE scanning on API ≤30. |
| Contacts | `READ_CONTACTS`, `WRITE_CONTACTS` | Declare only what you need (read-only apps must omit `WRITE_CONTACTS`). |
| Calendar | `READ_CALENDAR`, `WRITE_CALENDAR` | Declare only what you need. |
| Foreground services | `FOREGROUND_SERVICE` + typed permission (e.g. `FOREGROUND_SERVICE_LOCATION`, `FOREGROUND_SERVICE_CAMERA`) | Required starting **Android 14 (API 34)** for matching service types. |
| Biometrics | `USE_BIOMETRIC` (usually merged by `local_auth`) | `MainActivity` **must** extend `FlutterFragmentActivity` instead of `FlutterActivity`. |
| Internet | `android.permission.INTERNET` | Normal (install-time) permission; Flutter debug/profile templates include it, release template may not — add explicitly. |

### 3.2 Example `AndroidManifest.xml` (Scoped Properly)

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-feature
        android:name="android.hardware.camera"
        android:required="false" />

    <!-- Android 13+ Notifications -->
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <!-- Android 12+ Bluetooth (without deriving location) -->
    <uses-permission
        android:name="android.permission.BLUETOOTH_SCAN"
        android:usesPermissionFlags="neverForLocation"
        tools:targetApi="s" />
    <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />

    <!-- Android <= 11 Bluetooth fallback -->
    <uses-permission
        android:name="android.permission.BLUETOOTH"
        android:maxSdkVersion="30" />
    <uses-permission
        android:name="android.permission.BLUETOOTH_ADMIN"
        android:maxSdkVersion="30" />

    <!-- Strip unwanted permissions injected by transitive plugins -->
    <uses-permission
        android:name="android.permission.READ_MEDIA_IMAGES"
        tools:node="remove" />
    <uses-permission
        android:name="android.permission.READ_MEDIA_VIDEO"
        tools:node="remove" />

    <!-- Package visibility (Android 11+ / API 30) for intents like url_launcher -->
    <queries>
        <intent>
            <action android:name="android.intent.action.VIEW" />
            <data android:scheme="https" />
        </intent>
    </queries>

    <application
        android:label="My App"
        android:name="${applicationName}"
        android:icon="@mipmap/ic_launcher">
        <!-- ... -->
    </application>
</manifest>
```

### 3.3 Removing Transitive Plugin Permissions

Plugins often declare permissions you never asked for. During build, Gradle merges every plugin's manifest into yours.

1. Add `xmlns:tools="http://schemas.android.com/tools"` to `<manifest>`.
2. Remove unwanted permissions with `tools:node="remove"` (shown above).
3. Verify the **final compiled bundle**: run `flutter build appbundle`, then open the `.aab` in Android Studio (`Build > Analyze APK...`) and inspect `AndroidManifest.xml`.

> **Play Console trap:** Google Play checks **all active tracks** (Internal, Closed, Open Testing, Production). A single old non-compliant binary sitting on an Internal Testing track will keep blocking production updates until replaced or halted.

---

## 4. iOS Configuration

Primary file: `ios/Runner/Info.plist`

Every sensitive API requires a clear, truthful, feature-specific usage description. Missing keys crash the app at runtime; vague descriptions (e.g., `"Camera permission."`) trigger App Store rejections.

### 4.1 Common iOS `Info.plist` Usage Descriptions

| Capability | `Info.plist` Key | Notes |
|---|---|---|
| Camera | `NSCameraUsageDescription` | Required for camera & QR/barcode scanning. |
| Microphone | `NSMicrophoneUsageDescription` | Also required when recording video with audio. |
| Photos (read/pick) | `NSPhotoLibraryUsageDescription` | Supports `limited` selection status. |
| Photos (save only) | `NSPhotoLibraryAddUsageDescription` | Use instead of full library access when only saving images/videos. |
| Location (foreground) | `NSLocationWhenInUseUsageDescription` | Standard foreground location. |
| Location (always) | `NSLocationAlwaysAndWhenInUseUsageDescription` | Also configure `UIBackgroundModes` -> `location`. Request When-In-Use first. |
| Bluetooth | `NSBluetoothAlwaysUsageDescription` | Required on iOS 13+. |
| Contacts | `NSContactsUsageDescription` | iOS 18+ supports **limited** contacts selection. |
| Calendar (iOS 17+) | `NSCalendarsFullAccessUsageDescription` / `NSCalendarsWriteOnlyUsageDescription` | `NSCalendarsUsageDescription` is **deprecated on iOS 17+** — keep it only if supporting iOS 16 and earlier. |
| Reminders (iOS 17+) | `NSRemindersFullAccessUsageDescription` | Replaces deprecated `NSRemindersUsageDescription` on iOS 17+. |
| Face ID | `NSFaceIDUsageDescription` | Required for `local_auth` Face ID. |
| Speech recognition | `NSSpeechRecognitionUsageDescription` | Pair with `NSMicrophoneUsageDescription`. |
| App Tracking (ATT) | `NSUserTrackingUsageDescription` | Must prompt before tracking; review App Store privacy labels. |
| Local network | `NSLocalNetworkUsageDescription` | Required on iOS 14+ for Bonjour, LAN discovery, IoT, casting. |

Example:

```xml
<key>NSCameraUsageDescription</key>
<string>This app uses the camera to scan QR codes and capture profile photos.</string>
<key>NSPhotoLibraryAddUsageDescription</key>
<string>This app saves downloaded receipts to your photo library.</string>
```

### 4.2 `ios/Podfile` Macros for `permission_handler` (CocoaPods)

This is the **#1 reason `permission_handler` silently fails on iOS**.

- **Using CocoaPods:** You **must** enable only the permissions you use in `ios/Podfile` via `GCC_PREPROCESSOR_DEFINITIONS`. Otherwise calls return `denied`/`permanentlyDenied` — or enabling unused macros triggers App Store rejection `ITMS-90683` when matching `Info.plist` keys are absent.
- **Using Swift Package Manager (SPM):** You do **not** need these Podfile macros; SPM resolves included permissions from `Info.plist`.

```ruby
post_install do |installer|
  installer.pods_project.targets.each do |target|
    flutter_additional_ios_build_settings(target)
    target.build_configurations.each do |config|
      config.build_settings['GCC_PREPROCESSOR_DEFINITIONS'] ||= [
        '$(inherited)',
        # Enable ONLY what your app declares in Info.plist:
        'PERMISSION_CAMERA=1',
        # 'PERMISSION_MICROPHONE=1',
        # 'PERMISSION_PHOTOS=1',
        # 'PERMISSION_PHOTOS_ADD_ONLY=1',
        # 'PERMISSION_LOCATION=1',
        # 'PERMISSION_NOTIFICATIONS=1',
        # 'PERMISSION_BLUETOOTH=1',
        # 'PERMISSION_CONTACTS=1',
        # 'PERMISSION_EVENTS=1',             # Write-only / legacy calendar
        # 'PERMISSION_EVENTS_FULL_ACCESS=1', # iOS 17+ full calendar access
        # 'PERMISSION_REMINDERS=1',
        # 'PERMISSION_SPEECH_RECOGNIZER=1',
        # 'PERMISSION_MEDIA_LIBRARY=1',
        # 'PERMISSION_SENSORS=1',
        # 'PERMISSION_APP_TRACKING_TRANSPARENCY=1',
        # 'PERMISSION_CRITICAL_ALERTS=1',
      ]
    end
  end
end
```

After editing `Podfile`, run a full native rebuild (hot restart won't apply it):

```bash
flutter clean && flutter pub get && cd ios && pod install && cd .. && flutter run
```

### 4.3 `UIBackgroundModes` & `PrivacyInfo.xcprivacy`

- **`UIBackgroundModes`** (in `Info.plist` / Xcode Signing & Capabilities): declare only exact required modes, e.g., `remote-notification`, `fetch`, `location`, `audio`, `bluetooth-central`.
- **`PrivacyInfo.xcprivacy` (Apple Privacy Manifest):** Mandatory for App Store submission (since May 2024) for apps and third-party SDKs using Required Reason APIs (e.g., `UserDefaults`, file timestamps, disk space, system boot time). Check that your plugins ship updated manifests and add an app-level `ios/Runner/PrivacyInfo.xcprivacy` if your own code uses those APIs.

---

## 5. Runtime Handling in Flutter

Add `permission_handler` with a real version constraint (never `^latest`, which is invalid pub syntax):

```yaml
dependencies:
  permission_handler: ^13.1.0
```

### 5.1 Result Model (`lib/core/permissions/permission_result.dart`)

Do not collapse statuses into `bool` — callers need to distinguish `limited`, `provisional`, `denied`, `permanentlyDenied`, and `restricted`.

```dart
enum AppPermissionResult {
  granted,
  limited,
  provisional,
  denied,
  permanentlyDenied,
  restricted;

  /// True when the feature can proceed (possibly with reduced scope).
  bool get canProceed =>
      this == granted || this == limited || this == provisional;
}
```

### 5.2 Centralized Service (`lib/core/permissions/permission_service.dart`)

Keep OS navigation (`openAppSettings()`) **out** of the service so the UI layer owns the rationale dialog before sending users to Settings.

```dart
import 'package:permission_handler/permission_handler.dart';

import 'permission_result.dart';

class PermissionService {
  bool _isRequesting = false;

  Future<AppPermissionResult> check(Permission permission) async {
    final status = await permission.status;
    return _map(status);
  }

  Future<AppPermissionResult> request(Permission permission) async {
    // Guard against ERROR_ALREADY_REQUESTING_PERMISSIONS on concurrent taps.
    if (_isRequesting) return check(permission);

    final current = await permission.status;
    if (current.isGranted || current.isLimited || current.isProvisional) {
      return _map(current);
    }
    if (current.isRestricted) {
      return AppPermissionResult.restricted;
    }

    _isRequesting = true;
    try {
      final result = await permission.request();
      return _map(result);
    } finally {
      _isRequesting = false;
    }
  }

  Future<bool> openSettings() => openAppSettings();

  AppPermissionResult _map(PermissionStatus status) {
    if (status.isGranted) return AppPermissionResult.granted;
    if (status.isLimited) return AppPermissionResult.limited;
    if (status.isProvisional) return AppPermissionResult.provisional;
    if (status.isPermanentlyDenied) {
      return AppPermissionResult.permanentlyDenied;
    }
    if (status.isRestricted) return AppPermissionResult.restricted;
    return AppPermissionResult.denied;
  }
}
```

> **Android `isPermanentlyDenied` caveat:** `shouldShowRequestPermissionRationale()` returns `false` both *before the first request* and *after permanent denial*. Do not rely on `status.isPermanentlyDenied` alone before calling `.request()` on Android — inspect the result returned by `.request()` instead.

> **Location caveat:** Avoid generic `Permission.location` when you know your scope. Explicitly request `Permission.locationWhenInUse` first, and only request `Permission.locationAlways` as a separate step when background access is genuinely required.

### 5.3 Feature-Layer Usage (with Confirmation Before Settings)

```dart
Future<void> onScanQrTapped(
  BuildContext context,
  PermissionService permissions,
) async {
  final result = await permissions.request(Permission.camera);

  if (result.canProceed) {
    // Open QR scanner
    return;
  }

  if (!context.mounted) return;

  if (result == AppPermissionResult.permanentlyDenied) {
    final goToSettings = await showDialog<bool>(
      context: context,
      builder: (ctx) => AlertDialog(
        title: const Text('Camera access needed'),
        content: const Text(
          'Enable camera access in Settings to scan QR codes.',
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(ctx, false),
            child: const Text('Cancel'),
          ),
          TextButton(
            onPressed: () => Navigator.pop(ctx, true),
            child: const Text('Open Settings'),
          ),
        ],
      ),
    );
    if (goToSettings == true) {
      await permissions.openSettings();
    }
  } else {
    // Show non-blocking explanation for denied / restricted
  }
}
```

### 5.4 Re-checking on App Resume

```dart
class _CameraFeatureState extends State<CameraFeature>
    with WidgetsBindingObserver {
  final _permissions = PermissionService();
  AppPermissionResult _status = AppPermissionResult.denied;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
    _refreshPermission();
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    super.dispose();
  }

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    if (state == AppLifecycleState.resumed) {
      _refreshPermission();
    }
  }

  Future<void> _refreshPermission() async {
    final status = await _permissions.check(Permission.camera);
    if (mounted) setState(() => _status = status);
  }

  @override
  Widget build(BuildContext context) {
    // Render scanner if _status.canProceed, otherwise show fallback UI.
    return const SizedBox.shrink();
  }
}
```

---

## 6. Feature-by-Feature Reference

- **Camera / QR (`camera`, `mobile_scanner`, `image_picker`):** Android `CAMERA` + optional `uses-feature required="false"`; iOS `NSCameraUsageDescription`. Request when scanner/camera opens, not on startup.
- **Photos / Gallery (`image_picker`, `photo_manager`):** Prefer Android Photo Picker (no runtime permission) over `READ_MEDIA_IMAGES`/`VIDEO`. Use `READ_MEDIA_VISUAL_USER_SELECTED` only if your app is an approved gallery/editor supporting partial access. On iOS, handle `AppPermissionResult.limited`; use `NSPhotoLibraryAddUsageDescription` when save-only.
- **File Picking (`file_picker`):** Uses system document pickers (SAF on Android, `UIDocumentPickerViewController` on iOS) — typically needs **no** broad storage permission.
- **Location (`geolocator`):** Android `ACCESS_COARSE_LOCATION` + `ACCESS_FINE_LOCATION` (and separate `ACCESS_BACKGROUND_LOCATION` only if required); iOS `NSLocationWhenInUseUsageDescription` (+ `AlwaysAndWhenInUse` + `UIBackgroundModes` for background). Displaying a map does *not* require location permission.
- **Notifications (`firebase_messaging`, `flutter_local_notifications`):** Android 13+ requires `POST_NOTIFICATIONS`. iOS requires `UNUserNotificationCenter` / `FirebaseMessaging.instance.requestPermission(...)` plus Push Notifications capability, APNs key/cert, and `remote-notification` background mode if using silent/data pushes. Local scheduled notifications on Android may need `SCHEDULE_EXACT_ALARM` + core library desugaring.
- **Microphone (`record`, `speech_to_text`):** Android `RECORD_AUDIO`; iOS `NSMicrophoneUsageDescription` (plus `NSSpeechRecognitionUsageDescription` for speech).
- **Bluetooth (`flutter_blue_plus`):** Split Android 12+ (`BLUETOOTH_SCAN` with `neverForLocation` if applicable, `BLUETOOTH_CONNECT`) and legacy Android ≤11 (`maxSdkVersion="30"` + `ACCESS_FINE_LOCATION`). iOS `NSBluetoothAlwaysUsageDescription`.
- **Biometrics (`local_auth`):** Android requires `FlutterFragmentActivity` in `MainActivity.kt`; iOS requires `NSFaceIDUsageDescription`. Always provide PIN/password fallback.
- **Contacts (`flutter_contacts`):** Android `READ_CONTACTS` / `WRITE_CONTACTS`; iOS `NSContactsUsageDescription`. Handle `limited` on iOS 18+.
- **Calendar (`device_calendar`):** Android `READ_CALENDAR` / `WRITE_CALENDAR`; iOS 17+ `NSCalendarsFullAccessUsageDescription` or `NSCalendarsWriteOnlyUsageDescription`.
- **Background work:** `Timer.periodic` stops when the OS suspends/kills the app. Use platform mechanisms (`WorkManager`, `BGTaskScheduler`, typed Android 14+ foreground services).
- **Deep Links / App Links / Universal Links:** Configuration, not runtime permissions — requires Android `<intent-filter>` + `assetlinks.json` and iOS Associated Domains entitlement + `apple-app-site-association`.

---

## 7. Common Flutter Packages

| Package | Android Requirement | iOS Requirement | Common Gotcha |
|---|---|---|---|
| `permission_handler` | Manifest entries matching requested permissions | `Info.plist` keys + `Podfile` macros (CocoaPods only) | Concurrent `.request()` throws `PlatformException` |
| `camera` / `mobile_scanner` | `CAMERA` (+ `uses-feature required="false"`) | `NSCameraUsageDescription` | Test camera-unavailable & permission-revoked states |
| `image_picker` | System Photo Picker (no media perm needed) | `NSCameraUsageDescription`, `NSPhotoLibraryUsageDescription` (as used) | Older versions/plugins may pull in `READ_MEDIA_*` |
| `geolocator` | `COARSE` + `FINE` (+ `BACKGROUND` separately) | `WhenInUse` (+ `AlwaysAndWhenInUse` + background mode) | Play rejects unjustified background location |
| `local_auth` | `USE_BIOMETRIC` + `FlutterFragmentActivity` | `NSFaceIDUsageDescription` | Crashes if `MainActivity` extends `FlutterActivity` |
| `firebase_messaging` | `POST_NOTIFICATIONS` (API 33+) + Firebase setup | Push capability + APNs + `remote-notification` | Simulator cannot reliably test real APNs delivery |
| `flutter_local_notifications` | `POST_NOTIFICATIONS` (API 33+) + optional exact alarm | Notification auth prompt | Needs core library desugaring in Gradle |
| `file_picker` | System picker (no broad storage perm) | System picker | Don't add legacy `READ_EXTERNAL_STORAGE` blindly |

---

## 8. Debugging & Release Gotchas

| Symptom | Most Likely Cause & Fix |
|---|---|
| `permission_handler` always returns `denied` on iOS | Missing `GCC_PREPROCESSOR_DEFINITIONS` in `ios/Podfile` (CocoaPods) or missing `Info.plist` key. Run `flutter clean && pod install`. |
| App Store upload fails with `ITMS-90683` | Unused `PERMISSION_*=1` macro or SDK references a protected API without the matching `Info.plist` usage description. |
| Google Play rejects for `READ_MEDIA_IMAGES` / `VIDEO` | Transitive plugin injected them, or an old build remains on a testing track. Strip with `tools:node="remove"` and update **all** tracks. |
| App disappears from tablets on Google Play | `CAMERA` implicitly added `<uses-feature android:required="true"/>`. Set `android:required="false"`. |
| `local_auth` fails or crashes on Android | `MainActivity` extends `FlutterActivity` instead of `FlutterFragmentActivity`. |
| Works in Debug, breaks in Release | Missing `INTERNET` in release manifest, R8/ProGuard stripping reflection classes, `minSdk` conflict, or missing release signing / Firebase SHA-1/SHA-256. |
| Permission dialog never appears | Already granted, permanently denied, missing native declaration, or `POST_NOTIFICATIONS` not yet triggered on API 33+. |
| `ERROR_ALREADY_REQUESTING_PERMISSIONS` | Multiple `.request()` calls fired concurrently — serialize with an in-flight flag (see [Section 5.2](#52-centralized-service-libcorepermissionspermission_servicedart)). |

---

## 9. Security, Privacy & Store Compliance

Every permission must pass three checks: **Technical** (actually needed?), **Privacy** (accurately disclosed & minimal data retained?), and **Store Policy** (permitted & declared?).

- **Google Play:** Audit merged AAB manifest, complete Data Safety form accurately, submit declarations for restricted permissions (`ACCESS_BACKGROUND_LOCATION`, `READ_MEDIA_*`, SMS/Call Log, exact alarms, Health Connect), and replace/halt non-compliant builds across **all** testing tracks.
- **Apple App Store:** Supply specific `Info.plist` descriptions matching actual app behavior, include/update `PrivacyInfo.xcprivacy`, justify background modes, declare App Privacy nutrition labels, and follow ATT rules if tracking.

---

## 10. Testing Checklist

Test on **physical devices** (simulators/emulators miss real biometric, camera, Bluetooth, and APNs behavior):

- [ ] First prompt -> Allow -> complete full end-to-end feature (not just dialog)
- [ ] First prompt -> Deny -> non-blocking fallback shown
- [ ] Permanent denial -> rationale dialog -> Open Settings -> enable -> return -> works immediately (`AppLifecycleState.resumed`)
- [ ] Revoke permission in Settings while app is backgrounded -> return -> graceful fallback (no crash)
- [ ] iOS `limited` photo/contact selection (and Android 14+ partial media access if applicable)
- [ ] Fresh install **and** upgrade from previous app version
- [ ] Representative OS versions (e.g., Android 11/12/13/14+, iOS 16/17/18+)
- [ ] **Release** build / `.aab` manifest inspection (`Analyze APK...`)

---

## 11. Recommended Project Structure

```text
lib/
├── core/
│   └── permissions/
│       ├── permission_result.dart   # AppPermissionResult enum
│       └── permission_service.dart  # Thin OS wrapper (no UI/navigation)
└── features/
    └── <feature>/
        └── presentation/            # Decides WHEN to ask + owns dialogs/fallback UI
```

Keep business logic and UI dialogs inside the feature layer; keep `PermissionService` strictly responsible for checking/requesting/mapping OS statuses.

---

## 12. Production Checklist & Team Record

### Before Release

- [ ] Audited final release `.aab` merged `AndroidManifest.xml` (no stray plugin permissions)
- [ ] Verified `<uses-feature android:required="false"/>` where hardware is optional
- [ ] Verified `ios/Runner/Info.plist`, `ios/Podfile` macros (CocoaPods), `UIBackgroundModes`, and `PrivacyInfo.xcprivacy`
- [ ] Removed unused permissions/macros across all build variants
- [ ] Updated Google Play Data Safety / sensitive permission declarations across **all** active tracks
- [ ] Updated App Store Privacy labels and usage descriptions
- [ ] Tested fresh install, upgrade, revoke-in-Settings, and release build on real devices

### Team Native-Integration Record

Log this in your PR or internal wiki whenever adding/updating a native plugin:

```text
Package & Version:
Feature:
Android permissions (+ maxSdkVersion / usesPermissionFlags):
Android Gradle / MainActivity / <queries> changes:
iOS Info.plist keys:
iOS Podfile macros / Entitlements / UIBackgroundModes / PrivacyInfo:
Min Android SDK / Min iOS target:
Store policy declarations needed:
Tested devices & OS versions:
```

---

## 13. References

1. [Flutter Documentation](https://docs.flutter.dev/)
2. [`permission_handler` on pub.dev](https://pub.dev/packages/permission_handler)
3. [Android Permissions Overview](https://developer.android.com/guide/topics/permissions/overview)
4. [Android Behavior Changes by API Level](https://developer.android.com/about/versions)
5. [Google Play Photo and Video Permissions Policy](https://support.google.com/googleplay/android-developer/answer/14115180)
6. [Apple Developer Privacy & Manifests](https://developer.apple.com/privacy/)
7. [Apple App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
