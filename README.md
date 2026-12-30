# ci-workflows

Reusable GitHub Actions workflows for every service in `atkaridarshan-org`. A service repo does not write its own build pipeline: it calls these workflows, so every image in the org is built, scanned, described (SBOM) and signed the same way.

Owned by `platform-team`.

## What is here

| Workflow | Called on | Permissions it needs | What it does |
|---|---|---|---|
| `container-build.yml` | pull requests | `contents: read` | Builds the image for `linux/amd64` without pushing it and prints a Trivy report of fixable HIGH and CRITICAL vulnerabilities. Fails on a broken Dockerfile or a fixable CRITICAL vulnerability, before merge. |
| `container-release.yml` | pushes to `main` and `v*` tags | `contents: read`, `id-token: write`, `security-events: write` | Builds, scans, signs and publishes the image. The steps are listed below. |
| `github-release.yml` | `v*` tags | `contents: write` | Creates the GitHub Release for the tag, with notes made from the pull requests merged since the last one. A tag like `v1.2.0-rc.1` becomes a pre-release. |
| `release.yml` | this repo only | `contents: write` | Creates the release of this repo when a version is tagged. |
| `lint.yml` | this repo only | `contents: read` | Runs actionlint on every workflow here. |

`container-release.yml` does this, in order:

1. Builds the image for `linux/amd64` and `linux/arm64` and pushes it to Amazon ECR, without a version tag.
2. Scans it with Trivy, uploads the report to the repo's Security tab, and stops if there is a fixable CRITICAL vulnerability.
3. Generates an SPDX SBOM with Syft.
4. Signs the image with cosign (keyless), and attaches the SBOM and the build provenance as signed attestations.
5. Tags the image `main-<short sha>` (from `main`) or `X.Y.Z` (from a tag).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/version-last-dark.svg">
  <img src="docs/images/version-last-light.svg" alt="Five steps: build and push without a version, scan with Trivy, list the contents with Syft, sign with cosign, and add the version last. A critical vulnerability with a fix stops the run after the scan, so that image never gets a version and nothing deploys it. Kargo finds versions only." width="100%">
</picture>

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
    uses: atkaridarshan-org/ci-workflows/.github/workflows/container-build.yml@v2
    permissions:
      contents: read

  publish:
    if: github.event_name == 'push'
    uses: atkaridarshan-org/ci-workflows/.github/workflows/container-release.yml@v2
    permissions:
      contents: read
      id-token: write
      security-events: write
    with:
      image: my-service

  release:
    if: startsWith(github.ref, 'refs/tags/v')
    needs: publish
    uses: atkaridarshan-org/ci-workflows/.github/workflows/github-release.yml@v2
    permissions:
      contents: write
```

Every merge to `main` then publishes `my-service:main-<short sha>`, and a semver tag (`git tag v1.2.3 && git push origin v1.2.3`) publishes `my-service:1.2.3` and then creates the GitHub Release. Both images are signed. The notes list the titles of the merged pull requests, so write titles that a reader of the release understands, and edit the release afterwards if something needs explaining. Dev follows the `main-*` images; staging and prod only ever run `X.Y.Z` releases.

### What a run looks like

The [run that released `bookstore-backend` 1.2.0](https://github.com/atkaridarshan-org/bookstore-backend/actions/runs/51028448094) took under three minutes. `install` is the service's own check, `publish` is `container-release.yml`, and `image-check` is skipped because it is for pull requests.

![Run of the v1.2.0 tag of bookstore-backend: status success, install and then publish / release, and image-check skipped](docs/images/release-run.jpg)

The `publish` job builds and pushes the image, scans it, generates the SBOM, signs the image, attaches the SBOM and adds the version tag. This run is from an older version of the workflow. Newer runs also check for critical vulnerabilities and attach the provenance, end `publish` with `Tag image`, and have a `release` job after it for version tags.

![Steps of the publish job, all successful: login to AWS without stored keys, build and push, Trivy scan, upload to the Security tab, SBOM, signature and SBOM attestation](docs/images/publish-job.jpg)

### Inputs

| Input | Workflows | Default | Meaning |
|---|---|---|---|
| `image` | release | required | Image name; pushed as `<account>.dkr.ecr.<region>.amazonaws.com/<platform>/<image>` |
| `context` | both | `.` | Docker build context |
| `platforms` | release | `linux/amd64,linux/arm64` | Target platforms |
| `build-args` | both | empty | Extra build args, one `KEY=VALUE` per line |

### The `APP_VERSION` contract

Both workflows always pass the build arg `APP_VERSION`: the release version (`1.2.3`) on a tag, `main-<short sha>` on `main`, `0.0.0-pr.<number>` on a PR. A Dockerfile that declares `ARG APP_VERSION` can bake it into the app, so the running service can report exactly which release it is. Nobody edits version strings by hand.

### When a vulnerability blocks a build

Both workflows fail if the image has a CRITICAL vulnerability with a fix available. HIGH ones, and those without a fix, are only reported. A new vulnerability can block a build whose code did not change, because the database is updated daily.

Update the package or the base image. If the vulnerability cannot affect the service, or the release cannot wait, add `.trivyignore.yaml` to the root of the service repo:

```yaml
vulnerabilities:
  - id: CVE-2026-12345
    statement: Why this is acceptable.
    expired_at: 2027-01-31
