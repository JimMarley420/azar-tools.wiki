## Windows

Azar Remote checks the stable channel at startup. Select **About → Check for updates** to check manually. The confirmation shows the version, release notes and update policy. If you confirm, the application shows download progress in **About**, verifies the installer, opens the normal setup wizard and closes. Follow the wizard and reopen Azar Remote when setup finishes. You can cancel the download before setup starts.

The app chooses the installer matching its running process. An x86 app on x64 Windows receives x86 updates, and an x64 app emulated on ARM64 receives x64 updates. If the matching files are missing, invalid or expired, the app reports the problem and waits for a verifiable update. It never substitutes a different architecture.

| Stable update | Your options |
| --- | --- |
| Optional | Install, defer or skip this version. Skipping suppresses the startup prompt for that version. |
| Recommended | Install or ask to be reminded after 24 hours. A manual check is still available. |
| Required | A saved stable minimum above your installed version blocks joining sessions until you update. |

Opt in to preview builds in **About** before a manual check. That check includes the newest prerelease if it is newer than the current stable release. Startup checks remain stable. Returning to the stable channel leaves a newer installed preview in place. Preview metadata cannot raise the stable minimum on your device.

For a manual installation, choose the [correct installer](Installation#guest-on-windows) and compare its SHA-256 with the accompanying `.sha256` file:

```powershell
Get-FileHash -LiteralPath 'C:\Downloads\AzarRemote-VERSION-Setup_x86.exe' -Algorithm SHA256
```

Replace the path with the downloaded file. Checksum comparison detects changed bytes. In-app updates also verify signed metadata with the pinned key. See [update trust](Privacy-and-security#update-trust).

## Browser extension

When an update is announced, end the session, back up the unpacked extension folder and extract the new [standalone extension ZIP](https://jimmarley420.github.io/azar-tools/#downloads) over the same folder. Reload the extension in `chrome://extensions` or `edge://extensions`. Keeping the same folder preserves the installed entry and its settings.

[Installation](Installation) · [Troubleshooting](Troubleshooting) · [Français](Mises-a-jour-FR)
