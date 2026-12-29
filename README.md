# Flutter Permissions & Platform Configuration Guide

Installing a Flutter plugin like `camera` or `geolocator` doesn't give your app permission to use it. You still have to configure Android and iOS separately, ask the user at the right time, and handle denials properly.

This is a practical cheat sheet of what you actually need to add, plus the bugs that usually break release builds or get apps rejected by Google Play and the App Store.

> Written around `permission_handler ^13.1.0`, Android API 24-36, and iOS 15-18+. Double-check plugin changelogs when upgrading, because OS rules keep moving.

## Contents

- [The short version](#the-short-version)
- [Android setup](#android-setup)
- [iOS setup](#ios-setup)
- [Handling permissions in Dart](#handling-permissions-in-dart)
- [Quick guide by feature](#quick-guide-by-feature)
- [Common issues & fixes](#common-issues--fixes)
- [Before you release](#before-you-release)
- [Useful links](#useful-links)

---

## The short version

Four things people often mix up:

1. **The package** (`camera`, `geolocator`, etc.) just talks to native APIs.
2. **Static config** (`AndroidManifest.xml` / `Info.plist`) tells the OS what your app *might* ask for.
3. **Capabilities** (Push Notifications, Background Modes, Associated Domains, `FlutterFragmentActivity`) are extra platform settings, not runtime prompts.
4. **Runtime permission** is the popup the user actually taps Allow or Don't Allow on.

Basic UX flow:

```text
User taps a feature
  -> Check current status
     - Granted / Limited / Provisional -> run the feature
     - Denied -> explain why, then request
     - Permanently denied -> ask in a dialog before opening Settings
     - Restricted (parental/device policy) -> show a fallback message
```

A few habits that save headaches:
- Ask when the user opens the feature, not on app startup.
- Don't save `bool hasCamera = true` in local storage. Users can revoke permissions anytime in Settings, so check again when the app resumes.
- If a system picker can do the job (like picking one photo or PDF), use it instead of asking for full storage access.

---

## Android setup

Edit `android/app/src/main/AndroidManifest.xml`. Put `<uses-permission>` directly under `<manifest>`, never inside `<application>`.

### Permissions & API version gotchas

| Feature | Permission | Watch out for |
|---|---|---|
| Camera | `CAMERA` | Add `<uses-feature android:name="android.hardware.camera" android:required="false" />`, or Google Play hides your app from tablets/devices without a camera. |
| Microphone | `RECORD_AUDIO` | Add `FOREGROUND_SERVICE_MICROPHONE` on Android 14+ if recording in the background. |
| Location (foreground) | `ACCESS_COARSE_LOCATION` + `ACCESS_FINE_LOCATION` | On Android 12+ (API 31), you have to declare and request `COARSE` alongside `FINE`. |
| Location (background) | `ACCESS_BACKGROUND_LOCATION` | On Android 11+ (API 30), ask for foreground location first, then background in a separate step. Play Console requires a declaration form and prominent disclosure. |
| Notifications | `POST_NOTIFICATIONS` | Needed at runtime starting Android 13 (API 33). |
| Exact alarms | `SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM` | Android 12-14+. `USE_EXACT_ALARM` is only allowed for core alarm/calendar apps on Google Play. |
| Photos & videos | `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO` | Android 13+ (API 33). Play rejects apps that request these unless browsing the whole gallery is the core feature. Use the Android Photo Picker instead. |
| Partial media access | `READ_MEDIA_VISUAL_USER_SELECTED` | Android 14+ (API 34) when users choose "Select photos and videos". |
| Audio files | `READ_MEDIA_AUDIO` | Android 13+ (API 33). |
| Old storage | `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | Only add with `maxSdkVersion="32"` / `"28"` (or `"29"`) if you really need legacy Android support. |
| Bluetooth (Android 12+) | `BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`, `BLUETOOTH_ADVERTISE` | Put `android:usesPermissionFlags="neverForLocation"` on `BLUETOOTH_SCAN` if you don't use BLE for location. Otherwise Play will ask you to justify location access. |
| Bluetooth (Android 11 & below) | `BLUETOOTH`, `BLUETOOTH_ADMIN` | Set `maxSdkVersion="30"`, and add `ACCESS_FINE_LOCATION` (`maxSdkVersion="30"`) for BLE scanning on older Android versions. |
| Contacts | `READ_CONTACTS`, `WRITE_CONTACTS` | Only add write access if you actually edit/save contacts. |
| Calendar | `READ_CALENDAR`, `WRITE_CALENDAR` | Same here: only declare what you use. |
| Foreground services | `FOREGROUND_SERVICE` + typed perm | Android 14+ requires the matching type permission (e.g., `FOREGROUND_SERVICE_LOCATION`, `FOREGROUND_SERVICE_CAMERA`). |
| Biometrics | `USE_BIOMETRIC` (usually added by `local_auth`) | `MainActivity` must extend `FlutterFragmentActivity`, not `FlutterActivity`. |
| Internet | `INTERNET` | Flutter's debug manifest adds it automatically, release might not. Declare it explicitly. |

### Sample `AndroidManifest.xml`

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-feature
        android:name="android.hardware.camera"
        android:required="false" />

    <!-- Android 13+ notifications -->
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <!-- Android 12+ Bluetooth without deriving location -->
    <uses-permission
        android:name="android.permission.BLUETOOTH_SCAN"
        android:usesPermissionFlags="neverForLocation"
        tools:targetApi="s" />
    <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />

    <!-- Android 11 and below Bluetooth -->
    <uses-permission
        android:name="android.permission.BLUETOOTH"
        android:maxSdkVersion="30" />
    <uses-permission
        android:name="android.permission.BLUETOOTH_ADMIN"
        android:maxSdkVersion="30" />

    <!-- Remove permissions secretly added by other packages -->
    <uses-permission
        android:name="android.permission.READ_MEDIA_IMAGES"
        tools:node="remove" />
    <uses-permission
        android:name="android.permission.READ_MEDIA_VIDEO"
        tools:node="remove" />

    <!-- Android 11+ package visibility (e.g. for url_launcher) -->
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

### Removing permissions you didn't add

Sometimes Play Console rejects you for `READ_MEDIA_IMAGES` or `READ_MEDIA_VIDEO` even though you never wrote them. That usually means a package added them during Gradle's manifest merge.

How to fix it:
1. Add `xmlns:tools="http://schemas.android.com/tools"` to `<manifest>`.
2. Remove the permission with `tools:node="remove"` (like the example above).
3. Run `flutter build appbundle`, drag the `.aab` into Android Studio (`Build > Analyze APK...`), and check the final `AndroidManifest.xml`.
4. **Watch out for old tracks:** Play Console checks *all* active tracks (Internal, Closed, Open Testing, Production). If an old build with the bad permission is still sitting on Internal Testing, your production release stays blocked until you replace or halt it.

---

## iOS setup

Edit `ios/Runner/Info.plist`. Every sensitive API needs a clear, honest reason. Missing keys crash your app when requested, and lazy text like `"Camera permission"` can get rejected in App Review.

```xml
<key>NSCameraUsageDescription</key>
<string>We use the camera to scan QR codes and take profile photos.</string>
```

### Common `Info.plist` keys

| Feature | Key | Notes |
|---|---|---|
| Camera | `NSCameraUsageDescription` | Camera, QR/barcode scanning |
| Microphone | `NSMicrophoneUsageDescription` | Audio recording and video with audio |
| Photos (read/pick) | `NSPhotoLibraryUsageDescription` | Users can pick "Limited Access" |
| Photos (save only) | `NSPhotoLibraryAddUsageDescription` | Use this if you only save images/videos |
| Location (in use) | `NSLocationWhenInUseUsageDescription` | Normal foreground location |
| Location (always) | `NSLocationAlwaysAndWhenInUseUsageDescription` | Also enable `UIBackgroundModes` -> `location`. Ask in-use first. |
| Bluetooth | `NSBluetoothAlwaysUsageDescription` | Required on iOS 13+ |
| Contacts | `NSContactsUsageDescription` | iOS 18+ supports limited contact selection |
| Calendar (iOS 17+) | `NSCalendarsFullAccessUsageDescription` / `NSCalendarsWriteOnlyUsageDescription` | `NSCalendarsUsageDescription` is deprecated on iOS 17+. Only keep it if you support iOS 16 or older. |
| Reminders (iOS 17+) | `NSRemindersFullAccessUsageDescription` | Replaces deprecated `NSRemindersUsageDescription` |
| Face ID | `NSFaceIDUsageDescription` | Needed for `local_auth` Face ID |
| Speech | `NSSpeechRecognitionUsageDescription` | Usually paired with `NSMicrophoneUsageDescription` |
| Tracking (ATT) | `NSUserTrackingUsageDescription` | Must ask before tracking |
| Local network | `NSLocalNetworkUsageDescription` | Needed on iOS 14+ for LAN/Bonjour/IoT/casting |

### `permission_handler` on iOS: SwiftPM vs CocoaPods

> CocoaPods trunk went permanently read-only on **December 2, 2026**, and **Swift Package Manager (SwiftPM)** is now Flutter's default on iOS/macOS. Old pods still build, but new updates are on SwiftPM.

#### With Swift Package Manager (default)

You do **not** need any `Podfile` macros. `permission_handler_apple` scans your `Info.plist` files automatically and compiles only the permissions whose `NS...UsageDescription` keys are present.

Two things that catch people out with SwiftPM:
1. **Stale cache after editing `Info.plist`:** If you add a key and it still acts disabled, clear DerivedData and rebuild:
   ```bash
   rm -rf ~/Library/Developer/Xcode/DerivedData
   flutter clean && flutter pub get
   ```
2. **Flavors / multiple plists:** SwiftPM reads keys across *all* your `Info.plist` files globally. Don't leave unused permission keys in a debug or flavor plist, or they can still get compiled into your release binary.

#### Still using CocoaPods? (legacy / fallback)

If your project still falls back to CocoaPods because of an older plugin, `permission_handler` needs `GCC_PREPROCESSOR_DEFINITIONS` in `ios/Podfile`. Turn on (`=1`) **only** the ones you use and also declare in `Info.plist`. Leaving an unused macro on can trigger `ITMS-90683` during App Store upload.

```ruby
post_install do |installer|
  installer.pods_project.targets.each do |target|
    flutter_additional_ios_build_settings(target)
    target.build_configurations.each do |config|
      config.build_settings['GCC_PREPROCESSOR_DEFINITIONS'] ||= [
        '$(inherited)',
        'PERMISSION_CAMERA=1',
        # 'PERMISSION_MICROPHONE=1',
        # 'PERMISSION_PHOTOS=1',
        # 'PERMISSION_PHOTOS_ADD_ONLY=1',
        # 'PERMISSION_LOCATION=1',
        # 'PERMISSION_NOTIFICATIONS=1',
        # 'PERMISSION_BLUETOOTH=1',
        # 'PERMISSION_CONTACTS=1',
        # 'PERMISSION_EVENTS=1',             # write-only / legacy calendar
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

After changing `Podfile`, do a full rebuild (hot restart won't pick it up):

```bash
flutter clean && flutter pub get && cd ios && pod install && cd .. && flutter run
```

### Background modes & Privacy Manifest

- **`UIBackgroundModes`** (Xcode Signing & Capabilities): only turn on what you actually use (like `remote-notification`, `fetch`, `location`, `audio`, `bluetooth-central`).
- **`PrivacyInfo.xcprivacy`**: mandatory on the App Store since May 2024 if your app or any SDK uses Required Reason APIs (`UserDefaults`, disk space, file timestamps, boot time, etc.). Keep your plugins updated and add `ios/Runner/PrivacyInfo.xcprivacy` if your own native code uses them.

---

## Handling permissions in Dart

Add a real version in `pubspec.yaml` (don't write `^latest`, `flutter pub get` will fail):

```yaml
dependencies:
  permission_handler: ^13.1.0
```

### 1. Don't return a plain `bool`

If you only check `status.isGranted`, a user who picks *Limited* photos on iOS looks "denied" to your app. Use a small enum instead.

```dart
// lib/core/permissions/permission_result.dart
enum AppPermissionResult {
  granted,
  limited,
  provisional,
  denied,
  permanentlyDenied,
  restricted;

  bool get canProceed =>
      this == granted || this == limited || this == provisional;
}
```

### 2. Keep the service thin

Put `openAppSettings()` behind a method, but don't auto-call it inside the service. Let the UI ask the user first.

```dart
// lib/core/permissions/permission_service.dart
import 'package:permission_handler/permission_handler.dart';

import 'permission_result.dart';

class PermissionService {
  bool _isRequesting = false;

  Future<AppPermissionResult> check(Permission permission) async {
    return _map(await permission.status);
  }

  Future<AppPermissionResult> request(Permission permission) async {
    // Prevents ERROR_ALREADY_REQUESTING_PERMISSIONS if the user double-taps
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
      return _map(await permission.request());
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

Two small gotchas:
- **Android `isPermanentlyDenied`:** `shouldShowRequestPermissionRationale()` returns `false` both *before* the first ask and *after* permanent denial. Check the result returned by `.request()`, don't trust `status.isPermanentlyDenied` alone before asking.
- **Location:** Use `Permission.locationWhenInUse` explicitly instead of generic `Permission.location`. Only ask for `Permission.locationAlways` as a second step when you really need background tracking.

### 3. Show a dialog before opening Settings

```dart
Future<void> onScanQrTapped(
  BuildContext context,
  PermissionService permissions,
) async {
  final result = await permissions.request(Permission.camera);
  if (result.canProceed) {
    // Open scanner
    return;
  }
  if (!context.mounted) return;

  if (result == AppPermissionResult.permanentlyDenied) {
    final open = await showDialog<bool>(
      context: context,
      builder: (ctx) => AlertDialog(
        title: const Text('Camera access needed'),
        content: const Text(
          'Turn on camera access in Settings so you can scan QR codes.',
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(ctx, false),
            child: const Text('Not now'),
          ),
          TextButton(
            onPressed: () => Navigator.pop(ctx, true),
            child: const Text('Open Settings'),
          ),
        ],
      ),
    );
    if (open == true) await permissions.openSettings();
  } else {
    // Show a simple fallback message for denied / restricted
  }
}
```

### 4. Re-check when the user comes back from Settings

```dart
class _CameraViewState extends State<CameraView> with WidgetsBindingObserver {
  final _permissions = PermissionService();
  AppPermissionResult _status = AppPermissionResult.denied;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
    _refresh();
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    super.dispose();
  }

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    if (state == AppLifecycleState.resumed) _refresh();
  }

  Future<void> _refresh() async {
    final status = await _permissions.check(Permission.camera);
    if (mounted) setState(() => _status = status);
  }

  @override
  Widget build(BuildContext context) {
    // Show camera if _status.canProceed, otherwise show fallback UI
    return const SizedBox.shrink();
  }
}
```

---

## Quick guide by feature

- **Camera / QR (`camera`, `mobile_scanner`):** `CAMERA` + `uses-feature required="false"` on Android; `NSCameraUsageDescription` on iOS.
- **Photos (`image_picker`):** Use the Android Photo Picker (no storage/media permission needed). On iOS, handle `limited` selection, and use `NSPhotoLibraryAddUsageDescription` if you only save images.
- **Files (`file_picker`):** Uses system pickers (SAF / `UIDocumentPickerViewController`). You usually don't need storage permissions at all.
- **Location (`geolocator`):** Android needs `COARSE` + `FINE` (`BACKGROUND` separately if needed). iOS needs `WhenInUse` (`AlwaysAndWhenInUse` + background mode if needed). Just showing a map doesn't require location permission.
- **Push & local notifications (`firebase_messaging`, `flutter_local_notifications`):** Android 13+ needs `POST_NOTIFICATIONS` (local notifications also often need Gradle core library desugaring). iOS needs Push capability + APNs + `remote-notification` if using data/silent pushes.
- **Microphone / speech (`record`, `speech_to_text`):** `RECORD_AUDIO` on Android; `NSMicrophoneUsageDescription` (+ `NSSpeechRecognitionUsageDescription` for speech) on iOS.
- **Bluetooth (`flutter_blue_plus`):** Split Android 12+ (`neverForLocation` on scan when possible) and Android <=11 (`maxSdkVersion="30"` + `ACCESS_FINE_LOCATION`). `NSBluetoothAlwaysUsageDescription` on iOS.
- **Biometrics (`local_auth`):** `FlutterFragmentActivity` on Android, `NSFaceIDUsageDescription` on iOS, plus a PIN/password fallback.
- **Contacts (`flutter_contacts`):** `READ_CONTACTS` / `WRITE_CONTACTS` on Android; `NSContactsUsageDescription` on iOS (handle `limited` on iOS 18+).
- **Calendar (`device_calendar`):** `READ_CALENDAR` / `WRITE_CALENDAR` on Android; iOS 17+ `NSCalendarsFullAccessUsageDescription` or `NSCalendarsWriteOnlyUsageDescription`.
- **Deep links / App Links:** Not runtime permissions. Needs Android `<intent-filter>` + `assetlinks.json` and iOS Associated Domains + `apple-app-site-association`.
- **Background tasks:** `Timer.periodic` dies when the OS suspends your app. Use `WorkManager`, `BGTaskScheduler`, or typed Android 14+ foreground services.

---

## Common issues & fixes

| Problem | What's usually wrong |
|---|---|
| `permission_handler` always returns `denied` on iOS | **SwiftPM:** missing `Info.plist` key or stale DerivedData cache. **CocoaPods:** missing `GCC_PREPROCESSOR_DEFINITIONS` in `ios/Podfile`. |
| App Store error `ITMS-90683` | A permission was compiled in (unused `Podfile` macro or key in another flavor plist) without a matching usage description. |
| Play rejects for `READ_MEDIA_IMAGES` / `VIDEO` | A plugin merged them in, or an old build is still on a testing track. Strip with `tools:node="remove"` and update *all* tracks. |
| App missing on tablets in Play Store | `CAMERA` implies `uses-feature required="true"`. Set `android:required="false"`. |
| `local_auth` crashes on Android | `MainActivity` still extends `FlutterActivity` instead of `FlutterFragmentActivity`. |
| Works in Debug, breaks in Release | Missing `INTERNET` in release manifest, R8/ProGuard shrinking, `minSdk` mismatch, or missing release SHA-1/SHA-256 in Firebase. |
| Popup never shows up | Already granted, permanently denied, missing manifest/plist entry, or `POST_NOTIFICATIONS` never requested on Android 13+. |
| `ERROR_ALREADY_REQUESTING_PERMISSIONS` | Two `.request()` calls ran at the same time. Guard with an in-flight flag. |

---

## Before you release

Real devices only for final checks (simulators miss camera, Bluetooth, biometrics, and real APNs pushes):

- [ ] Inspect the release `.aab` merged `AndroidManifest.xml` in Android Studio (`Analyze APK...`)
- [ ] Add `android:required="false"` for optional hardware like camera
- [ ] Check `Info.plist` (all flavors), `UIBackgroundModes`, and `PrivacyInfo.xcprivacy`
- [ ] Clear DerivedData after plist edits if using SwiftPM (or check `Podfile` macros if still on CocoaPods)
- [ ] Update Play Console Data Safety & sensitive permission forms across *all* active tracks
- [ ] Update App Store Privacy labels and make sure usage text matches real behavior
- [ ] Test Allow, Deny, Permanent Denial -> Settings -> Enable, and Revoke-in-Settings -> Resume
- [ ] Test both fresh install and upgrade from the previous version

Optional tip for teams: drop a short note in your PR whenever you add a plugin that touches native permissions (package version, Android/iOS entries, min SDK changes, and any Play/App Store declaration needed). Saves the next dev a lot of guessing.

---

## Useful links

- [Flutter docs](https://docs.flutter.dev/)
- [`permission_handler` on pub.dev](https://pub.dev/packages/permission_handler)
- [Flutter Swift Package Manager guide](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers)
- [Android permissions overview](https://developer.android.com/guide/topics/permissions/overview)
- [Google Play Photo & Video Permissions policy](https://support.google.com/googleplay/android-developer/answer/14115180)
- [Apple privacy & Privacy Manifests](https://developer.apple.com/privacy/)
- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
