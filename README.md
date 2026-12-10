# paopao-build

Public release orchestration for the PaoPao desktop, mobile and server
products. This repository contains workflows and reusable Actions only; product
source code stays in its own private repository and is checked out at build
time with a scoped GitHub App token.

## Release workflows

All release jobs run on GitHub-hosted runners.

| Workflow | Source | Release repository |
| --- | --- | --- |
| `release-device.yml` | `paopao-x/paopao-device` | `paopao-x/app-release-device` |
| `release-video.yml` | `paopao-x/paopao-video` | `paopao-x/app-release-video` |
| `release-proxy.yml` | `paopao-x/paopao-proxy` | `paopao-x/app-release-proxy` |

Each workflow builds every platform in parallel, uploads the platform outputs
as Actions artifacts, and publishes them to one Release in the corresponding
release repository. A GitHub-native `sha256` file is attached beside every
binary or archive.

### Inputs

Both inputs are optional:

- `ref`: source branch or tag to build. Default: `main`.
- `tag`: Release tag to create or update. When empty, the workflow reads the
  product version and uses `v<version>`.

Version sources:

- Device: `agent/Cargo.toml`
- Video: `pubspec.yaml`
- Proxy: `apps/proxy_dev_shell/pubspec.yaml`

### Triggering

Open **Actions**, select a release workflow, choose **Run workflow**, then set
`ref` and optionally `tag`.

Repository secrets are not exposed to pull-request workflows. The release
workflows are `workflow_dispatch` only.

The account that dispatches a workflow is recorded as the run actor. To keep
release runs attributed to `paopao-release-bot`, dispatch through the GitHub API
with that App's installation token instead of using a personal `gh` login.

## Platform matrix

### Device

- Linux Server Runtime: `ubuntu-22.04`
- Linux x86_64 desktop: `ubuntu-22.04`
- Android APK: `ubuntu-latest`
- macOS arm64: `macos-latest`
- Windows x86_64: `windows-latest`

Published files:

- `paopao-device-linux-server-<arch>.tar`
- `paopao-device-linux-x86_64.tar.gz`
- `paopao-device-android.apk`
- `paopao-device-macos-arm64.zip`
- `paopao-device-windows-x86_64.zip`

### Video

- Android APK: `ubuntu-22.04`
- Linux x86_64: `debian:sid` container on `ubuntu-latest`
- macOS arm64 and unsigned iOS IPA: `macos-latest`
- Windows x86_64: `windows-latest`

Published files:

- `paopao-video-android.apk`
- `paopao-video-linux-x86_64.tar.gz`
- `paopao-video-ios-unsigned.ipa`
- `paopao-video-macos-arm64.zip`
- `paopao-video-windows-x86_64.zip`

The iOS IPA is unsigned.

### Proxy

- Android APK: `ubuntu-latest`
- Linux x86_64: `debian:sid` container on `ubuntu-latest`
- macOS arm64: `macos-latest`
- Windows x86_64: `windows-latest`

Published files:

- `paopao-proxy-android.apk`
- `paopao-proxy-linux-x86_64.tar.gz`
- `paopao-proxy-macos-arm64.dmg`
- `paopao-proxy-windows-x86_64.zip`

The Linux container builds use Debian sid because the products require the
newer WPE WebKit stack. `container-smoke.yml` verifies that the container,
Flutter toolchain and Git safe-directory setup still work before release
changes are merged.

## Authentication

`.github/actions/paopao-auth` creates a short-lived installation token for the
`paopao-release-bot` GitHub App. The token is used for private source checkouts
and for publishing to the `app-release-*` repositories.

After all source checkouts finish, `.github/actions/paopao-git-auth` configures
Git URL rewriting for private Cargo and Flutter `git` dependencies. Keeping this
configuration after checkout avoids a macOS `git fetch` hang caused by applying
the authenticated URL rewrite to `actions/checkout` itself.

Required repository secrets:

- `PAOPAO_RELEASE_APP_ID`
- `PAOPAO_RELEASE_APP_PRIVATE_KEY`

Android release signing secrets:

- `PAOPAO_ANDROID_KEYSTORE_B64`
- `PAOPAO_ANDROID_STORE_PASSWORD`
- `PAOPAO_ANDROID_KEY_ALIAS`
- `PAOPAO_ANDROID_KEY_PASSWORD`

Do not commit private keys, installation tokens or signing material.

## Caching

Runners are ephemeral, but every release workflow shares the repository Actions
cache namespace:

- `.github/actions/paopao-cache`: Cargo home, pub cache and Gradle cache
- `Swatinem/rust-cache`: Rust target directories for device jobs
- `subosito/flutter-action`: Flutter SDK and pub cache where applicable

Cache keys include the runner OS and relevant lockfile hashes. Caches are
available across workflows on the same repository, which is why all products
are built from `paopao-build` instead of separate build repositories.

`cache-smoke.yml` verifies restore/write behavior. Run it twice: the first run
writes the probe, and the second must report `cache-hit=true`.

## Concurrency

Each release workflow uses a source-ref-specific concurrency group. A second
run for the same `ref` waits instead of cancelling a release already in
progress. Runs for different source refs can proceed independently.

## Legacy Linux server build

`build-linux-server.yml` remains as a standalone workflow for building only the
slim device Linux server runtime and uploading it as an Actions artifact. It
does not publish a Release and uses repository-scoped read-only deploy keys.

Required secrets:

- `PACKAGE_DEVICE_SSH_KEY`
- `PACKAGE_SDK_SSH_KEY`

Optional repository variables:

- `PACKAGE_DEVICE_REPO`
- `PACKAGE_SDK_REPO`
- `PACKAGE_IMPACTOR_REPO`
