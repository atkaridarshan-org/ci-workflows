# ci-workflows

Reusable GitHub Actions workflows for every service in `atkaridarshan-org`. A service repo does not write its own build pipeline: it calls these workflows, so every image in the org is built, scanned, described (SBOM) and signed the same way.

Owned by `platform-team`.

## What is here

| Workflow | Called on | Permissions it needs | What it does |
|---|---|---|---|
| `container-build.yml` | pull requests | `contents: read` | Builds the image for `linux/amd64` without pushing it and prints a Trivy report of fixable HIGH and CRITICAL vulnerabilities. Catches a broken Dockerfile before merge. |
| `container-release.yml` | pushes to `main` and `v*` tags | `contents: read`, `packages: write`, `id-token: write`, `security-events: write` | Builds `linux/amd64` and `linux/arm64`, pushes `ghcr.io/<org>/<image>:main-<short sha>` (from `main`) or `:<X.Y.Z>` (from a tag), uploads a Trivy SARIF report to the repo's Security tab, generates an SPDX SBOM with Syft, signs the image with cosign (keyless) and attaches the SBOM as a signed attestation. |
| `lint.yml` | this repo only | `contents: read` | Runs actionlint on every workflow here. |

## How to use it

In a service repo, `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]
    tags: ["v*"]

permissions: {}

jobs:
  image-check:
    if: github.event_name == 'pull_request'
    uses: atkaridarshan-org/ci-workflows/.github/workflows/container-build.yml@v1
    permissions:
      contents: read

  publish:
    if: github.event_name == 'push'
    uses: atkaridarshan-org/ci-workflows/.github/workflows/container-release.yml@v1
    permissions:
      contents: read
      packages: write
      id-token: write
      security-events: write
    with:
      image: my-service
```

Every merge to `main` then publishes `ghcr.io/atkaridarshan-org/my-service:main-<short sha>`, and a semver tag (`git tag v1.2.3 && git push origin v1.2.3`) publishes `ghcr.io/atkaridarshan-org/my-service:1.2.3`. Both are signed. Dev follows the `main-*` images; staging and prod only ever run `X.Y.Z` releases.

### Inputs

| Input | Workflows | Default | Meaning |
|---|---|---|---|
| `image` | release | required | Image name; pushed as `ghcr.io/<org>/<image>` |
| `context` | both | `.` | Docker build context |
| `platforms` | release | `linux/amd64,linux/arm64` | Target platforms |
| `build-args` | both | empty | Extra build args, one `KEY=VALUE` per line |

### The `APP_VERSION` contract

Both workflows always pass the build arg `APP_VERSION`: the release version (`1.2.3`) on a tag, `main-<short sha>` on `main`, `0.0.0-pr.<number>` on a PR. A Dockerfile that declares `ARG APP_VERSION` can bake it into the app, so the running service can report exactly which release it is. Nobody edits version strings by hand.

### Outputs of the release workflow

`image`, `version` and `digest`, for a later job in the caller (for example, to open a promotion PR).

## Why it is built this way

- Reusable workflows, not copy-pasted YAML: one fix or upgrade here reaches every service. See [ADR 0001](docs/adr/0001-reusable-workflows-for-the-supply-chain.md).
- Least privilege: the PR workflow cannot push or sign anything, and the caller grants the publish permissions to the publish job only. The org default for `GITHUB_TOKEN` is read-only.
- Every third-party action is pinned to a full commit SHA with the version in a comment, because a tag can be moved to malicious code and a SHA cannot. Dependabot proposes updates weekly.
- Images are pushed and signed by digest, so what is scanned, described and signed is exactly what was pushed.

## Verifying an image

Because signing happens inside this repo's workflow, the certificate identity is this workflow, not the service repo:

```bash
cosign verify ghcr.io/atkaridarshan-org/my-service:1.2.3 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/atkaridarshan-org/ci-workflows/\.github/workflows/container-release\.yml@refs/tags/v1(\.[0-9]+){0,2}$'

cosign verify-attestation --type spdxjson ghcr.io/atkaridarshan-org/my-service:1.2.3 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/atkaridarshan-org/ci-workflows/\.github/workflows/container-release\.yml@refs/tags/v1(\.[0-9]+){0,2}$'
```

The cluster enforces the same rule with Kyverno, in `platform-gitops`.

## Versioning

Releases are tagged `v1.0.0`, `v1.1.0`, and so on, and the moving major tag `v1` always points at the latest `v1.x.y`. Callers use `@v1` and get fixes automatically; a breaking change to inputs or permissions means a new major (`v2`) that callers opt into.

To release: merge to `main`, then

```bash
git tag v1.0.0 && git push origin v1.0.0
git tag -f v1 && git push -f origin v1
```

## Changing this repo

Open a PR; `lint.yml` must pass. Changes that add permissions or inputs need a note in the README and, if they change the trust model, an ADR in `docs/adr/`.
