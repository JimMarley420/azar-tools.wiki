The host grants guest permissions individually and can pause control or revoke access. The Windows app and browser extension exchange session commands through the relay. Camera and microphone streams, scraped Azar chat, and conversation partners’ IP addresses and locations are outside the session protocol. The optional country control changes the host’s Azar country selection.

Keep invitations and resume credentials private. Private guest messages go to the host workspace. The host can choose local speech playback. Spotify tokens stay in the host browser page. If you operate the relay, your reverse proxy may record client connection metadata. See [Self-hosting](Self-hosting).

## Update trust

The Windows updater checks RSA-PSS signatures against its pinned public key. Signed metadata identifies the release and compatible installer, including size and SHA-256. Setup opens only after the downloaded file verifies. The signature covers update metadata. The project’s packaging pipeline does not Authenticode-sign installers or application binaries.

Windows DPAPI CurrentUser protects saved update history. The client rejects older observations and changes to an already observed installer for the same version and architecture. The stable minimum is shared across architectures. A previously saved minimum remains in effect offline. An unreadable protected policy can block joining a session until the issue is resolved. An account owner or attacker able to replace all saved state or the executable can defeat local rollback checks. The signing key cannot guarantee that every available update is safe or that the server presents the newest release.

[Update behavior](Updates) · [Technical contract](https://github.com/JimMarley420/azar-tools/blob/main/Installer/updates.md) · [Private vulnerability reporting](https://github.com/JimMarley420/azar-tools/blob/main/SECURITY.md)
