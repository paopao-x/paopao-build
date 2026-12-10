# paopao-build

Central build orchestration for PaoPao products. Product sources remain in
their own private repositories and are checked out at build time with a scoped
GitHub App token. This repository contains workflows and reusable Actions only.

## Workflows

- `release-device`: builds and publishes the device product.
- `release-video`: builds and publishes the video product.
- `release-proxy`: builds and publishes the proxy product.
- `container-smoke`: checks the Linux container and Flutter toolchain.
- `cache-smoke`: checks Actions cache restore and save behavior.
- `build-linux-server`: legacy artifact-only Linux server build.

Release workflows build all supported platforms in parallel and publish the
result to the corresponding release repository.

## Running a release

Open **Actions**, choose a release workflow, and select **Run workflow**.

- `ref`: source branch or tag. Default: `main`.
- `tag`: optional release tag. When omitted, the workflow derives it from the
  product version.

Release runs are dispatched with the `paopao-release-bot` GitHub App so run
history is not tied to a personal account.

## Build environment

- All builds use GitHub-hosted runners.
- Linux release builds that need the newer WPE WebKit stack run in a Debian sid
  container.
- Cargo, pub and Gradle caches are shared across workflows through the Actions
  cache service.

## Configuration

Repository locations are supplied through repository-level Actions variables.
Authentication uses a short-lived GitHub App installation token. Secrets and
signing material are stored in repository settings and must never be committed.

Run `container-smoke` after changing container dependencies or the Flutter
toolchain. Run `cache-smoke` twice when validating cache behavior.
