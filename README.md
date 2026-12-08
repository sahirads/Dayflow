# Dayflow

Persian-only (RTL, Jalali calendar, Persian digits, 24h, week starts Saturday) personal planner.
Kotlin, Compose Material 3, MVVM, Room, DataStore, AlarmManager, WorkManager, Hilt. minSdk 26, targetSdk 35.

## Build
See `release/README.txt`. Short version: open in Android Studio and build, or `./gradlew assembleRelease`
(needs an Android SDK), or push to GitHub and use the included Actions workflow.

## Layout
- `core/` Jalali calendar, Persian formatting, week helpers, all UI strings (`Fa.kt`)
- `domain/` models, schedule expansion, overlap checks, reminder planning, stats, default schedule (pure Kotlin, unit-tested)
- `data/` Room, DataStore, repositories, backup/restore
- `alarm/` notifications, exact/inexact alarm scheduling, boot/time-change receivers, WorkManager safety net
- `ui/` Compose screens: home, schedule, detail, edit, progress, settings, navigation

## Status
The pure-Kotlin logic has 31 passing unit tests. The Android/Compose code has not been compiled
(no Android SDK was available), so expect to fix a few compile errors on the first build.
