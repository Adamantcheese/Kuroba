# Changelog

> This changelog was started at v4.14.0. Earlier versions were not tracked here.

## v4.14.0 - Build System Migration

### Build System
- Upgraded Android Gradle Plugin from 7.2.2 to 8.2.2
- Upgraded Gradle wrapper to 8.5
- Upgraded Kotlin from 1.7.10 to 1.9.22
- Upgraded gradle-download-task from 4.1.1 to 5.6.0
- Updated compileSdk and targetSdk from 33 to 34
- Migrated `app/build.gradle` to AGP 8.x DSL (`namespace`, `buildFeatures`, `packaging`, etc.)
- Removed `package` attribute from AndroidManifest.xml (replaced by `namespace` in build.gradle)

### Code Changes
- Removed RenderScript blur implementation, replaced with downscale/upscale blur (RenderScript removed in AGP 8.x)
- Removed Android Beam (NFC) code from StartActivity and ThreadController (API removed in SDK 34)
- Converted `switch(R.id)` to `if/else` in ImageOptionsController (R.id fields are no longer compile-time constants in AGP 8.x)
- Made `onFling` first parameter nullable in MultiImageViewGestureDetector (SDK 34 API change)

### ProGuard / R8
- Added `-keepattributes Signature` to preserve generic type info
- Added keep rules for `com.google.gson.reflect.TypeToken` to prevent R8 from stripping generic signatures (fixes runtime crash in FilterWatchManager)
- Set `android.nonTransitiveRClass=false` in gradle.properties for R class compatibility
