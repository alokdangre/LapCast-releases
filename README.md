# LapCast Releases

Official public downloads for the LapCast Windows agent and Android remote-control app.

## Latest release

Open the [latest release](https://github.com/alokdangre/LapCast-releases/releases/latest) and expand **Assets**:

- **Windows:** Download the `LapCast-Windows-…-Setup.exe` installer.
- **Android:** Download the `LapCast-Android-….apk` package.
- **Integrity:** Compare the downloaded file's SHA-256 hash with the digest shown next to the asset on GitHub. On Windows, use `Get-FileHash -Algorithm SHA256 .\your-downloaded-file`.

## First-time setup

1. Run the Windows installer and start the LapCast agent.
2. Install the Android APK. To update an existing Android installation, install over it rather than uninstalling first.
3. Connect both devices to the same Tailscale network, then pair in the Android app using the address and code shown by the Windows tray app.

If a Windows upgrade reports a file lock or fails to roll back, keep the backup noted by Setup and check the release notes before retrying.

This repository intentionally contains release binaries and release notes only. The application source is maintained separately in a private repository.
