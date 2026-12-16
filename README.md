# Scroll-Less — Android-first Flutter prototype

## Included
- Black and purple interface
- Focus timer presets: 15, 25, 30, 45 and 60 minutes
- Custom duration (1–240 minutes)
- Unlimited focus timer mode
- Daily focus-goal setting and in-app focus-minute counter
- Scheduled focus time configuration (start/end time pickers)
- Instagram inbox, stories and profile shortcuts

## Important limitations
This is a prototype. Daily goal and schedule are settings/previews only: they do not yet restrict Instagram or automatically activate in the background. Focus-minute statistics are in-memory and reset when the app process restarts. Unlimited mode's minute counter is also a basic prototype counter.

This app does not currently block Reels or Explore. Instagram does not expose a supported public API to hide only those screens. Android usage access, accessibility services, and app restriction approaches need separate engineering, user-consent flows, reliability testing, and Google Play policy review before public release.

## Setup
Install Flutter stable and Android Studio with Android SDK. From this folder run:

```bash
flutter create --platforms=android .
flutter pub get
flutter run
```

If prompted, preserve the existing `lib/main.dart` and `pubspec.yaml`.

## Release APK
```bash
flutter build apk --release
```
APK output: `build/app/outputs/flutter-apk/app-release.apk`.

## iOS
The Flutter UI is shared, but creating/signing an iOS build requires macOS and Xcode. Apple's Screen Time APIs have separate entitlement and platform limitations.
