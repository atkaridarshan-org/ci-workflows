# CI workflows

Reusable GitHub Actions workflows. Service repos call them, so every image is built, scanned, described (SBOM) and signed the same way. In project namespaces, the cluster refuses an image from the platform's registry that this pipeline did not sign. Owned by `platform-team`.

How to call the workflows and the permissions they need are in the [README](https://github.com/atkaridarshan-org/ci-workflows#readme). The decisions behind them are in this site's navigation.
