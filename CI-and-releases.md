CircleCI validates the affected components on PRs and runs full validation on `main`.

## Required checks

- `ci/circleci: validate-pr-title`
- `ci/circleci: validate-update-label`
- `ci/circleci: validate-applications`

Use Conventional Commit titles. Windows artifact changes require exactly one `update: optional`, `update: recommended` or `update: required` label. Non-Windows changes must not carry an update label. `release: prerelease` selects the test channel for eligible Windows changes.

## Release pipelines

Windows versions are allocated from merged PRs. Extension versions come from its manifest. Each Windows release bundles the current extension; standalone extension releases use `extension-v<version>` tags.

| Main pipeline parameter | Purpose |
| --- | --- |
| `full-validation: true` | All application checks |
| `build-installer: true` | Native installer and smoke test |
| `release-candidate: true` | Build a Windows candidate |
| `promote-prerelease: true` | Approve the newest signed preview without rebuilding |
| `renew-manifests: true` | Renew active signed manifests |

For promotion, check the candidate version in the approval job and test the exact installer before approving. The daily renewal schedule keeps signed manifests valid. Never reuse a released version for different bytes; revert and publish a higher version instead.

## Deployment

| Context | Credential |
| --- | --- |
| `azarremote-release` | `RELEASE_PUBLISH_TOKEN`, `UPDATE_SIGNING_KEY_B64` |
| `azarremote-deploy` | `RELAY_DEPLOY_TOKEN` |
| `azarremote-pages` | `GH_PAGES_TOKEN` |

Restrict contexts to this project and `pipeline.git.branch == "main" and not job.ssh.enabled`. Keep signing keys and write tokens out of PR jobs. Publication flags: `AZAR_RELEASES_ENABLED`, `AZAR_PUBLIC_RELEASES_ENABLED`, `AZAR_RELAY_DEPLOY_ENABLED`, `AZAR_WEBSITE_DEPLOY_ENABLED`.

Pages serves the generated `gh-pages` branch at `/`. CircleCI rebuilds the website from current releases after publication. See [release implementation notes](https://github.com/JimMarley420/azar-tools/blob/main/Installer/updates.md) for signing and recovery details.
