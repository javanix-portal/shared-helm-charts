# Publishing the shared charts

Every chart in `charts/` is published to `oci://ghcr.io/javanix-portal/charts/<chart>` by `.github/workflows/publish.yml` on the merge of a release pull request.

## Versioning: one source of truth

`version` in `charts/<chart>/Chart.yaml` is the only place a chart version is defined, and nobody edits it by hand: the Release button does.
No tag is pushed by hand either: the tag `<chart>-vX.Y.Z` and the GitHub Release are made on the merged commit.

- **Notes:** write the notes of each change under `## [Unreleased]` in `charts/<chart>/CHANGELOG.md`.
- **Release:** Actions > `release` > Run workflow, choose the chart and `patch`/`minor`/`major` (or an exact version). It opens the pull
  request `release/<chart>-<version>`: `version` in `Chart.yaml`, the CHANGELOG entry from Unreleased and the example in `README.md`
  (`.github/release.json` lists the files). Merge it: `publish.yml` finds the versions that are not in the registry, pushes them and
  creates the tag and the GitHub Release. A version that is already published is skipped (a notice says so), so a change without a
  release is never published by accident.
- **Setup once:** the secret `RELEASE_TOKEN` (Settings > Secrets and variables > Actions): a fine-grained token with Contents and Pull
  requests write on this repository, so that the CI checks run on the release pull request. Guide:
  [internal-ci/docs/release.md](https://github.com/javanix-portal/internal-ci/blob/main/docs/release.md).
- **Consumers** pin the version they use in their own `Chart.yaml` dependency, exactly (a choice, not a copy); their CI runs
  `helm dependency build`, which fails if the pin does not match.
- Docs say "the version in `Chart.yaml`"; do not write the number into prose.

## One-time setup (after the move of 2026-12-05)

1. Push `main`; the first run of `publish` pushes `portal-lib` 0.3.1 (or run it from the Actions tab: `workflow_dispatch`).
2. GitHub, the organization `javanix-portal`, Packages, `charts/portal-lib`, Package settings: **visibility Public** (a new package
   is private by default and every consumer and CI run would need a token). Connect the package to the repository.
3. Check from a clean shell, without login:
   `helm pull oci://ghcr.io/javanix-portal/charts/portal-lib --version 0.3.1`.
4. The apps (`service-idp`, `service-skills`, `service-pinmap`, `service-rwx`) were switched on 2026-12-05: in `deploy/chart/Chart.yaml` set the
   dependency to `version: 0.3.1` and `repository: oci://ghcr.io/javanix-portal/charts`, run `helm dependency update deploy/chart`,
   commit `Chart.yaml` and `Chart.lock`, then their static chart check and `scripts/local/redeploy.sh <app>`. The old chart stays
   readable at `oci://ghcr.io/davydov-vyacheslav/charts/portal-lib` (0.3.0 and earlier), so unconverted apps keep building.

## Upgrading a chart (a new version)

The registry copy must exist before an OCI consumer can build.

1. Change the templates; update the chart README, the header comment of the touched template and CHANGELOG.md. Prefer additive
   changes (a new optional value) so existing apps render unchanged: patch for those and fixes, minor for new behaviour; a
   breaking change needs a minor bump while the version is 0.x and a note in every consumer's PR.
2. Bump `version` in `Chart.yaml`, merge to `main`. Check: `helm pull oci://ghcr.io/javanix-portal/charts/<chart> --version <version>`.
3. Every app: change the pin in its `Chart.yaml`, `helm dependency update <chart>`, commit `Chart.lock` (it fails with "not found"
   until step 2 has run), look at the diff of the rendered manifests (`helm template`), then roll out through the app's own deploy
   (locally `scripts/local/redeploy.sh <app>` in the infrastructure repository). A library change alters the rendered objects, for example a
   NetworkPolicy change is visible only there.

Pins are never ranges: an app moves to a new chart version only by a commit of its own.

## Co-development without publishing

In an app chart, point the dependency at the sibling checkout while you work (never commit it):
`repository: file://../../../shared-helm-charts/charts/portal-lib` (relative to `deploy/chart`), then `helm dependency update`.
