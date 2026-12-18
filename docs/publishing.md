# Publishing charts

Use the [Release button](https://github.com/javanix-portal/internal-ci/blob/main/docs/release.md). Each component is declared in .github/release.json;
the current version belongs to charts/<chart>/Chart.yaml and release notes to that chart's CHANGELOG.md.

publish.yml finds unpublished chart versions after merge, pushes OCI artifacts to
ghcr.io/javanix-portal/charts/<chart> and creates the matching tag/GitHub Release. Published versions are immutable.
Make each new package readable by app/CI consumers; use the exact version from Chart.yaml for an authenticated/anonymous pull check.

```bash
helm lint charts/portal-lib
helm package charts/portal-lib --destination dist
```

A consumer pins its exact dependency version in Chart.yaml and commits Chart.lock after helm dependency update.
The producer's dependency-update workflow offers consumer PRs; its behaviour/registration is maintained in
[internal-ci](https://github.com/javanix-portal/internal-ci/blob/main/docs/dependencies.md). Render/schema-check changed helpers in representative app charts before merging upgrades.

Current dependency example: [README](../README.md#use). Helper/value API: [portal-lib](../charts/portal-lib/README.md).
