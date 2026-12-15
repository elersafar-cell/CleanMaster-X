# CleanMaster X

Cyberpunk-style Android utility (first MVP).

## Included
- Device storage overview (system data/free space).
- Scan and clear only CleanMaster X's own cache.
- Installed-app list with system/user app labels.
- Android confirmation flow for uninstalling user-installed apps.
- App details page for system apps; no silent removal or disabling.

## Platform limitations
Android does not allow an ordinary app to silently clear other apps' private caches or uninstall protected system apps.
CleanMaster X only clears its own cache. For other apps it opens Android's own settings/uninstall confirmation UI.

## Build
Uses Android Gradle Plugin 8.7.3, Kotlin 2.0.21, Java 17, compileSdk 35.
Run `gradle assembleDebug` from this directory with Android SDK installed.
