## Windows

The app checks for stable updates at startup. You can also check manually in **About**. When an update is available, confirm the download; the app verifies signed metadata and the installer before opening setup.

Preview builds are opt-in. Switching back to stable does not downgrade a newer preview.

## Browser extension

1. End the current session.
2. Download the latest extension ZIP from [Releases](https://github.com/JimMarley420/azar-tools/releases).
3. Back up the installed folder and replace its files with the new package.
4. Reload the existing extension from the browser's extension page.

Do not uninstall the extension just to update it.

## Checksums

Compare the downloaded file against its `.sha256` asset if needed:

```powershell
Get-FileHash .\AzarRemote-<version>-Setup.exe -Algorithm SHA256
```

Checksums detect changed bytes; Windows update authentication uses the pinned signing key.
