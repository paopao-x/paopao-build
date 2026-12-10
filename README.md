# paopao-build

Public build-orchestration repository. It contains workflows only; private
source repositories are checked out at build time with a read-only token.

## Cache smoke

Run the `cache-smoke` workflow twice from the Actions tab:

1. The first run writes `.cache-probe/hits.txt` and saves the cache after the job.
2. The second run restores the cache and reports `cache-hit=true`.

GitHub-hosted runners are ephemeral: the disk is fresh for every job. Caching
works through the Actions cache service (`actions/cache`), not by keeping the
previous runner filesystem.

## Release builds

All product releases are built here so every job shares one Actions cache
namespace (Cargo, Flutter/pub and Gradle):

- `release-device.yml` → `paopao-x/app-release-device`
- `release-video.yml` → `paopao-x/app-release-video`
- `release-proxy.yml` → `paopao-x/app-release-proxy`

Every job runs on GitHub-hosted runners. Linux builds that need WPE WebKit
2.52+ run in a `debian:sid` container on `ubuntu-latest`; no self-hosted runner
is required.

The workflows use `.github/actions/paopao-auth` to create a
`paopao-release-bot` installation token for checking out private sources and
publishing releases. `.github/actions/paopao-cache` restores the shared Cargo,
pub and Gradle caches.

Required repository secrets:

- `PAOPAO_RELEASE_APP_ID`
- `PAOPAO_RELEASE_APP_PRIVATE_KEY`
- `PAOPAO_ANDROID_KEYSTORE_B64`
- `PAOPAO_ANDROID_STORE_PASSWORD`
- `PAOPAO_ANDROID_KEY_ALIAS`
- `PAOPAO_ANDROID_KEY_PASSWORD`

## Legacy private source build

`build-linux-server` checks out the private `paopao-device` and
`paopao-sdk-dart` repositories with read-only deploy keys, builds the slim
Linux server runtime, and uploads it as a workflow Artifact. It does not publish
a Release.

Required repository secrets:

- `PACKAGE_DEVICE_SSH_KEY`
- `PACKAGE_SDK_SSH_KEY`

Optional repository variables:

- `PACKAGE_DEVICE_REPO`
- `PACKAGE_SDK_REPO`
- `PACKAGE_IMPACTOR_REPO`

The keys are repo-scoped deploy keys with read-only access. They are not
personal access tokens and cannot push.
