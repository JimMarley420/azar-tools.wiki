The relay is a single-process Node.js WebSocket service. Sessions are in memory; restarting the container ends them.

## Container settings

| Setting | Value |
| --- | --- |
| Build context | `server` |
| Dockerfile | `Dockerfile` |
| Internal port | `4051` |
| Health endpoint | `/healthz` |
| WebSocket path | `/v2` |
| Replicas | 1 |

Set `V2_ALLOWED_ORIGINS` to `chrome-extension://bkohdheeooefhmnfchndkfojinokmhjc` for the distributed unpacked extension. Additional origins are comma-separated. Do not use a wildcard.

Terminate TLS at the reverse proxy, enable WebSocket upgrades and configure both clients with `wss://your-domain.example/v2`. Do not expose the internal container port directly. Use edge connection/rate limits and monitor resource consumption; origin filtering is not authentication. The production image disables the local OBS endpoint.

## Coolify

The project's deployment follows `deploy/relay`, not `main`. CircleCI advances the deployment branch after validation when relay build inputs change. Enable automatic deployment for that branch. For a permanent rollback, revert the affected change through `main`.

[Protocol reference](Relay-protocol) · [Source and build instructions](Development)
