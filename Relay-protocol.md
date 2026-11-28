WebSocket endpoint: `/v2`. Requests are JSON with a caller-generated string `id` and `type`. Replies carry the same ID and `result` or `error`; unsolicited events have no ID.

| Request | Authority |
| --- | --- |
| `create`, `join`, `resume` | Unjoined connection (valid token for join/resume) |
| `invite`, `permissions`, `pause`, `revoke` | Host |
| `snapshot`, `leave` | Member |
| `command` | Guest with granted capability |
| `spotify_ready`, `spotify_decide` | Host |
| `overlay_create`, `overlay_stop`, `overlay_cue` | Host, local overlay only |

Capabilities: `next`, `start`, `stop`, `message`, `spotify_request`. Guests join without capabilities. Membership and role are derived from the connection, not caller-provided session IDs. Events include `session`, `command`, `revoked`, and `session_closed`.

| Limit | Default |
| --- | --- |
| Session lifetime | 4 hours |
| Invitation lifetime | 5 minutes |
| Resume window | 60 seconds |
| Sessions / connections | 64 / 128 |
| Guests / invitations per session | 8 / 8 |
| Message size | 8 KiB |
| Requests per connection | 40/s |
| Ping and pong frames combined | 10/s |
| Admission deadline | 15 seconds |

A command reply acknowledges delivery was queued, not execution. Do not replay commands on reconnect. Keep resume tokens and invitations out of logs and URLs. For request fields and implementation details, see [relay source documentation](https://github.com/JimMarley420/azar-tools/blob/main/server/v2/README.md).
