# GROWWISE Android — Version 0.2.0

A native Android starter app built with Kotlin and Jetpack Compose. This is a new Android project (not a web wrapper).

## Included in v0.2

- Native Android UI with four tabs: Home, Goals, Focus, and Pet
- Five original cute 3D-style companion illustrations: Mochi the dragon, Pip the fox, Bubbles the axolotl, Miso the kitten, and Bao the panda
- Gentle floating/bobbing pet animation
- Companion selection
- Five growth stages tied to earned XP
- Daily goal checklist and add-goal dialog
- XP and coin rewards for completing goals
- 25-minute focus timer; completed sessions award XP and coins
- Local persistence using Android SharedPreferences (goals, selected pet, XP, coins, and focus sessions)
- Offline-first; no account or network permission required

## Build the APK

1. Install **Android Studio** on a computer.
2. Open this `GROWWISE-Android` folder in Android Studio (`File → Open`).
3. Allow Gradle to sync. Use JDK 17 (Android Studio's embedded JDK is suitable).
4. Install Android SDK Platform 35 if Android Studio asks for it.
5. Connect an Android phone with USB debugging enabled, or create an emulator.
6. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
7. Android Studio will show the APK location, normally `app/build/outputs/apk/debug/app-debug.apk`.

## Requirements

- Android Studio with Android Gradle Plugin 8.7.3 support
- JDK 17
- Android SDK 35
- Minimum Android version: Android 8.0 (API 26)

## Project structure

- `app/src/main/java/com/growwise/app/MainActivity.kt` — app screens and app logic
- `app/src/main/res/drawable/` — companion art assets
- `app/src/main/AndroidManifest.xml` — Android app entry point
- `app/build.gradle.kts` — app dependencies and Android configuration

## Current prototype limitations

This is a functional v0.2 starter, not a Play Store-ready release. It has no cloud sync, sign-in, push notifications, social features, store purchases, sound, or full 3D skeletal animation. The companions use illustrated 3D-style artwork with a lightweight floating animation. Data is stored on the device and can be lost if app data is cleared or the app is uninstalled.

## Next recommended milestones

- v0.3: edit/delete goals, recurring habits, reminders, calendar and streak logic based on local dates
- v0.4: pet feeding, habitat, accessories, richer evolution animations and accessibility polish
- v0.5: Room database, backup/export and optional account/cloud sync
- v1.0: privacy policy, testing, crash reporting, release signing and Play Store preparation
