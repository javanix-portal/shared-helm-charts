# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository

`shared-helm-charts`: the Helm charts shared by the portal's repositories, one folder per chart under `charts/`. Today one chart, `portal-lib` (a library chart, renders nothing on its own). Moved out of the `infrastructure` repository (`charts/portal-lib`, history kept) on 2026-12-05. The platform chart `charts/postgres` stayed there.

- Versioning: `version` in the chart's `Chart.yaml` is the only version (changed only by the Release button, never written into prose). A change reaches the apps only with a bump. `publish.yml` pushes every chart whose version is not yet in `oci://ghcr.io/javanix-portal/charts` (public package; make it public once after the first publish). Release with the Release button (Actions > `release`, `.github/release.json`, guide `../internal-ci/docs/release.md`); never bump `version` or push a tag by hand. Write the notes of a change under `## [Unreleased]` of `charts/<chart>/CHANGELOG.md` and keep the README in step.
- Prefer additive changes (new optional value) so existing apps render unchanged; a breaking change needs a minor bump while 0.x. Check the rendered diff of every consumer (`service-idp`, `service-skills`, `service-pinmap`, `service-rwx`, `deploy/chart`) before they pin a new version; consumers pin exactly and run `helm dependency update`.
- Nothing is published at the new location until the first merge to main with `publish.yml` in place (0.3.1); the four apps already pin 0.3.1 from `oci://ghcr.io/javanix-portal/charts` (switched 2026-12-05; their Chart.lock is correct, a `helm dependency build` works once the package is public).
- `docs/publishing.md`: setup and upgrade order.

## Commands

```bash
helm lint charts/portal-lib
helm package charts/portal-lib --destination dist   # the same as the workflow, without the push
```
