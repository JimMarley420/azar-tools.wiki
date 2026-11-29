## Validation

[Setup configuration](https://github.com/JimMarley420/azar-tools/blob/main/.circleci/config.yml) runs `setup-validation` → `select-validation` and continues into [the job configuration](https://github.com/JimMarley420/azar-tools/blob/main/.circleci/continue.yml). It matches the exact PR revision and selects validation from the changed paths. Main, explicit full validation and uncertain PR scope run every lane. Pushes to `deploy/relay` and `gh-pages` are excluded.

| Job | Coverage |
| --- | --- |
| `validate-pr-title`, `validate-update-label` | Independent checks. An invalid label does not stop application jobs from running. |
| `validate-extension` | Syntax, behavior and deterministic package checks, including version checks against main and published releases. |
| `validate-server` | Dependency audit, relay tests, Linux container build and runtime smoke test. |
| `validate-windows` | Linux NuGet audit and WPF cross-build, .NET relay integration, and a private x64 ZIP artifact. |
| `validate-installer` | Windows packaging on installer runs or Windows PRs. The same job runs as `build-release-candidate` for a planned release. |
| `validate-website` | Template links, site tests and rendering from published release assets. |
| `validate-applications` | Release and policy tests after title validation and the selected lanes. Publication jobs also require the update-label check through their dependencies. |

Website-only changes run the site lane. Some shared documents also run site validation. Docs alone do not open the Windows release lane. The Windows worker shares SDK and Inno Setup installation across targets to avoid three worker startups. Build and package steps identify x64, x86 and ARM64 separately, followed by x64 and x86 execution and ARM64 incompatible-host validation.

## What changes ship

| Artifact | Trigger on validated `main` |
| --- | --- |
| Windows | Release inputs under `azarSkip.UI/` and `Installer/`, plus distribution license files. Documentation and smoke-only edits are excluded. `Installer/v2-version.txt` and `Installer/architectures.json` count. |
| Browser extension | The packaged files determine the bytes. Raise `extension/manifest.json`'s version when those bytes change. Validation rejects changed bytes at the same version and older versions. |
| Relay | When enabled, `deploy-relay` advances `deploy/relay` if absent or if the diff from that branch touches `server/v2/`, `server/package.json`, `server/package-lock.json`, `server/Dockerfile` or `server/.dockerignore`. The directory match includes its README. |
| Website | When enabled, `deploy-website` renders current stable downloads and history after applicable jobs, including publication or promotion. Any eligible main run can refresh it. Identical generated output is a no-op. |

### Windows versions, policies and channels

Conventional Commit PR titles set the Windows bump for release inputs. `feat:` is minor, other accepted titles are patch, and a breaking `!` or a `BREAKING CHANGE:` / `BREAKING-CHANGE:` line in the PR body is major. Each allocation uses the highest bump since the newest reserved version. Merges with no Windows release inputs allocate nothing, regardless of the title.

Each Windows PR needs one update label. The strongest eligible policy since the last stable release controls the candidate:

- `update: optional` permits skipping that stable version.
- `update: recommended` offers a 24-hour stable reminder.
- `update: required` sets the signed minimum supported version to the new version. Optional and recommended policies keep the previous minimum.

`release: prerelease` routes a Windows release to prerelease independently of its bump and policy. Routing uses the label at merge time. The first release and subsequent releases while a newer prerelease is pending also take this route. Preview policy does not raise the app’s saved stable minimum.

For example, from stable `3.4.0`, a recommended feature routed to prerelease allocates `3.5.0`. A subsequent optional fix before promotion produces `3.5.1` as a prerelease. The old feature still contributes its recommended policy, while the fix determines the patch bump. A required breaking change from `3.5.1` allocates `4.0.0` with a minimum of `4.0.0`. If no prerelease is pending and no routing label applies, it can publish directly to stable.

## Publication

With `AZAR_RELEASES_ENABLED=true`, validated main runs plan automatically when they have new Windows inputs. This is the Windows publication path:

```mermaid
flowchart LR
    V[Validation and update label] --> P[plan-release-candidate]
    V --> E[publish-extension]
    P --> B[build-release-candidate]
    B --> C[verify-release-candidate]
    C --> R[publish-private-release]
    E --> R
    R --> S[deploy-website when enabled]
```

1. The planner verifies the stable signed ledger and allocated tags, then calculates the version and source commit for the current main pipeline.
2. The Windows worker packages all three self-contained installers, generates checksum files and validates the native binaries. Its per-architecture receipts bind the installer name, version, size, digest, source, plan, CircleCI workflow and job, signing public-key fingerprint and smoke result.
3. `verify-release-candidate` checks the receipts and actual workspace files against the plan. The publisher repeats verification before signing and uses those same installer bytes.
4. The publisher signs a preview manifest for every architecture and also signs stable manifests for a stable release. It puts the installers, checksums, manifests and canonical extension ZIP and checksum into a GitHub draft under one `v<version>` tag. The publisher verifies the complete uploaded asset set and rechecks the source and tag before publishing.
5. Pages refreshes from published stable releases. A pending preview leaves the stable Windows download selection on the previous stable release.

`publish-extension` publishes the deterministic ZIP and checksum under its own `extension-v<version>` tag. A repeated run for an already published version verifies the bytes and exits. Windows publication requires the canonical standalone ZIP and checksum and verifies that the bundled copies match. A Windows-only change can bundle the same browser release. Existing tags and signed installer identities stay reserved, and same-version extension replacements are rejected.

### Pipeline parameters

| Boolean input | Effect |
| --- | --- |
| `full-validation: true` | Run all application and website validation lanes. |
| `build-installer: true` | Run the `installer-preview` workflow for test packages and smoke tests, without creating a release candidate. The test version is raised above the stable baseline when necessary. |
| `release-candidate: true` | On main, plan, build and verify a Windows candidate when there are new Windows release inputs. |
| `publish-release: true` | Use with `release-candidate: true` to publish on the planned route. |
| `publish-prerelease: true` | Use with `release-candidate: true` for publication restricted to a prerelease plan. |
| `promote-prerelease: true` | On main, select and hold the newest signed prerelease for approval. |
| `renew-manifests: true` | On main with automatic releases enabled, run only the `manifest-renewal` workflow. |

## Prerelease acceptance and promotion

1. Download the exact candidate files and record the version, source commit and SHA-256 for every installer. For x64 and x86, review the clean-worker tests for install, process architecture, WPF startup, preferences, reinstall, conflicts and uninstall. x64 includes a verified earlier stable setup if available. x86 runs under WOW64 and tests upgrade when an earlier x86 release is available.
2. On the x64 worker, ARM64 checks cover the native binary headers, runtime and package integrity, plus setup rejection on an incompatible host. Run the full smoke test on genuine ARM64 Windows before approving. On each installed architecture verify an interactive update with the correct version and installer, cancellation and preference retention. Include compatibility with an existing x64 installation and an architecture change through uninstall and reinstall. Check the browser extension and stable/download links in both site languages when the stable release changes.
3. Trigger a main pipeline with `promote-prerelease: true`. Setup selects the newest allocated Windows release only if it is a prerelease, verifies the signed preview manifests and freezes the version and a deterministic commitment over the architecture-to-digest mapping. A historical x64-only release uses its single digest.
4. Compare `approve-promotion-v<version>` with the tested candidate and approve that job in CircleCI. If a newer prerelease appears, the old approval fails. Test the new candidate and start a new approval.
5. `promote-private-release` checks the approval, signed source and release identity, downloads and hashes the existing installers and generates the stable manifests. The installer bytes stay the same. If interrupted, the job can re-verify matching stable manifests or remove an empty failed-upload entry before resuming. GitHub marks the release stable only after the full asset set is verified.

## Manifest renewal

Signatures carry a three-day expiration. `renew-update-manifests` renews the newest stable release's stable manifests and, if a newer prerelease exists, its preview manifests. It checks every available architecture and renews entries with 48 hours or less remaining. The source, version, binary hash, size and update policy stay the same.

In CircleCI **Project Settings → Triggers**, add or verify a daily schedule on `main` with the Boolean parameter `renew-manifests: true`. Use an actor authorized for the release context. The schedule uses UTC. [CircleCI schedule triggers](https://circleci.com/docs/guides/orchestrate/scheduled-pipelines/)

Renewal uploads and verifies a staged manifest, renames the old manifest to a backup, installs the replacement and removes the backup. There can be a brief gap at the canonical URL. If a job fails, inspect its logs, release assets, signing configuration, expiry and schedule attribution. Rerun the renewal under the same context so it can resume a verified swap. Follow the [recovery procedure](#release-recovery) if the assets differ unexpectedly.

## Release recovery

- **Broken release.** Stop serving the faulty release if necessary and retain its tag, checksums and evidence. Fix or revert on main and publish a higher version. Withdrawing a release does not invalidate copies that a client already downloaded with still-valid metadata.
- **Interrupted draft upload.** The next serialized publication can remove a verified CI-owned draft if it is unchanged, untagged and contains only expected or empty failed-upload entries. Inspect the release job before retrying. Edited, tagged or contradictory drafts require manual reconciliation.
- **Interrupted promotion or renewal.** Keep installers and tags. Retry against the same approved candidate or renewal target. Inspect any assets the job cannot verify before making changes. If the target was superseded, test and approve the newer candidate.
- **Extension same-version mismatch.** Keep the installed or published ZIP under its existing version. Bump the extension manifest and package the correction as a new version.

## Deployment access

| Context | Variables |
| --- | --- |
| `azarremote-release` | `RELEASE_PUBLISH_TOKEN`, `UPDATE_SIGNING_KEY_B64`. Public GitHub publication additionally requires `AZAR_PUBLIC_RELEASES_ENABLED=true`. |
| `azarremote-deploy` | `RELAY_DEPLOY_TOKEN` |
| `azarremote-pages` | `GH_PAGES_TOKEN` |

Limit these contexts to this project and `pipeline.git.branch == "main" and not job.ssh.enabled`. Each write token needs repository-scoped Contents write access. Configure `V2UpdatePublicKey` as a project variable for Windows builds and ledger verification. The read-only `PR_METADATA_TOKEN` needs Contents and Pull requests read access for protected ledger reads and private PR metadata. Windows and extension publication, promotion, renewal, and Pages share the `private-release` serial group. Relay deployment has its own `relay-deploy` group.

See [Self-hosting](Self-hosting) for Coolify, GitHub Pages, and their enable flags. See [the update format](https://github.com/JimMarley420/azar-tools/blob/main/Installer/updates.md) for the signing and persistence contract.
