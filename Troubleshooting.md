## Sessions

| Problem | What to check |
| --- | --- |
| Extension does not load | Select the extracted folder containing `manifest.json`. |
| Invitation rejected | Ask the host to create a new invitation. One invitation admits one guest and expires after five minutes. |
| Controls disabled | Check the host’s per-guest permissions, pause state and connection. Keep the selected Azar tab open. |
| Connection lost | Keep both clients open during a short interruption. Recreate the session if it ends. |
| Custom relay unreachable | Check that both clients use the same address including `/v2`, and that the proxy forwards WebSocket upgrades. [Hosted relay health](https://relay-azar.jimmy-marley.space/healthz) |
| Spotify unavailable | Verify account eligibility, redirect URI and host authorization. [Integrations](Integrations#spotify) |

## Updates and setup

| Problem | What to check |
| --- | --- |
| Download failed or was rejected | Check the clock, connection and GitHub access. Retry the update check. For a manual download, compare the matching SHA-256 before running setup. |
| Setup reports an architecture conflict | [Check your system type](Installation#guest-on-windows). To switch architectures, uninstall the installed copy before running the new setup. |
| Setup fails or Windows refuses to open the file | Confirm the architecture and checksum, then launch the verified official installer manually and record the error. The setup wizard can be run with Inno Setup's `/LOG` switch to record diagnostics. |
| Azar Remote will not start or a required update blocks joining | Get a current verified installer for the installed architecture and run it manually. Keep preferences and protected update history in place. Use a corrected higher-version release when the broken build has already been installed. |

[Checksums and updates](Updates) · [Installer log switches](https://jrsoftware.org/inno-setup/documentation/topic_setupcmdline.htm)

If the problem persists, [open an issue](https://github.com/JimMarley420/azar-tools/issues) with the client version, installer architecture, Windows build or browser version, and redacted error details. Send vulnerability reports through the [private reporting procedure](https://github.com/JimMarley420/azar-tools/blob/main/SECURITY.md).
