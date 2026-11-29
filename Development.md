## Local session

Use Windows with the .NET 10 SDK for WPF development, Node.js 22 and npm for the extension and relay, and Python 3 for release and site checks. The Windows CI worker uses PowerShell and Inno Setup 6.7.4. [Microsoft .NET installation](https://learn.microsoft.com/en-us/dotnet/core/install/windows) · [Inno Setup 6.7.4](https://github.com/jrsoftware/issrc/releases/tag/is-6_7_4)

From the repository root:

```powershell
npm ci --prefix server
node tools/package-extension.cjs
$env:V2_ALLOWED_ORIGINS = "chrome-extension://bkohdheeooefhmnfchndkfojinokmhjc"
npm start --prefix server
```

Load `dist/extension-v2` as an unpacked extension. Use a fresh output directory when repackaging. In another terminal:

```powershell
dotnet build .\azarSkip.UI\azarSkip.UI.slnx -c Release
dotnet run --project .\azarSkip.UI\azarSkip.UI\azarSkip.UI.csproj
```

Before pairing, set the host workspace’s advanced server address and the guest’s **Settings → Advanced → Custom server** to `ws://127.0.0.1:4051/v2`. See [Self-hosting](Self-hosting) for production configuration.

## Windows installers

```powershell
.\Installer\build-v2.ps1 -Architecture x64
.\Installer\build-v2.ps1 -Architecture x86
.\Installer\build-v2.ps1 -Architecture arm64
.\Installer\build-v2.ps1 -Architecture all -OutputDir dist/windows-all
```

| Target | Default output | Installer |
| --- | --- | --- |
| x64 | `dist/windows-v2` | `AzarRemote-<version>-Setup.exe` |
| x86 | `dist/windows-v2_x86` | `AzarRemote-<version>-Setup_x86.exe` |
| ARM64 | `dist/windows-v2_arm64` | `AzarRemote-<version>-Setup_arm64.exe` |
| `all` | `dist/windows-v2/{x64,x86,arm64}` | One package per architecture subdirectory |

Omitting `-Architecture` builds x64. Each output includes `publish/`, the installer and its `.exe.sha256` file. Output directories must be new. `-Version` overrides the local default from `Installer/v2-version.txt` with a numeric Windows version. Use `-Iscc` to pass a full compiler path when Inno Setup is installed outside its default directories. CircleCI supplies the allocated release version. Local builds produce no signed update manifests. Build one target at a time in a checkout, or let `all` build them sequentially. If you invoke the script with Windows PowerShell 5.1’s `-File` option, pass `-OutputDir` and `-Version` explicitly.

[`Installer/architectures.json`](https://github.com/JimMarley420/azar-tools/blob/main/Installer/architectures.json) defines the runtime IDs, build targets, suffixes, expected PE machine codes and Inno Setup restrictions. [Inno Setup architecture identifiers](https://jrsoftware.org/inno-setup/documentation/topic_archidentifiers.htm)

## Test commands

After installing the relay dependencies, run from the repository root:

```powershell
node tools/check-extension.cjs
node --test tools/release-promotion.test.cjs tools/auto-labeler/worker.test.mjs
python -m unittest discover -s .circleci -p 'test_*.py'
dotnet run --project tests/GuestSession.Integration -c Release -- server/v2/server.cjs
python .circleci/check_website.py
```

CI runs `npm test --prefix server` on Linux. If your shell and Node version pass the relay test glob literally, use the same files explicitly in PowerShell:

```powershell
$tests = @(Get-ChildItem server/tests -Filter '*.test.cjs' | Select-Object -ExpandProperty FullName)
node --test @tests
```

Unit tests exercise protocol and policy rules, installer signing and site generation. Integration tests use real WebSocket clients and run the .NET guest transport against a local Node relay, including a forced disconnect. They leave WPF rendering, installed setup behavior and the extension in a real browser to smoke or manual tests.

Use a clean Windows test account for installer tests. After building x64 with the default version:

```powershell
.\Installer\smoke-v2.ps1 -Architecture x64 -OutputDir dist/windows-v2
```

Use the matching `-Architecture`, `-OutputDir`, and `-Version` for other builds. Pass a verified older installer of the same architecture with `-PreviousSetup` for upgrade coverage, or another installer compatible with the test OS with `-ConflictSetup` for the architecture conflict check. See the [prerelease device checklist](CI-and-releases#prerelease-acceptance-and-promotion).

## Source layout

| Path | Component |
| --- | --- |
| `azarSkip.UI/` | C# WPF guest and authenticated updater |
| `extension/` | Manifest V3 extension and host workspace |
| `server/v2/` | Node.js WebSocket relay and local OBS endpoint |
| `Installer/` | Packaging and installer smoke tests |
| `website/` | English and French Pages templates |
| `.circleci/` | Validation, publication, deployment and renewal |
