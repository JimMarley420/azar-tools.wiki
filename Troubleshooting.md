| Problem | What to check |
| --- | --- |
| Extension does not load | Select the extracted folder containing `manifest.json`, not the ZIP. |
| Invitation rejected | Request a fresh invitation; expired or used tokens cannot be redeemed again. |
| Controls disabled | Check host permissions, pause state and connection. |
| Connection lost | Keep the workspace open for automatic reconnection; create a new session if it expires. |
| Custom relay unreachable | Both clients must use the same server address, including `/v2`. |
| Spotify unavailable | Check account eligibility, redirect URI and authorization. |
| Update rejected | Use the official release; check your system clock and avoid altered installers. |

The hosted relay health endpoint is [here](https://relay-azar.jimmy-marley.space/healthz).

If the problem persists, [open an issue](https://github.com/JimMarley420/azar-tools/issues) with the client versions, OS/browser, steps to reproduce and redacted error details. Never include invitations or credentials.
