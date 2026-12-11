# Changelog of portal-lib

The version is `version` in `Chart.yaml`, changed only by the pull request of the Release button (`.github/workflows/release.yml`), which turns
`## [Unreleased]` below into the entry of the new version; a change reaches the apps only with a release. Write the notes of a change under Unreleased.
Published as `oci://ghcr.io/javanix-portal/charts/portal-lib` (from 0.3.1; 0.1.0 to 0.3.0 were published from the infrastructure
repository as `oci://ghcr.io/davydov-vyacheslav/charts/portal-lib`). Newest first.

## [Unreleased]

## [0.3.5] (2026-12-11)

- No changes were recorded for this release.

## [0.3.4] (2026-12-11)

- No changes were recorded for this release.

## [0.3.3] (2026-12-11)

- No changes were recorded for this release.

## [0.3.2] (2026-12-11)

- No changes were recorded for this release.

## 0.3.1 (2026-12-05)

- Repository move: the chart now lives in `shared-helm-charts` (`charts/portal-lib`, history kept) and is published to
  `ghcr.io/javanix-portal/charts`. No change to the templates or the values.

## 0.3.0 (2026-12-03)

- `portal-lib.springAppEnv` (the Spring pointer to `/config` plus `MANAGEMENT_SERVER_PORT` from the `extraPorts` entry named
  `management`, and `JAVA_TOOL_OPTIONS` when `javaOpts` is set) and `portal-lib.springAppVolumes` (the database Secret and the
  settings prefix of the app: `"prefix" "<app>"`), so an app's `workload.yaml` is a few lines.

## 0.2.1 (2026-12-03)

- `portal-lib.networkpolicy`: `networkPolicy.appClientsNamespaceLabels` lets the pods of another namespace reach the app port
  (the IdP's server-side clients: token and JWKS calls from the other apps).

## 0.2.0 (2026-12-02)

- `probes.port`, a separate path per probe, `strategy` (Recreate or RollingUpdate), `extraPorts` (the management port, scraped by
  Alloy) and `podAnnotations`; added at the request of proj-rwx. The monitoring namespace can reach `extraPorts`
  (`networkPolicy.monitoringNamespaceLabels`). Earlier versions (0.1.x) were published from the infrastructure repository before
  this history starts.
