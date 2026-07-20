# Installation

![LakeDB home screen](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/home.png)

Download the latest build from the official [Releases](https://github.com/DavLagoHern/LakeDB/releases) page. Every package has a matching `.sha256` checksum.

## macOS Apple Silicon

Download the `mac-arm64` DMG or ZIP. Open the DMG, or extract the ZIP and move `LakeDB.app` to Applications. The 0.7 beta is intentionally unsigned and may require Finder → right-click LakeDB → **Open**.

## Windows x64

Download `win-x64-setup.exe` for a normal installation, or `win-x64-portable.exe` to run LakeDB without installing it. Windows SmartScreen may warn about the unsigned beta; verify that the file came from this repository before continuing.

## Linux x64

Use the `.deb` package on Debian/Ubuntu-based systems, or the AppImage on other distributions:

```bash
chmod +x LakeDB-*-linux-x64.AppImage
./LakeDB-*-linux-x64.AppImage
```

## Updating

LakeDB checks public GitHub release metadata at startup by default and shows a notice when a newer compatible version exists. You can also use **Help → Check for updates…** or disable automatic checks under Preferences.

LakeDB does not silently replace itself. Open the release from the notice, close LakeDB, then replace or reinstall the application. Local data is stored outside the package, migrations create a safety snapshot and session data is preserved, but keeping an independent configuration backup before a major update is still recommended.