```

Give every entry a reason and an end date. After that date the vulnerability blocks builds again. The pull request that adds the entry is the record of who accepted it.

Only the `linux/amd64` image is checked. The `linux/arm64` one is built from the same Dockerfile.

### Before a service's first publish

Add `registry/images/<image>.yaml` in `infra-live` and apply the `registry` stack. It creates the ECR repository and the role that lets the repo push to it.

`container-release.yml` reads `AWS_ACCOUNT_ID`, `AWS_REGION` and `PLATFORM_NAME` (the `name` setting in `infra-live`) from the org's Actions variables. They are identifiers, not secrets: access comes from the IAM role, which trusts only the service repo's `main` branch and `v*` tags.

### Outputs of the release workflow

`image`, `version` and `digest`, for a later job in the caller (for example, to open a promotion PR).

## Why it is built this way

- Reusable workflows, not copy-pasted YAML: one fix or upgrade here reaches every service. See [ADR 0001](docs/adr/0001-reusable-workflows-for-the-supply-chain.md).
- ECR, with a short-lived AWS login: see [ADR 0002](docs/adr/0002-images-in-ecr.md).
- Least privilege: the PR workflow cannot push or sign anything, and the caller grants the publish permissions to the publish job only. The org default for `GITHUB_TOKEN` is read-only.
- Every third-party action is pinned to a full commit SHA with the version in a comment, because a tag can be moved to malicious code and a SHA cannot. Dependabot proposes updates weekly.
- Images are pushed and signed by digest, so what is scanned, described and signed is exactly what was pushed.
- The version tag is added last. A tag therefore always means a finished, signed image that passed the vulnerability check, and a run that failed before that can be repeated with **Re-run failed jobs**. The failed run leaves an image without a tag in the registry, which nothing deploys.

## Verifying an image

Because signing happens inside this repo's workflow, the certificate identity is this workflow, not the service repo:

```bash
cosign verify $REGISTRY/$PLATFORM_NAME/my-service:1.2.3 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/atkaridarshan-org/ci-workflows/\.github/workflows/container-release\.yml@refs/tags/v2(\.[0-9]+){0,2}$'

cosign verify-attestation --type spdxjson $REGISTRY/$PLATFORM_NAME/my-service:1.2.3 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/atkaridarshan-org/ci-workflows/\.github/workflows/container-release\.yml@refs/tags/v2(\.[0-9]+){0,2}$'
```

The cluster enforces the same rule with Kyverno, in `platform-gitops`.

The provenance says which commit, run and base images an image was built from. To read it:

```bash
cosign verify-attestation --type slsaprovenance1 $REGISTRY/$PLATFORM_NAME/my-service:1.2.3 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/atkaridarshan-org/ci-workflows/\.github/workflows/container-release\.yml@refs/tags/v2(\.[0-9]+){0,2}$' \
  | jq '.payload | @base64d | fromjson | .predicate | {
      commit: .buildDefinition.externalParameters.request.root.request.args["vcs:revision"],
      run: .runDetails.builder.id,
      base_images: .buildDefinition.resolvedDependencies }'
```

It also lists the build args, so never pass a secret as one.

## Versioning

Releases are tagged `v2.0.0`, `v2.0.1`, and so on, with notes under [Releases](https://github.com/atkaridarshan-org/ci-workflows/releases), and the moving major tag (`v2`) always points at the latest release of that major. Callers use `@v2` and get fixes automatically; a breaking change to inputs or permissions means a new major that callers opt into.

- `v2`: images go to Amazon ECR; callers no longer grant `packages: write`.
- `v1`: images went to GHCR.

To release: merge to `main`, then tag the new version, which also creates its release, and move the major tag to it, for example:

```bash
git tag v2.1.3 && git push origin v2.1.3
git tag -f v2 && git push -f origin v2
```

To undo a bad release, move the major tag back to the last good version: `git tag -f v2 v2.0.1 && git push -f origin v2`. The next run in every service uses it.

## Changing this repo

Open a PR; `lint.yml` must pass. Changes that add permissions or inputs need a note in the README and, if they change the trust model, an ADR in `docs/adr/`.
