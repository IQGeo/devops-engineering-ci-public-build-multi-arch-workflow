# platform-tooling-ci-public-workflow-build
Public Repo to hold reusable workflows to be called from product pipelines

## build-multi-arch.yml

Builds per-architecture images on their native runners, then creates a multi-arch manifest.

The `architectures` input (comma-separated `amd64` and/or `arm64`, default `amd64,arm64`) selects
which images to build. Unselected architecture jobs are skipped and the manifest only references the
selected images, e.g. `architectures: amd64` for faster PR/patch builds.
