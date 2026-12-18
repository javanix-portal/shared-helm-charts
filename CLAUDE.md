# Contributor instructions

[README](README.md) lists charts/commands; [portal-lib reference](charts/portal-lib/README.md) owns helper/value semantics;
[publishing](docs/publishing.md) owns chart delivery. Shared requirements: [platform contract](https://github.com/javanix-portal/infrastructure/blob/main/docs/contracts/application-platform-v1.md).

- Library charts render nothing on their own. Platform-only charts belong in infrastructure; app-specific charts belong to apps.
- Prefer additive optional values and preserve existing rendering defaults. Review rendered changes before upgrading app pins.
- Chart.yaml is the version source; use the Release button and record changes under Unreleased. Do not copy version numbers into status prose.
- Validate with helm lint and helm package; check helper/schema changes through representative app renders.

Shared Claude roles: [product agents](https://github.com/javanix-portal/infrastructure/blob/main/docs/agents.md).
