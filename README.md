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

## Private source build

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
