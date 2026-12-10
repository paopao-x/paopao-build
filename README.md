# paopao-build

Build and release workflows for PaoPao products.

## Workflows

- `release-device`
- `release-video`
- `release-proxy`

## Running a release

Open **Actions**, choose a release workflow, and select **Run workflow**.

- `ref`: source branch or tag. Default: `main`.
- `tag`: optional release tag. When omitted, the workflow derives it from the
  product version.
