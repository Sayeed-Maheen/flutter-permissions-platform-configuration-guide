# Flutter Permissions & Platform Configuration Guide

> A practical, developer-focused reference for understanding, configuring, requesting, testing, and shipping platform permissions and platform capabilities in Flutter applications.

**Document type:** Developer Documentation  
**Audience:** Flutter developers, mobile developers, technical leads, and contributors  
**Platforms:** Android and iOS  
**Scope:** Permissions, native configuration, runtime handling, testing, privacy, and store-readiness

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [What Is a Platform Permission?](#2-what-is-a-native-permission)
3. [How Flutter, Android, and iOS Work Together](#3-how-flutter-android-and-ios-work-together)
4. [Permission Lifecycle](#4-permission-lifecycle)
5. [Before Adding a Flutter Package](#5-before-adding-a-flutter-package)
6. [Android Permission Configuration](#6-android-permission-configuration)
7. [iOS Permission Configuration](#7-ios-permission-configuration)
8. [Runtime Permission Handling in Flutter](#8-runtime-permission-handling-in-flutter)
9. [Feature-by-Feature Permission Guide](#9-feature-by-feature-permission-guide)
10. [Common Flutter Packages](#10-common-flutter-packages)
11. [Permission UX Guidelines](#11-permission-ux-guidelines)
12. [Security and Privacy](#12-security-and-privacy)
13. [Testing Permissions](#13-testing-permissions)
14. [Troubleshooting](#14-troubleshooting)
15. [App Store and Google Play Considerations](#15-app-store-and-google-play-considerations)
16. [Recommended Project Structure](#16-recommended-project-structure)
17. [Permission Matrix](#17-permission-matrix)
18. [Production Checklist](#18-production-checklist)
19. [Frequently Asked Questions](#19-frequently-asked-questions)
20. [Key Principles](#20-key-principles)
21. [References](#21-references)

---

# 1. Introduction

Flutter allows developers to build applications using Dart while targeting Android and iOS from a shared codebase.

However, many application features interact with operating-system capabilities that are controlled by Android or iOS.

Examples include:

- Camera
- Photos and videos
- Microphone
- Location
- Notifications
- Bluetooth
- Contacts
- Calendar
- Biometrics
- Speech recognition
- Background services
- Tracking
- Files and external storage

These capabilities are not controlled exclusively by Flutter.

A typical integration looks like this:

```text
Flutter application
        |
        v
Flutter package/plugin
        |
        v
Native Android / iOS API
        |
        v
Operating-system permission
        |
        v
User decision
        |
        v
Feature access
```

Therefore, installing a package is only one part of a native integration.

A reliable implementation normally requires:

1. Understanding what native capability the package uses.
2. Configuring the Android platform when required.
3. Configuring the iOS platform when required.
4. Requesting runtime permission when required.
5. Handling denial and restricted states.
6. Testing the feature on real devices.
7. Reviewing privacy and store requirements before release.

---

# 2. What Is a Platform Permission?

A platform permission is authorization controlled by the operating system that allows an application to access a protected device capability or user data.

For example:

```text
Camera
    -> Application wants to take a photo
    -> OS asks whether the application can use the camera
```

Another example:

```text
Location
    -> Application wants the user's location
    -> OS asks whether location access is allowed
```

The important point is:

> Flutter does not bypass Android or iOS security controls.

Flutter plugins ultimately communicate with native platform APIs, and those APIs remain subject to operating-system rules.

---

## 2.1 Permission Is Not the Same as Package Installation

Installing:

```yaml
dependencies:
  camera: ^latest
```

does not mean that the user has granted camera access.

The application may need:

```text
Package
+
Native configuration
+
Runtime permission
+
Feature implementation
```

---

## 2.2 Three Things Developers Commonly Confuse

### Manifest / Info.plist Declaration

This tells the operating system what the application may need.

### Runtime Permission

This asks the user to grant access when the operating system requires it.

### Capability / Entitlement

Some iOS and Android features require additional platform configuration beyond a normal permission.

For example:

```text
Camera
    -> Permission

Push Notifications
    -> Permission + platform configuration

Universal Links
    -> Capability/configuration

Background Location
    -> Permission + background configuration + platform restrictions
```

---

# 3. How Flutter, Android, and iOS Work Together

Flutter applications contain a shared Dart layer and platform-specific projects.

Typical project structure:

```text
my_flutter_app/
├── android/
├── ios/
├── lib/
├── test/
├── pubspec.yaml
└── ...
```

The important native locations are:

```text
Android:
android/app/src/main/AndroidManifest.xml

iOS:
ios/Runner/Info.plist
```

Some integrations also require:

```text
Android:
Gradle configuration
Kotlin/Java code
services
receivers
intent filters
resources

iOS:
Capabilities
Entitlements
AppDelegate configuration
Pod configuration
URL schemes
Associated Domains
Background Modes
```

---

## 3.1 The General Integration Model

```text
                    Flutter
                       |
             +---------+---------+
             |                   |
             v                   v
          Android               iOS
             |                   |
      Manifest / Gradle      Info.plist /
      Runtime Permission     Capabilities
             |                   |
             +---------+---------+
                       |
                       v
                Native OS APIs
                       |
                       v
               User Permission
```

---

# 4. Permission Lifecycle

A robust permission flow should normally follow this lifecycle:

```text
1. User starts a feature
        |
        v
2. Determine required permission
        |
        v
3. Check current permission status
        |
        +---- Granted ------> Use feature
        |
        +---- Not granted
                 |
                 v
          Request permission
                 |
        +--------+--------+
        |                 |
      Granted           Denied
        |                 |
        v                 v
   Use feature       Explain/fallback
                          |
                          v
                  Permanently denied?
                     |           |
                    No          Yes
                     |           |
                     v           v
                  Retry       Open Settings
```

---

## 4.1 Do Not Request Everything at Startup

Avoid this approach:

```text
Application starts

Request camera
Request microphone
Request location
Request contacts
Request Bluetooth
Request notifications
Request photos
```

This creates a poor user experience and makes it difficult for users to understand why access is needed.

Prefer:

```text
User taps "Scan QR Code"
        |
        v
Request camera permission
        |
        v
Open scanner
```

And:

```text
User taps "Use Current Location"
        |
        v
Request location permission
        |
        v
Read location
```

---

# 5. Before Adding a Flutter Package

One of the most important habits in Flutter development is checking a package's native requirements before using it.

## 5.1 Package Evaluation Checklist

Before adding a package, ask:

```text
[ ] Does the package access hardware?
[ ] Does it access personal or sensitive data?
[ ] Does it run native Android code?
[ ] Does it run native iOS code?
[ ] Does Android require a manifest permission?
[ ] Does iOS require an Info.plist usage description?
[ ] Is runtime permission required?
[ ] Are Android API-level differences involved?
[ ] Are iOS capabilities required?
[ ] Are background modes required?
[ ] Are there Google Play restrictions?
[ ] Are there App Store privacy requirements?
[ ] Does the package require a minimum Android SDK?
[ ] Does the package require a minimum iOS deployment target?
```

---

## 5.2 Read the Package Documentation

Do not rely only on package installation instructions.

Check:

- Package documentation
- Package changelog
- Android setup
- iOS setup
- Permission requirements
- Example project
- Minimum platform versions
- Known issues
- Store-related requirements

Native requirements can change between package versions.

---

## 5.3 Never Copy Old Configuration Blindly

A configuration found in an old tutorial may no longer be correct.

For example:

```text
Android storage
Bluetooth
Notifications
Photos/media
Location
```

have all evolved across Android releases.

Likewise, iOS permission and privacy requirements can change between releases.

Always verify the requirements for:

```text
Flutter version
Plugin version
Android API level
iOS deployment target
Target SDK
```

---

# 6. Android Permission Configuration

Android permissions are primarily declared in:

```text
android/app/src/main/AndroidManifest.xml
```

Example:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.CAMERA"/>

    <application
        android:label="My App"
        android:name="${applicationName}"
        android:icon="@mipmap/ic_launcher">

        ...

    </application>

</manifest>
```

---

## 6.1 Where a Permission Should Be Declared

Permissions normally belong directly under the `<manifest>` element:

```xml
<manifest ...>

    <uses-permission android:name="..."/>

    <application>
        ...
    </application>

</manifest>
```

Do not place `<uses-permission>` inside `<application>`.

---

## 6.2 Common Android Permissions

| Capability | Typical Android Permission |
|---|---|
| Camera | `android.permission.CAMERA` |
| Microphone | `android.permission.RECORD_AUDIO` |
| Fine location | `android.permission.ACCESS_FINE_LOCATION` |
| Coarse location | `android.permission.ACCESS_COARSE_LOCATION` |
| Background location | `android.permission.ACCESS_BACKGROUND_LOCATION` |
| Notifications | `android.permission.POST_NOTIFICATIONS` |
| Read contacts | `android.permission.READ_CONTACTS` |
| Write contacts | `android.permission.WRITE_CONTACTS` |
| Read calendar | `android.permission.READ_CALENDAR` |
| Write calendar | `android.permission.WRITE_CALENDAR` |
| Modern image media | `android.permission.READ_MEDIA_IMAGES` |
| Modern video media | `android.permission.READ_MEDIA_VIDEO` |
| Bluetooth scan | `android.permission.BLUETOOTH_SCAN` |
| Bluetooth connect | `android.permission.BLUETOOTH_CONNECT` |
| Bluetooth advertise | `android.permission.BLUETOOTH_ADVERTISE` |
| Internet | `android.permission.INTERNET` |

The exact requirement depends on the feature, Android version, target SDK, and package.

---

# 7. iOS Permission Configuration

iOS commonly uses `Info.plist` to provide human-readable reasons for sensitive access.

File:

```text
ios/Runner/Info.plist
```

Example:

```xml
<key>NSCameraUsageDescription</key>
<string>This app uses the camera to scan QR codes.</string>
```

The text should describe the real purpose of the access.

---

## 7.1 Why iOS Usage Descriptions Matter

iOS expects applications to explain why sensitive access is required.

Bad:

```xml
<string>Camera permission.</string>
```

Better:

```xml
<string>This app uses the camera to scan QR codes and capture profile photos.</string>
```

The description should be:

- Clear
- Specific
- Truthful
- Relevant to the feature

---

## 7.2 Common iOS Usage Description Keys

| Capability | Typical `Info.plist` Key |
|---|---|
| Camera | `NSCameraUsageDescription` |
| Microphone | `NSMicrophoneUsageDescription` |
| Photos | `NSPhotoLibraryUsageDescription` |
| Add photos | `NSPhotoLibraryAddUsageDescription` |
| Location while in use | `NSLocationWhenInUseUsageDescription` |
| Location always | `NSLocationAlwaysAndWhenInUseUsageDescription` |
| Bluetooth | `NSBluetoothAlwaysUsageDescription` |
| Contacts | `NSContactsUsageDescription` |
| Calendar | `NSCalendarsUsageDescription` |
| Face ID | `NSFaceIDUsageDescription` |
| Speech recognition | `NSSpeechRecognitionUsageDescription` |
| Tracking | `NSUserTrackingUsageDescription` |

Only add keys that correspond to actual application behavior and the requirements of the package/feature.

---

# 8. Runtime Permission Handling in Flutter

Native configuration and runtime permission are separate concerns.

A common Flutter solution is:

```yaml
dependencies:
  permission_handler: ^latest
```

Always use the package version appropriate for the project and verify its current platform setup.

---

## 8.1 Requesting Camera Permission

Example:

```dart
import 'package:permission_handler/permission_handler.dart';

Future<bool> requestCameraPermission() async {
    final status = await Permission.camera.request();
    return status.isGranted;
}
```

Usage:

```dart
final allowed = await requestCameraPermission();

if (allowed) {
    // Start camera feature
}
```

---

## 8.2 Checking Permission Before Requesting

```dart
final status = await Permission.camera.status;

if (status.isGranted) {
    // Use camera
} else {
    final result = await Permission.camera.request();

    if (result.isGranted) {
        // Use camera
    }
}
```

---

## 8.3 Handling Permanent Denial

```dart
final status = await Permission.camera.request();

if (status.isGranted) {
    // Continue
} else if (status.isPermanentlyDenied) {
    await openAppSettings();
}
```

The exact available statuses depend on the permission and platform.

---

## 8.4 A Reusable Permission Service

For medium and large applications, centralize common permission operations.

Example:

```dart
import 'package:permission_handler/permission_handler.dart';

class PermissionService {
    Future<bool> requestCamera() async {
        final status = await Permission.camera.request();
        return status.isGranted;
    }

    Future<bool> requestMicrophone() async {
        final status = await Permission.microphone.request();
        return status.isGranted;
    }

    Future<bool> requestLocation() async {
        final status = await Permission.location.request();
        return status.isGranted;
    }

    Future<bool> requestNotification() async {
        final status = await Permission.notification.request();
        return status.isGranted;
    }
}
```

This prevents permission code from being duplicated throughout the application.

---

# 9. Feature-by-Feature Permission Guide

## 9.1 Camera

### Common use cases

- Taking profile photos
- Document capture
- QR scanning
- Barcode scanning
- Video recording

### Common Flutter packages

```text
camera
image_picker
mobile_scanner
```

### Android

Typical permission:

```xml
<uses-permission android:name="android.permission.CAMERA"/>
```

### iOS

Typical configuration:

```xml
<key>NSCameraUsageDescription</key>
<string>This app uses the camera to scan QR codes and capture photos.</string>
```

### Runtime

Camera access should be requested when the user starts a camera-dependent feature.

### Testing

Test:

```text
[ ] First launch
[ ] Allow
[ ] Deny
[ ] Permanently denied
[ ] Camera unavailable
[ ] Permission changed in Settings
```

---

## 9.2 Photos and Gallery

### Common use cases

- Profile photo selection
- Document upload
- Image attachment
- Video selection

### Important consideration

Android photo/media access differs by Android version.

Modern Android versions use more granular media access than older versions.

Do not automatically add broad storage permissions.

### iOS

Common usage description:

```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>This app uses your photo library so you can select images to upload.</string>
```

If saving images to the photo library is required:

```xml
<key>NSPhotoLibraryAddUsageDescription</key>
<string>This app needs access to save images to your photo library.</string>
```

### Best practice

If the platform or picker provides a system document/photo picker that does not require broad library access, prefer it where appropriate.

---

## 9.3 File Picker

File selection is different from broad storage access.

A document picker may allow the user to explicitly choose a file without giving the application unrestricted access to device storage.

This is generally preferable to requesting broad storage permissions when they are unnecessary.

Typical Flutter package:

```text
file_picker
```

Before adding storage permissions, verify whether the package and Android/iOS version actually require them.

---

## 9.4 Location

### Common use cases

- Maps
- Nearby services
- Delivery tracking
- Attendance
- Geofencing
- Navigation

### Android

Typical permissions:

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
```

Background location requires additional configuration and should only be requested when genuinely necessary.

### iOS

Typical foreground configuration:

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>This app uses your location to provide location-based services.</string>
```

### Best practice

If the application only needs location while the user is actively using a feature, do not request background location.

---

## 9.5 Notifications

### Common use cases

- Push notifications
- Chat messages
- Order updates
- Reminders
- System alerts

### Android

Modern Android versions require notification permission handling for applications targeting the relevant API levels.

Typical declaration:

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
```

### iOS

Notification authorization must be requested through the notification API or the notification package being used.

Example with Firebase Messaging:

```dart
await FirebaseMessaging.instance.requestPermission(
    alert: true,
    badge: true,
    sound: true,
);
```

### Important

Push notification setup is more than permission.

It may also involve:

```text
Firebase configuration
Android configuration
APNs configuration
Notification capabilities
Device tokens
Foreground handling
Background handling
Server-side notification delivery
```

---

## 9.6 Microphone

### Common use cases

- Voice messages
- Audio recording
- Video recording with audio
- Voice calls
- Speech recognition

### Android

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
```

### iOS

```xml
<key>NSMicrophoneUsageDescription</key>
<string>This app uses the microphone to record audio.</string>
```

Request microphone access only when the user starts an audio-related feature.

---

## 9.7 Bluetooth

Bluetooth requirements depend heavily on Android/iOS versions and the type of Bluetooth operation.

Modern Android may require:

```xml
<uses-permission android:name="android.permission.BLUETOOTH_SCAN"/>
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT"/>
<uses-permission android:name="android.permission.BLUETOOTH_ADVERTISE"/>
```

iOS may require a Bluetooth usage description such as:

```xml
<key>NSBluetoothAlwaysUsageDescription</key>
<string>This app uses Bluetooth to communicate with nearby devices.</string>
```

Do not copy all Bluetooth permissions into every project.

Determine whether the application:

```text
Scans
Connects
Advertises
Communicates with peripherals
Runs in background
```

and configure only what is required.

---

## 9.8 Contacts

### Android

```xml
<uses-permission android:name="android.permission.READ_CONTACTS"/>
```

For writing contacts:

```xml
<uses-permission android:name="android.permission.WRITE_CONTACTS"/>
```

### iOS

```xml
<key>NSContactsUsageDescription</key>
<string>This app uses your contacts so you can select people from your address book.</string>
```

If the feature is read-only, do not request write access.

---

## 9.9 Calendar

### Android

```xml
<uses-permission android:name="android.permission.READ_CALENDAR"/>
<uses-permission android:name="android.permission.WRITE_CALENDAR"/>
```

### iOS

Use the appropriate calendar usage description required by the iOS SDK/API being used.

Only request read/write access when the application actually needs it.

---

## 9.10 Biometrics

Common package:

```text
local_auth
```

Use cases:

- Fingerprint authentication
- Face authentication
- Device biometric authentication

iOS may require:

```xml
<key>NSFaceIDUsageDescription</key>
<string>This app uses Face ID to securely authenticate you.</string>
```

The application should still have a fallback authentication method when appropriate.

Example:

```text
Biometric authentication
        |
        +-- Success --> Continue
        |
        +-- Failed --> Retry / fallback
        |
        +-- Unavailable --> Password / PIN / other authentication
```

---

## 9.11 QR and Barcode Scanning

QR scanning normally requires camera access.

Typical package:

```text
mobile_scanner
```

Configuration generally follows the camera requirements:

```text
Android
    -> CAMERA permission

iOS
    -> NSCameraUsageDescription
```

Do not request camera access at application startup if scanning is only available on a specific screen.

---

## 9.12 Maps

Map display and location access are separate concepts.

For example:

```text
Showing a map
    !=
Reading the user's location
```

An application may display a map without requesting location permission.

If the application includes:

```text
"Show my location"
```

then location access may be required.

Maps may also require:

```text
API keys
Platform configuration
Billing configuration
Bundle/application identifiers
```

These are configuration requirements, not necessarily runtime permissions.

---

## 9.13 Firebase

Firebase services have different platform requirements.

Examples:

```text
Firebase Messaging
Firebase Analytics
Firebase Crashlytics
Firebase Authentication
Firebase Storage
```

Do not assume that installing the Firebase base package means every Firebase service is configured.

For Firebase Messaging, for example, setup may involve:

```text
Android Firebase configuration
iOS Firebase configuration
APNs
Notification permission
Foreground/background handling
Server configuration
```

---

## 9.14 Deep Links and Universal Links

Deep linking usually involves native configuration rather than a traditional runtime permission.

Android may use:

```text
Intent filters
App links
```

iOS may use:

```text
URL schemes
Associated Domains
Universal Links
Entitlements
```

Example flow:

```text
https://example.com/referral/123
             |
             v
       Operating System
             |
             v
       Flutter Application
             |
             v
            Router
             |
             v
       Referral Details
```

---

## 9.15 Background Services

Background functionality is platform-controlled and significantly more restricted than normal foreground execution.

Examples:

```text
Background location
Background audio
Background Bluetooth
Background fetch
Background processing
```

Do not assume that:

```dart
Timer.periodic(...)
```

will continue indefinitely after the application is suspended or terminated.

Background functionality should use the supported mechanisms for the target platform and the actual business requirement.

---

# 10. Common Flutter Packages

The following table is a starting point, not a substitute for package documentation.

| Package / Feature | Native Capability | Typical Android Requirement | Typical iOS Requirement |
|---|---|---|---|
| `camera` | Camera | Camera permission | Camera usage description |
| `image_picker` | Photos / Camera | Version/use-case dependent | Photos / Camera usage description as applicable |
| `mobile_scanner` | Camera | Camera permission | Camera usage description |
| `geolocator` | Location | Location permission | Location usage description |
| `permission_handler` | Permission APIs | Depends on requested permission | Depends on requested permission |
| `local_auth` | Biometrics | Biometric/device auth | Biometric/Face ID configuration |
| `firebase_messaging` | Push notifications | Notification permission on applicable Android versions | Notification authorization + APNs setup |
| `flutter_local_notifications` | Local notifications | Notification configuration | Notification configuration |
| `file_picker` | File/document selection | Usually picker/API dependent | System picker/API dependent |
| Bluetooth packages | Bluetooth | API-level dependent permissions | Bluetooth configuration |
| Audio recorder packages | Microphone | Microphone permission | Microphone usage description |
| Speech recognition packages | Speech/microphone | Package/API dependent | Speech + microphone configuration |
| Contacts packages | Contacts | Contacts permission | Contacts usage description |

**Always check the documentation for the exact package version.**

---

# 11. Permission UX Guidelines

Permissions are not only a technical problem. They are also a user-experience problem.

## 11.1 Explain Before Asking

Instead of immediately triggering a system dialog, explain the purpose when useful.

Example:

```text
Camera Access

We need access to your camera to scan the QR code.

[Continue]
```

Then request the system permission.

---

## 11.2 Ask in Context

Good:

```text
User opens QR Scanner
        |
        v
Explain camera requirement
        |
        v
Request camera permission
```

Bad:

```text
Application launches
        |
        v
Request camera permission
```

---

## 11.3 Handle Denial Gracefully

If the user denies permission:

```text
Do not crash.
Do not repeatedly show the same dialog.
Do not block unrelated features.
```

Instead provide:

```text
Explanation
Alternative action
Retry option
Settings option when appropriate
```

---

## 11.4 Never Manipulate the User

Avoid misleading messages such as:

```text
"Allow camera or the application will not work."
```

when the camera is only used by an optional feature.

Be truthful about whether the feature is required.

---

# 12. Security and Privacy

Permissions grant access to sensitive device capabilities and user information.

## 12.1 Request Minimum Access

Follow the principle:

> Request the minimum access required to perform the feature.

For example:

```text
Need to select one document
    -> Use a document picker

Need to scan a QR code
    -> Camera

Need current location while using a screen
    -> Foreground location
```

Do not request unrelated permissions.

---

## 12.2 Do Not Store Permission Status as Permanent Truth

Avoid:

```dart
bool cameraAllowed = true;
```

as the application's permanent source of truth.

The user can change permissions outside the application.

Correct approach:

```text
Application resumes
       |
       v
Check current OS permission state
       |
       v
Update application behavior
```

---

## 12.3 Minimize Sensitive Data

Permission is not a license to collect everything.

If location is needed:

```text
Collect only the location data required.
```

If contacts are needed:

```text
Access only when necessary.
```

If photos are needed:

```text
Avoid retaining unnecessary copies.
```

---

## 12.4 Do Not Add Fake Permission Reasons

A usage description must match actual behavior.

Do not write:

```text
"This app uses your location to improve your experience."
```

if the application actually uses location for attendance or delivery tracking.

Specific descriptions are better.

---

# 13. Testing Permissions

Permission behavior must be tested on real devices whenever possible.

## 13.1 Basic Test Matrix

For each permission, test:

```text
[ ] First request
[ ] Allow
[ ] Deny
[ ] Request again after denial
[ ] Permanently denied / restricted state where applicable
[ ] Open Settings
[ ] Enable permission from Settings
[ ] Disable permission from Settings
[ ] Return to application
[ ] Application resumes correctly
```

---

## 13.2 Android Testing

Test on representative Android versions supported by the application.

Pay particular attention to API-level changes affecting:

```text
Notifications
Storage/media
Bluetooth
Location
Background behavior
```

Also test:

```text
Debug build
Release build
Fresh installation
Upgrade from an older version
```

---

## 13.3 iOS Testing

Test:

```text
Allow
Don't Allow
Limited access where applicable
Settings changes
Application resume
Fresh installation
Application upgrade
```

Some permission states are difficult or impossible to reproduce exactly in a simulator, so use physical devices for important validation.

---

## 13.4 Test the Feature, Not Just the Dialog

A permission test is not complete simply because the dialog appeared.

Example:

```text
Camera permission granted
        |
        v
Camera opens
        |
        v
Image captured
        |
        v
Image processed
        |
        v
Image uploaded
```

Every stage should be verified.

---

# 14. Troubleshooting

## 14.1 Camera Works on Android but Fails on iOS

Check:

```text
ios/Runner/Info.plist
```

Confirm that the camera usage description exists and that the package's iOS setup has been completed.

---

## 14.2 Permission Dialog Does Not Appear

Check:

```text
[ ] Permission is actually required
[ ] Native configuration is correct
[ ] Permission was not already granted
[ ] Permission was not permanently denied
[ ] Package setup is complete
[ ] Correct platform is being tested
[ ] Device settings are not blocking access
```

---

## 14.3 Permission Was Denied Permanently

Do not continuously request the same permission.

Use an appropriate settings flow:

```dart
await openAppSettings();
```

Explain to the user why the feature requires the permission.

---

## 14.4 Works in Debug but Not Release

Check:

```text
[ ] AndroidManifest.xml
[ ] Merged manifest
[ ] iOS Info.plist
[ ] Entitlements
[ ] Capabilities
[ ] Release signing
[ ] Target SDK
[ ] Minimum SDK
[ ] Plugin configuration
[ ] Store configuration
```

---

## 14.5 Old Tutorial Uses Storage Permissions

Do not blindly copy it.

Android storage behavior has changed significantly across Android versions.

First determine whether the application actually needs:

```text
Direct filesystem access
Media access
Document picker
App-specific storage
```

Then use the platform-supported solution for the target Android versions.

---

# 15. App Store and Google Play Considerations

Technical permission configuration is only part of release preparation.

## 15.1 Google Play

Before publishing, review:

```text
[ ] Requested permissions
[ ] Why each permission is required
[ ] Sensitive permission policy requirements
[ ] Data collection
[ ] Data safety information
[ ] Background access
[ ] Target SDK requirements
```

Some permissions, particularly highly sensitive permissions such as SMS, call-related access, and background location, may have additional policy requirements.

---

## 15.2 Apple App Store

Review:

```text
[ ] Permission usage descriptions
[ ] Privacy declarations
[ ] Data collection
[ ] Tracking behavior
[ ] Required capabilities
[ ] Background modes
[ ] App privacy information
```

Apple may reject an application if it requests access that is not justified by the application's functionality.

---

## 15.3 Store Compliance Principle

A permission should pass three tests:

```text
Technical
    |
    v
Does the application need it?

Privacy
    |
    v
Does the application explain its use?

Store policy
    |
    v
Is the requested access allowed and properly declared?
```

---

# 16. Recommended Project Structure

For a larger Flutter application, permission infrastructure can be centralized.

Example:

```text
lib/
├── core/
│   ├── permissions/
│   │   ├── permission_service.dart
│   │   ├── permission_helper.dart
│   │   └── permission_result.dart
│   │
│   ├── network/
│   ├── storage/
│   ├── routing/
│   └── utils/
│
├── features/
│   ├── authentication/
│   ├── profile/
│   ├── referral/
│   │   └── presentation/
│   │       └── pages/
│   │           └── qr_scanner_page.dart
│   └── notifications/
│
└── main.dart
```

The important architectural principle is:

```text
Permission Service
        |
        | provides permission operations
        v
Feature
        |
        | decides when permission is needed
        v
User interaction
```

For example:

```text
PermissionService
    -> requestCamera()

QRScannerFeature
    -> decides camera is required
```

The permission service should not decide business logic such as when a QR scanner should appear.

---

# 17. Permission Matrix

Every production application should maintain a permission matrix.

Example:

| Feature | Capability | Android | iOS | Runtime Request | Required |
|---|---|---:|---:|---:|---:|
| QR Scanner | Camera | Yes | Yes | Yes | Yes |
| Profile image capture | Camera | Yes | Yes | Yes | Optional |
| Profile image selection | Photos/Media | Version dependent | Yes | Version dependent | Optional |
| Push notifications | Notifications | Version dependent | Yes | Yes | Optional |
| Current location | Location | Yes | Yes | Yes | Feature dependent |
| Voice message | Microphone | Yes | Yes | Yes | Optional |
| Biometric login | Biometrics | Yes | Yes | Yes | Optional |
| Contact import | Contacts | Yes | Yes | Yes | Optional |
| Bluetooth device | Bluetooth | Version dependent | Version dependent | Yes | Feature dependent |

This table should be updated whenever a platform-dependent package or feature is added.

---

# 18. Production Checklist

## 18.1 Before Development

```text
[ ] Identify every native capability required
[ ] Review package documentation
[ ] Identify Android requirements
[ ] Identify iOS requirements
[ ] Identify runtime permission requirements
[ ] Identify capabilities and entitlements
[ ] Identify background requirements
[ ] Identify store policy implications
```

## 18.2 During Development

```text
[ ] Add only required native configuration
[ ] Implement runtime permission handling
[ ] Request permission in context
[ ] Handle denial
[ ] Handle permanent denial where applicable
[ ] Provide a fallback where possible
[ ] Test on real devices
```

## 18.3 Before Release

```text
[ ] Remove unused permissions
[ ] Review AndroidManifest.xml
[ ] Review Info.plist
[ ] Review entitlements
[ ] Review capabilities
[ ] Review background modes
[ ] Test fresh installation
[ ] Test application upgrade
[ ] Test permission changes from Settings
[ ] Verify privacy disclosures
[ ] Verify Google Play requirements
[ ] Verify App Store requirements
```

---

# 19. Frequently Asked Questions

## Does every Flutter package require a permission?

No.

Many packages only perform Dart-level functionality and require no sensitive native access.

Examples may include:

```text
State management
JSON serialization
Date formatting
HTTP clients
Local business logic
```

Always check the package documentation.

---

## Does installing `permission_handler` automatically grant permissions?

No.

It provides APIs for checking/requesting permissions. The operating system still controls whether access is granted.

---

## Do I need both Android and iOS configuration?

If the feature is used on both platforms and both platforms require configuration, yes.

Android and iOS have separate permission systems.

---

## Should all permissions be requested when the app starts?

No.

Request them when the related feature needs them.

---

## Can users change permission after granting it?

Yes.

Users can change permissions through device settings.

Therefore, applications should re-check important permissions when returning to the foreground.

---

## Does a camera package always require camera permission?

If the package actually uses the device camera, camera authorization is normally required.

However, the exact native setup depends on the package and platform implementation.

---

## Is storage permission always required to select a file?

No.

Modern Android and iOS provide system pickers that can allow users to explicitly select files without giving an application broad storage access.

---

## Is showing a map the same as requesting location?

No.

Displaying a map and accessing the user's current location are separate capabilities.

---

## Does push notification setup only require notification permission?

No.

Push notification systems can also require:

```text
Platform configuration
APNs
Firebase configuration
Device tokens
Background/foreground handling
Server-side delivery
```

---

## Can I copy permission configuration from another Flutter project?

You can use it as a reference, but do not copy it blindly.

The correct configuration depends on:

```text
Package
Package version
Flutter version
Android API level
Target SDK
iOS deployment target
Actual application features
```

---

# 20. Key Principles

The following principles should guide permission implementation in every Flutter project.

### 1. Request the minimum access necessary.

### 2. Request permission in context.

### 3. Explain sensitive access clearly.

### 4. Never assume that package installation completes native setup.

### 5. Always read the package's platform-specific documentation.

### 6. Treat Android and iOS as separate permission systems.

### 7. Handle denial gracefully.

### 8. Handle permanent denial where applicable.

### 9. Re-check permissions after returning from system settings.

### 10. Test on real devices.

### 11. Remove unused permissions before production.

### 12. Keep privacy disclosures consistent with actual behavior.

### 13. Do not use broad permissions when a narrower platform API is sufficient.

### 14. Consider Android API-level and iOS-version differences.

### 15. Review Google Play and App Store policies before release.

---

# 21. References

When implementing a platform-dependent Flutter feature, use the following sources in this order:

1. The official Flutter documentation
2. The official package/plugin documentation
3. Android Developers documentation
4. Apple Developer documentation
5. Google Play policy documentation
6. App Store Review Guidelines

Useful official resources:

- Flutter documentation: https://docs.flutter.dev/
- Android permissions: https://developer.android.com/guide/topics/permissions/overview
- Android permission changes: https://developer.android.com/about/versions
- Apple developer documentation: https://developer.apple.com/documentation/
- Apple privacy documentation: https://developer.apple.com/privacy/
- Apple App Store Review Guidelines: https://developer.apple.com/app-store/review/guidelines/
- Google Play policy center: https://support.google.com/googleplay/android-developer/
- `permission_handler`: https://pub.dev/packages/permission_handler

---

# Appendix A — Quick Decision Guide

When adding a new Flutter package, ask:

```text
Does it access hardware or sensitive user data?
        |
       NO
        |
        v
Probably no sensitive permission required.
Still check package documentation.
        |
       YES
        |
        v
What capability?
        |
        +---- Camera
        |
        +---- Photos / Media
        |
        +---- Location
        |
        +---- Microphone
        |
        +---- Notifications
        |
        +---- Bluetooth
        |
        +---- Contacts
        |
        +---- Calendar
        |
        +---- Biometrics
        |
        +---- Other
                |
                v
Check Android requirements
        |
        v
Check iOS requirements
        |
        v
Check runtime permission
        |
        v
Check capabilities/background requirements
        |
        v
Implement
        |
        v
Test
        |
        v
Review store/privacy requirements
```

---

# Appendix B — Minimal Permission Implementation Pattern

A reusable implementation pattern is:

```dart
Future<bool> requestPermission(Permission permission) async {
    final status = await permission.status;

    if (status.isGranted) {
        return true;
    }

    if (status.isPermanentlyDenied) {
        await openAppSettings();
        return false;
    }

    final result = await permission.request();

    return result.isGranted;
}
```

Example:

```dart
final cameraAllowed = await requestPermission(Permission.camera);

if (!cameraAllowed) {
    return;
}

openCamera();
```

The implementation should still be adapted to the application's UX and the exact behavior of the target permission.

---

# Appendix C — Native Configuration Quick Reference

## Android

Primary file:

```text
android/app/src/main/AndroidManifest.xml
```

Typical declaration:

```xml
<uses-permission android:name="android.permission.CAMERA"/>
```

Additional native configuration may exist in:

```text
android/app/build.gradle
android/app/build.gradle.kts
android/gradle.properties
Kotlin/Java source
resources
services
receivers
intent filters
```

---

## iOS

Primary file:

```text
ios/Runner/Info.plist
```

Typical declaration:

```xml
<key>NSCameraUsageDescription</key>
<string>This app uses the camera to scan QR codes.</string>
```

Additional native configuration may exist in:

```text
ios/Runner/*.entitlements
ios/Runner/AppDelegate.swift
ios/Runner/AppDelegate.m
Xcode Capabilities
Background Modes
Associated Domains
URL Schemes
Pod configuration
```

---

# Appendix D — Recommended Team Rule

For every new package that interacts with native functionality, add a short entry to the project's internal native-integration record:

```text
Package:
Version:
Feature:
Android permissions:
iOS usage descriptions:
Runtime permission:
Capabilities:
Background modes:
Minimum Android SDK:
Minimum iOS version:
Store considerations:
Tested devices:
Notes:
```

This makes future maintenance significantly easier and prevents native configuration from becoming undocumented project knowledge.

---

## Conclusion

Flutter provides a shared application layer, but Android and iOS remain independent operating systems with their own security, privacy, and platform rules.

The safest mental model is:

```text
Flutter Package
      +
Native Platform Configuration
      +
Runtime Permission
      +
User Consent
      +
Feature-specific Handling
      +
Testing
      +
Privacy / Store Compliance
      =
Production-ready Native Integration
```

A well-maintained permission configuration is not only about making a feature work. It protects users, reduces unexpected crashes, improves the user experience, simplifies maintenance, and helps keep the application compliant with platform policies.
