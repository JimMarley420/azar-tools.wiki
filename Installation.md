## Host in Chrome or Edge

1. Download the browser extension ZIP from the [download page](https://jimmarley420.github.io/azar-tools/#downloads).
2. Extract it into a permanent folder. Open `chrome://extensions` or `edge://extensions`, enable developer mode and use **Load unpacked** to select the folder containing `manifest.json`.
3. Open [Azar](https://azarlive.com/), open the extension and choose **Open session**. Keep the host workspace and the selected Azar tab open.

The extension package works independently of the guest's Windows architecture.

## Guest on Windows

Find **System type** under **Settings → System → About**. Choose the matching package on the [download page](https://jimmarley420.github.io/azar-tools/#downloads). Preview builds are available in the [GitHub release assets](https://github.com/JimMarley420/azar-tools/releases).

| Windows system type | .NET runtime | Installer |
| --- | --- | --- |
| 64-bit Intel or AMD | `win-x64` | `AzarRemote-<version>-Setup.exe` |
| 32-bit Windows | `win-x86` | `AzarRemote-<version>-Setup_x86.exe` |
| ARM64 Windows | `win-arm64` | `AzarRemote-<version>-Setup_arm64.exe` |

Setup requires Windows build 17763 or later. Use a Windows version and edition supported by [.NET 10](https://learn.microsoft.com/en-us/dotnet/core/install/windows#supported-versions). Windows 11 is [64-bit only](https://support.microsoft.com/en-gb/windows/experience/compatibility/32-bit-and-64-bit-windows-frequently-asked-questions). An x86 app can run under WOW64 on x64 Windows and under emulation on ARM64. Windows 11 on ARM also emulates x64 apps. Windows 10 on ARM emulates x86 only. Prefer the native package for your system. [Microsoft’s emulation guide](https://learn.microsoft.com/en-us/windows/arm/apps-on-arm-x86-emulation)

Each package includes the .NET runtime. The site shows the architectures available in the current stable release. Some earlier releases contain only x64.

Run setup, open Azar Remote and paste the host's invitation. Existing x64 installations upgrade in place. To switch architectures, uninstall the installed copy from **Installed apps**, then run the other installer. The Windows user’s preferences and protected update history are retained.

[Sessions](Sessions) · [Updates](Updates) · [Français](Installation-FR)
