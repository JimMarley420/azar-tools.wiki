## Host: browser extension

1. Download `AzarRemote-Extension-<version>.zip` from [Releases](https://github.com/JimMarley420/azar-tools/releases).
2. Extract it into a permanent folder.
3. Open `chrome://extensions` (or `edge://extensions` in Edge).
4. Enable developer mode, choose **Load unpacked**, then select the extracted folder containing `manifest.json`.
5. Open [Azar](https://azarlive.com/), open the extension and select **Open session**.

Keep the session tab open while sharing controls. The extension is installed manually; it is not distributed through a browser store.

## Guest: Windows

Choose the Windows installer for your architecture from the [latest stable release](https://github.com/JimMarley420/azar-tools/releases/latest). The filename without an architecture suffix is the x64 package. Check the release assets for x86 or ARM64 availability. The setup includes the .NET runtime.

Run setup, open Azar Remote, and paste the invitation sent by the host. If you change architectures, uninstall the existing copy first. Your preferences are kept.

Next: [Sessions](Sessions).
