# 0001: Reusable workflows for the image supply chain

- Status: accepted
- Date: 2026-12-22
- Deciders: platform-team

## Context

The blueprint repo had one CI workflow that built both images, scanned them with Trivy, generated SBOMs with Syft and signed them with cosign. The org now has one repo per service, and the Backstage golden path will create more. Each repo needs the same pipeline, and the cluster must be able to tell an image built by that pipeline from any other image.

Options considered:

1. Copy the workflow into every service repo.
2. A composite action that each repo calls from its own job.
3. Reusable workflows (`workflow_call`) in a central repo.

## Decision

Option 3: `container-build.yml` for pull requests and `container-release.yml` for `v*` tags, in this repo, called with `@v1`.

- With copies (1), every fix has to be repeated in N repos, and the repos drift apart.
- A composite action (2) runs inside the caller's job. The cosign certificate then names the caller's workflow, so every service has a different signer identity and the cluster cannot require "built by the platform pipeline".
- With a reusable workflow (3), the keyless certificate's identity is the called workflow (`ci-workflows/.github/workflows/container-release.yml@<ref>`). The service repo is recorded in separate certificate extensions. One identity for the whole org makes the Kyverno verification rule a single pattern.

Build and release are separate files so the pull-request path can run with read-only permissions. A caller has to grant whatever a reusable workflow's job requests, so a single workflow would force write and OIDC permissions on every PR run.

## Consequences

- Services must use the `APP_VERSION` build arg contract and semver tags.
- A broken change here breaks every service's release, so changes go through PRs and versioned tags, and callers pin the major tag.
- The Kyverno policy keys on this repo's identity: renaming the workflow file or repo is a breaking change for the cluster.
