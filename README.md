# shared-helm-charts

Helm charts shared by the portal's repositories, one folder per chart in `charts/`, published to GHCR as OCI charts
(`oci://ghcr.io/javanix-portal/charts/<chart>`, public, no login to pull). Moved out of the `infrastructure` repository on
2026-12-05 (history kept).

| Chart | Type | Purpose |
|---|---|---|
| [`portal-lib`](charts/portal-lib/README.md) | library | the building blocks of every app chart: hardened Deployment, Service, Ingress, NetworkPolicy, Spring config and secret mounting. Changelog: [CHANGELOG.md](charts/portal-lib/CHANGELOG.md) |

The CloudNativePG cluster chart (`charts/postgres`) is part of the platform and stays in the infrastructure repository. A chart
that several repositories use belongs here; a chart of one app belongs in that app's repository (`deploy/chart`).

## Versioning and release

`version` in a chart's `Chart.yaml` is the only place its version lives (no git tags). To release a change: update the templates,
the chart README and CHANGELOG.md, bump `version`, merge to `main`; the workflow `publish` pushes every chart whose version is not
in the registry yet. `scripts/release.sh portal-lib <major|minor|patch>` in the infrastructure repository bumps the version and
pushes the commit. Details, setup and the upgrade order: [docs/publishing.md](docs/publishing.md).

## Use

```yaml
# Chart.yaml of an app
dependencies:
  - name: portal-lib
    version: 0.3.1          # pin exactly, never a range
    repository: oci://ghcr.io/javanix-portal/charts
```

Then `helm dependency update <chart>` and commit `Chart.lock`. The apps today: `service-idp`, `service-skills`, `service-pinmap`,
`service-rwx`.

## Add a chart

Create `charts/<name>/` with its own `Chart.yaml`, README and CHANGELOG.md. CI lints it and the publish workflow picks it up
without any change to the workflows.

## License

GNU Affero General Public License v3.0 or later, see [LICENSE](LICENSE).
