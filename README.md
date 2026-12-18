# BaoHome for Portal — releases

Downloads only. Every release here is built and published automatically;
nothing else goes in this repo.

## Install on a Portal

1. On the Portal, turn on ADB (developer mode / USB debugging).
2. Download **`BaoHome-Portal-X.Y.Z.zip`** from the
   [latest release](../../releases/latest) and unzip it.
3. Plug the Portal into your computer with a USB cable and run, from the
   unzipped folder:
   - **Windows:** double-click `install.bat`
   - **Mac / Linux:** `./install.sh` in a terminal (or `bash install.sh`)
4. On the Portal, allow USB debugging for this computer (*Always allow*).

The installer sets the app up as the Portal's home screen and grants what
it needs. If `adb` isn't installed, it downloads Google's platform-tools by
itself. Unplug when it says *Done*; the Portal finds Home Assistant on your
network and you sign in with your Home Assistant account.

## Updates

Nothing to do. Installed Portals check this repo every few hours and
download new releases on their own. Install with one tap on the
*Update* pill, or from Home Assistant's `update` entity for the Portal.

## Files in each release

| File | What it's for |
| --- | --- |
| `BaoHome-Portal-X.Y.Z.zip` | First-time installer: APK + `install.sh` / `install.bat` + README |
| `baohome-portal-X.Y.Z.apk` | The app itself (what Portals download to update) |
| `baohome-portal.apk` | Same APK, at a link that always means the newest |
| `version.json` | What Portals check for updates |
