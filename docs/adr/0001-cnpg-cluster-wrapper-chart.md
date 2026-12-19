# ADR-0001: A dedicated `cnpg-cluster` chart as the golden path for databases

- **Status:** Accepted (documented retroactively)
- **Date:** idea dates back several years, current chart since 2025-11, documented 2026-12-19

## Context

CloudNativePG is the standard for PostgreSQL, see
[homelab-gitops ADR-0001](https://github.com/sfotiadis/homelab-gitops/blob/main/docs/adr/0001-cloudnativepg-as-postgresql-standard.md).
Teams create their database clusters themselves. Supporting teams with that showed recurring problems:

- **Misconfiguration:** backups were configured incorrectly and silently did not work. Database users were set up incorrectly.
- **High barrier to entry:** the official chart aims to cover every conceivable scenario. It has many components and options,
  and you have to read up on all of them before you can create a cluster.

Requirements:

- **Easy to use:** a cluster with backups needs only a few lines of values
  (e.g. about 15 lines for Keycloak; backups are a single `enabled: true`).
- **Understandable:** everything in the chart is needed. A clear line, no superfluous components.
- **Maintainable:** full control over what is included.
- **Extensible:** new capabilities (e.g. PgBouncer, custom images) can be added deliberately.

## Decision

PostgreSQL clusters are provided through a dedicated, minimal Helm chart `cnpg-cluster`
instead of the official CloudNativePG `cluster` chart.
The chart ships defaults tailored to the environment it runs in.
Teams only configure what actually differs.

## Alternatives considered

- **Official CloudNativePG `cluster` chart:** officially supported and covers everything the operator can do.
  But it offers too many options and is therefore prone to misconfiguration (see context).
- **Writing `Cluster` resources directly:** maximum flexibility, but no convenience. Every team would have to configure
  backups, users and monitoring correctly on its own, which are exactly the sources of error described above.
- **Kustomize base with overlays (without Helm):** an obvious option with Flux. Helm, however, offers templating
  (e.g. backup resources only when `enabled: true`), Helm tests and a versioned artifact (chart version via OCI).
  The two are not mutually exclusive: the chart is consumed through a Flux `HelmRelease` and can still be combined with Kustomize.

## Consequences

### Positive

- Few lines of values, safe defaults. Backup and restore are simple to configure.
- Typical misconfigurations (backups, users) are prevented by the chart's defaults.
  Caveat: backups are disabled by default (`enabled: false`). Getting them wrong is hard, but forgetting them is still possible.
- Full control over the contents, independent of upstream chart decisions.
- Image catalogs as an extension point, which could also serve custom, vetted images.
- Built-in quality assurance: Helm tests, examples, a changelog and Renovate for the images.

### Negative / accepted trade-offs

- **Maintenance effort:** the chart has to be maintained continuously.
- **Upstream changes do not arrive automatically:** you have to track what changes in the operator yourself.
  Almost every operator update carries the risk that something stops working.
  Example: the built-in Barman Cloud backup configuration is deprecated since CNPG 1.26 and its removal is announced.
  The chart has already been migrated to the Barman Cloud plugin.
- **Knowledge barrier:** extending the chart requires familiarity with both CNPG *and* Helm chart development.
- **Special cases require a chart change:** there is no generic pass-through of arbitrary `Cluster` fields.
  If a team needs a feature the chart does not offer, the chart gets extended, either by the team itself or by the
  maintainer on request (inner source). Experience from several years of use: such requests are rare.

### Mitigations

- Helm tests run after every install and upgrade (`ping` test), so breakages surface immediately.
- Operator updates are rolled out in the homelab first.
- A short guide "How do I extend the chart?" would lower the knowledge barrier.

## When would I revisit this decision?

- Maintenance effort outweighs the benefit, e.g. teams regularly need features the chart does not provide.
- The official chart offers a lean, opinionated profile that covers these defaults.
- Nobody but a single person can maintain the chart.
