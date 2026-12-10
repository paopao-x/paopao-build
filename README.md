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
