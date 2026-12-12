# Proof-of-life check (Android, Kotlin)

Confirms a pensioner is alive and present for a periodic review. Built for Android in Kotlin.

The recipient does a short liveness capture, and a pass refreshes the payment schedule.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Getting started

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Gotchas

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

## See also

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Rough edges are mine; let me know and I'll patch them.
