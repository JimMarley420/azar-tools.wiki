## Requirements

Windows, .NET 10 SDK, Node.js 22, Python 3 and a compatible browser. Inno Setup 6.7.4 is needed for installer builds.

```powershell
git clone https://github.com/JimMarley420/azar-tools.git
cd azar-tools
npm ci --prefix server
node tools/package-extension.cjs
$env:V2_ALLOWED_ORIGINS = "chrome-extension://bkohdheeooefhmnfchndkfojinokmhjc"
npm start --prefix server
```

Load `dist/extension-v2` as an unpacked extension. In another terminal:

```powershell
dotnet run --project .\azarSkip.UI\azarSkip.UI\azarSkip.UI.csproj
```

Set both clients' advanced server address to `ws://127.0.0.1:4051/v2` before pairing. Use a fresh output folder for extension packaging.

## Build and test

```powershell
dotnet build .\azarSkip.UI\azarSkip.UI.slnx -c Release
.\Installer\build-v2.ps1
node tools/check-extension.cjs
npm test --prefix server
node --test tools/release-promotion.test.cjs
node --test tools/auto-labeler/worker.test.mjs
python -m unittest discover -s .circleci -p 'test_*.py'
dotnet run --project tests/GuestSession.Integration -c Release -- server/v2/server.cjs
```

Installer output: `dist/windows-v2`. Local builds do not publish or sign update metadata. Keep generated files out of Git.

## Layout

| Path | Component |
| --- | --- |
| `azarSkip.UI/` | WPF client |
| `extension/` | Manifest V3 extension |
| `server/v2/` | Node.js relay |
| `Installer/` | Installer and smoke tests |
| `website/` | Bilingual static site |
| `.circleci/` | CI and deployment |
