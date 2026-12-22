# 0002: Images live in Amazon ECR

- Status: accepted
- Date: 2026-12-22
- Deciders: platform-team

## Context

`v1` pushed images to GitHub Container Registry (GHCR), where the org's packages are private. Pulling them into the cluster needs a personal access token copied into every namespace, and another for each tool that reads the registry. Such a token belongs to a person, is long-lived, and has to be rotated by hand.

## Decision

From `v2`, `container-release.yml` pushes to Amazon ECR.

- Nodes pull with their own IAM role, so there are no image pull secrets.
- GitHub Actions logs in to AWS with OIDC: a short-lived session and no stored keys. Each service repo has its own role, which can push only its own image and trusts only that repo's `main` branch and `v*` tags.
- Version tags are immutable in the registry, so `1.2.3` always means the same image.
- The registry is its own Terraform stack in `infra-live`, separate from the cluster, so rebuilding the cluster keeps the images.

## Consequences

- A new service needs an entry in `infra-live/registry` before its first publish.
- Images are tied to one AWS account and region. Moving means copying them.
- Moving from `v1` is a breaking change: callers drop `packages: write`. Images already in GHCR stay there.
- The AWS account ID appears in the build logs of public repos. It identifies the account but grants no access.
