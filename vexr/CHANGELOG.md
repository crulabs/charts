# Changelog

## [0.1.8]

<!-- generated:start -->
### Dependencies

- update ghcr.io/sfotiadis/vexr docker tag to v0.2.5 ([release notes](https://github.com/sfotiadis/vexr/releases/tag/v0.2.5))
<!-- generated:end -->

## [0.1.7]

<!-- generated:start -->
### Dependencies

- update ghcr.io/sfotiadis/vexr docker tag to v0.2.4

### Other

- Update README.md
- Update README.md
<!-- generated:end -->

## [0.1.6]

<!-- generated:start -->
### Dependencies

- update ghcr.io/sfotiadis/vexr docker tag to v0.2.3
<!-- generated:end -->

## [0.1.5]

<!-- generated:start -->
### Dependencies

- update ghcr.io/sfotiadis/vexr docker tag to v0.2.2
<!-- generated:end -->

## [0.1.4]

<!-- generated:start -->
### Dependencies

- update ghcr.io/sfotiadis/vexr docker tag to v0.2.0
<!-- generated:end -->

## [0.1.3]

<!-- generated:start -->
### Dependencies

- update ghcr.io/sfotiadis/vexr docker tag to v0.1.3

### Other

- Update README.md
<!-- generated:end -->

## [0.1.2]

- **security:** updated the vexr image to `0.1.1` (dependency updates: Kubernetes client libraries,
  protobuf, gRPC, golang.org/x/time)

## [0.1.1]

- **fix:** the ServiceMonitor sets `honorLabels: true` (`serviceMonitor.honorLabels`). Before, Prometheus
  replaced the `namespace` and `container` labels of the findings with those of vexr itself
  (`exported_namespace`), so alerts showed the wrong namespace and could not be grouped by it.

## [0.1.0]

- Initial release
- Deployment, ServiceAccount, ClusterRole and the `VulnerabilityAssessment` CRD
- vexr configuration via `config`, OpenVEX documents via `vexDocuments`
- ServiceMonitor and PrometheusRule with P1/P2 alerts, optional P3 backlog and operational alerts
  (including unscanned workloads and unexpected internet traffic)
- Optional CiliumNetworkPolicy

<!-- generated:start -->
### Features

- add vexr chart
<!-- generated:end -->
