The Chromium extension hosts the session and controls the selected Azar tab. The WPF application is the guest client. A single Node.js relay connects them over `/v2`. It keeps invitations, permissions, connection state and integration readiness in memory. The relay dispatches authorized commands to the host workspace, which performs the action in the browser.

Clients send JSON requests with a caller-generated string `id` and `type`. Replies carry that ID and a `result` or `error` type. Unsolicited events omit the request ID.

| Request | Authority |
| --- | --- |
| `create`, `join`, `resume` | Unjoined connection with a valid token for join or resume |
| `invite`, `permissions`, `pause`, `revoke` | Host |
| `snapshot`, `leave` | Member |
| `command` | Guest with the granted capability |
| `spotify_ready`, `spotify_decide` | Host |
| `overlay_create`, `overlay_stop`, `overlay_cue` | Host with the local overlay |

Capabilities are `next`, `start`, `stop`, `country`, `message` and `spotify_request`. Guests start with no capabilities. The relay derives the session and role from the connection. Events include `session`, `command`, `revoked` and `session_closed`. A successful command reply acknowledges acceptance by the relay. Clients do not replay commands after reconnecting.

| Limit | Default |
| --- | --- |
| Session lifetime | 4 hours |
| Single-use invitation lifetime | 5 minutes |
| Resume window | Up to 60 seconds |
| Sessions / connections | 64 / 128 |
| Guests / invitations per session | 8 / 8 |
| Message size | 8 KiB |
| Application requests per connection | 40/s |
| Ping and pong frames combined | 10/s |
| Admission deadline | 15 seconds |
| New session creation | Relay-wide burst of 8, with one token restored every 2 seconds |

Keep invitations and resume credentials out of URLs and logs. The [source reference](https://github.com/JimMarley420/azar-tools/blob/main/server/v2/README.md) contains request fields, limits and integration details. See [Self-hosting](Self-hosting) for deployment settings.
