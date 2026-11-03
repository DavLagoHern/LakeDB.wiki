# Installation

![LakeDB home screen](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/home.png)

Download the latest build from the official [Releases](https://github.com/DavLagoHern/LakeDB/releases) page. Every package has a matching `.sha256` checksum.

Check [Compatibility](Compatibility) for supported operating systems, architectures and PostgreSQL/MySQL/MariaDB server lines.

## macOS Apple Silicon

Download the `mac-arm64` DMG or ZIP. Open the DMG, or extract the ZIP, and move
`LakeDB.app` to Applications. macOS packages are signed with LakeDB's Apple
Developer ID and notarized by Apple. Gatekeeper can therefore verify the
publisher and the notarization ticket on first launch.

Only open a package downloaded from the official release whose SHA-256
matches.

## Windows x64

Download `win-x64-setup.exe` for a normal installation, or
`win-x64-portable.exe` to run LakeDB without installing it. The Windows release
does not yet have a trusted Windows code-signing certificate. If Microsoft
Defender SmartScreen appears, verify that the file and SHA-256 came from the
official release, select **More info**, then **Run anyway**.

## Linux x64

Use the `.deb` package on Debian/Ubuntu-based systems, or the AppImage on other distributions:

```bash
chmod +x LakeDB-*-linux-x86_64.AppImage
./LakeDB-*-linux-x86_64.AppImage
```

## Updating

LakeDB checks public GitHub release metadata at startup by default and shows a notice when a newer compatible version exists. You can also use **Help → Check for updates…** or disable automatic checks under Preferences.

LakeDB never installs an update without an explicit action. From the update notice you can open the release or download the package for the current platform with progress and SHA-256 verification. On Windows, **Open installer** launches the normal verified NSIS setup and leaves LakeDB running; complete setup and then restart the app. From Beta 6.2 onward, macOS verifies the signed ZIP and replaces and restarts the installed app in place; Beta 6.1 and earlier require one final manual installation of Beta 6.2. Linux launches the verified AppImage. Windows users upgrading from 0.11.0 or 0.11.1 should use **View release** and run the 0.11.2 installer manually once. See [Updates, Recovery and Restores](Updates-Recovery-and-Restores) for the complete flow.

Local data is stored outside the package, migrations create a safety snapshot and session data is preserved, but keeping an independent configuration backup before a major update is still recommended.
