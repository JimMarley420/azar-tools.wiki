## Relay container

| Setting | Value |
| --- | --- |
| Docker build context | `server` |
| Dockerfile | `Dockerfile` within that context |
| Internal port | `4051` |
| Health check | `GET /healthz` |
| WebSocket path | `/v2` |
| Replicas | One |

The container defaults to `V2_MODE=production` and `V2_PORT=4051`. Production binds to the container network and disables local OBS. Development defaults to loopback. For the distributed unpacked browser extension, set `V2_ALLOWED_ORIGINS=chrome-extension://bkohdheeooefhmnfchndkfojinokmhjc`. Use a comma-separated list for additional extension origins. The fixed extension ID is public and is used for Origin filtering.

Terminate TLS at the reverse proxy and forward WebSocket upgrades. Set both clients to `wss://your-domain.example/v2`. The first-party default is `wss://relay-azar.jimmy-marley.space/v2`. Keep the container port private. Use edge limits or a private network for restricted deployments. Origin filtering alone does not authenticate clients. Sessions live in one process and are lost on replacement or restart. The relay needs no persistent volume.

## Coolify

Configure a Dockerfile deployment following `deploy/relay` and enable automatic deployment for that branch. With `AZAR_RELAY_DEPLOY_ENABLED=true`, CircleCI advances the branch only after validation and only when the configured relay inputs changed or the branch needs to be created. The `azarremote-deploy` context supplies `RELAY_DEPLOY_TOKEN`. See [CI and releases](CI-and-releases#what-changes-ship) for the exact path filter.

After rollout, verify `/healthz` and open a session through the public WSS endpoint from both clients. A Coolify rollback is temporary. For a durable correction, revert or fix the source through main so the regular workflow can advance `deploy/relay`.

## GitHub Pages

Configure Pages to serve the `gh-pages` branch from its root. With `AZAR_WEBSITE_DEPLOY_ENABLED=true`, `deploy-website` renders the English and French templates in `website/` into a generated tree and pushes it with `GH_PAGES_TOKEN` from `azarremote-pages`.

The site lists stable Windows and extension releases independently. The Windows selector shows available architectures, package sizes, version and matching SHA-256 links. The selector defaults to x64 when all three packages are available. Older x64-only stable releases show a single download. Prerelease artifacts are available from their GitHub release entries.

[Development](Development) · [Relay architecture and protocol](Relay-protocol) · [Deployment access](CI-and-releases#deployment-access)
