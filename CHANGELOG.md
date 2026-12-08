# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Update architect to v10.18.0 (giantswarm/sloth-rules#472)
- Update actions/create-github-app-token to v3.4.0 (giantswarm/sloth-rules#473)

### Fixed

- Fix the Karpenter uptime SLI (`KarpenterServiceDegraded`). It now counts the not-ready scrapes of the Karpenter controller pods per cluster, and the alert no longer has a `pod` label. The previous query compared per pod, so a pod with only a few scrapes, one of them not ready, kept the alert firing for up to six hours, and it only looked at `kube-system`, where it matched the `karpenter-taint-remover` DaemonSet instead of the controller, which runs in the `karpenter` namespace.

## [0.50.0] - 2026-08-31

### Changed

- Compute the apiserver-availability SLI from the pre-aggregated `gs_slo:apiserver_request_*:rate5m` recording rules instead of raw `apiserver_request_total`.

### Fixed

- Fix the etcd availability SLI (`ETCDAvailabilityErrorRateTooHigh`) so the `errorQuery` returns the error event rate (numerator) only, letting Sloth compute the error ratio and burn rate correctly. The previous query pre-divided by the total and gated with `> 0.01`, which broke the burn-rate math. The page alert remains silenced for now; the notify tier will be observed before promoting to page.

## [0.49.0] - 2026-03-24

### Changed

- Migrate Team Shield ops recipes to runbooks.
- Switch DNS alerts to working hours only.

## [0.48.0] - 2026-03-10

### Changed

- Update runbook URLs from ops-recipes to runbooks for migrated content.

### Removed

- Remove `object-storage-operator` from the `AtlasOperatorsReconciliationError` alert

## [0.47.2] - 2026-02-13

### Changed

- Repository is now public.

## [0.47.1] - 2026-02-12

### Changed

- Use `Chart.AppVersion` instead of `Chart.Version` for `app.kubernetes.io/version` label.
- Update team annotation in `Chart.yaml` to OpenContainers format.

## [0.47.0] - 2026-01-21

### Remove

- Remove `logging-operator` from the `AtlasOperatorsReconciliationError` alert
- Removed `WorkloadClusterAPIServerLatencyTooHigh` alert as it ended up causing undue noise during cluster upgrades.

## [0.46.2] - 2025-11-12

### Changed

- Cleanup vintage-related stuff
- Added runbook for atlas-operator-reconciliation SLO

## [0.46.1] - 2025-04-28

### Fixed

- Fix missing aggregations to the nodeexporter conntrack slo.

## [0.46.0] - 2025-03-31

### Changed

- Label all our alerts with the giantswarm tenant towards https://github.com/giantswarm/roadmap/issues/3949

## [0.45.0] - 2025-02-25

## [0.44.1] - 2025-02-24

### Fixed

- Fix missing labels on the apiserver availability slo.

## [0.44.0] - 2025-02-20

### Changed

- clean up our alert annotations to match with best practices
- rename `check-opsrecipes.sh` to `check-runbooks.sh`
- rename make target `test-opsrecipes` to `test-runbooks`

## [0.43.0] - 2025-02-13

### Changed

- Improve ETCD availability alert with burn rate logic and smarter error filtering.
- Tweak `ApiServerInstanceUnavailable` alert paging not too much.
- Update and adds missing recipes for tenet SLO's.
- Add the necessary orgIds to public and private dashboards (https://github.com/giantswarm/roadmap/issues/3826)

## [0.42.0] - 2025-01-28

### Added

- Opsrecipe for Storage Operations SLO

### Removed

- Drop Kubelet Runtime Operations due to unclear action steps and overlapping alerts.

## [0.41.0] - 2025-01-16

### Changed

- Lower `AtlasOperatorsReconciliationError` alert goal from 90 to 85.

## [0.40.0] - 2025-01-16

- Update bucket for `LocalDNSCacheLatencyTooHigh` to match CoreDNS latency.

## [0.39.0] - 2025-01-13

### Changed

- Lower `KubePrometheusStackPrometheusOperatorUnavailable` alert goal from 95 to 90.

## [0.38.0] - 2024-12-17

### Changed

- Lower `AtlasOperatorsReconciliationError` alert goal from 95 to 90.

## [0.37.0] - 2024-10-30

### Changed

- Rename all `prometheus-agent` related inhibitions to `monitoring-agent` inhibitions.

## [0.36.0] - 2024-10-10

## [0.35.1] - 2024-10-03

### Removed

- Remove `gcp-app-collection`

## [0.35.0] - 2024-10-03

### Added

- Add aws-load-balancer-controller SLO
- Adds a new configuration field `sharedAccrossProviders: true` to be able to set the responsible kaas team based on the provider.

### Changed

- Merge team `bigmac` into team `shield`.
- Merge team `turtles` into team `tenet`.
- Replace legacy in-house slos for the `cert-manager`.
- Replace legacy in-house slos for the `kubelet` and support them accross all providers.
- Replace legacy in-house slos for the `node-exporter` and support them accross all providers.
- Replace legacy in-house slos for the `kube-scheduler` and `kube-controller-manager` internal API error rate.
- Make sure all shared kaas alerts owned by tenet supports all providers using the new `sharedAccrossProviders` field.

### Fixed

- Fix ownership of the `kube-controller-manager` slos from team `phoenix` to team `tenet`.
- Fix ticket alerts slack channel to `alert-teamName` instead of `team-teamName`.

## [0.34.3] - 2024-09-05

### Removed

- Remove SLOs from managed `prometheus` and `alertmanager` (https://github.com/giantswarm/giantswarm/issues/31382)

## [0.34.2] - 2024-09-04

### Removed

- Revert `giantswarm.io/remote-write-target: grafana-cloud` label as this sends too much metrics to grafana cloud.

## [0.34.1] - 2024-09-03

### Changed

- Add office hours only to kube-prometheus-stack alertmanager and prometheus-operator SLO

## [0.34.0] - 2024-09-02

### Changed

- Move basic k8s components alerts from phoenix to turtles.
- Remove office hours only from IngressAvailabilityErrorRateTooHigh
- Add office hours only to kube-prometheus-stack prometheus SLO
- Add `giantswarm.io/remote-write-target: grafana-cloud` label to sloth rules so they are evaluated by the `mimir-to-grafana-cloud` prometheus.

## [0.33.0] - 2024-07-10

### Added

- Add dashboards to Cabbage SLO rules.

### Changed

- Remove unused conditions from CNI/Availability SLO.

### Fixed

- Fix helm templating of teleport alerts by adding missing backticks.
- Fix teleport promql expressions.
- Fix cloud api slos promql expressions.

## [0.32.0] - 2024-06-27

### Removed

- Remove IRSAOperatorErrorRateTooHigh. There are errors that are expected but
  trigger the alert. Since we already have the IRSATooManyErrors alert, this is
  redundant.

### Changed

- Increase threshold for cni/endpoint-latency to 10s.

## [0.31.4] - 2024-06-25

### Changed

- Improve Cilium Availability SLO including a delay and conditions for it to trigger.

## [0.31.3] - 2024-06-18

### Fixed

- Really fix the duplicate sloth id in recording rules for daemonset availability SLOs.

## [0.31.2] - 2024-06-18

### Added

- Add SLO about Cilium Availability.

## [0.31.1] - 2024-06-18

### Fixed

- Fix duplicate sloth rule to avoid prometheus rules failures.

## [0.31.0] - 2024-06-17

### Added

- Add ops recipe link for Ingress SLO.

### Changed

- Reviewed turtles alert labels.
- Enable cloud-api slos.
- Move cabbage alerts from area `empowerment` to `platform`.

### Fixed

- Fix missing labels on irsa slo.

## [0.30.0] - 2024-05-27

### Added

- Add `kube-prometheus-stack` availability SLOs.

### Changed

- Tuned `VPAComponentUnavailable` to not count terminated job pods as errors.

## [0.29.7] - 2024-05-15

### Added

- Add SLO for Ingress.

### Changed

- Replace `cancel_if_any_apiserver_down` with `cancel_if_any_cluster_control_plane_unhealthy`.
- Lowered objective of 
  - `ControllerManagerReconciliationLatencyTooHigh`
  - `DaemonsetAvailability`
  - `NodeExporterAvailability`

## [0.29.6] - 2024-04-22

### Fixed

- BigMac alerts name.

## [0.29.5] - 2024-04-22

### Added

- Added SLOs from prometheus rules:
  - `AWSAPIsRequestsAvailability`
  - `AzureAPIsRequestsAvailability`
  - `DaemonsetAvailability`
  - `KubeletAvailability`
  - `NodeExporterAvailability`
- Add OpsRecipe CI validation.

### Changed

- Move to ABS for CI execution.

### Removed

- Remove the provider flag filtering as provider filtering should be done on the metric level using the provider.

## [0.29.4] - 2024-04-12

### Added

 - Teleport Metrics Alerting:
   Enhanced monitoring capabilities by adding alerts for critical Teleport metrics to ensure the health and performance of our Teleport system.
   Added Alerts:
   - Process State
   - Cache Stale Events
   - Audit Log Disk Usage
   - Auth Request Latency
   - Backend Operation Latency
   - DynamoDB Request Latency

## [0.29.3] - 2024-03-27

### Changed

- Removed silence from reviewed alerts, keeping business hours only: 
  - `ApiServerReadonlyLatencyTooHigh`
  - `AWSPodIdentityWebhookErrorRateTooHigh`
  - `AWSPodIdentityWebhookLatencyTooHigh`
  - `ETCDLatencyTooHigh`
  - `KarpenterServiceDegraded`
  - `KubeletPLEGDurationTooHigh`
  - `ClusterOperatorErrorRateTooHigh`
  - `PodSchedulingDurationTooHigh`
  - `NodeConnTrackAlmostExhausted`

- Tuned alerts, still silenced:
  - `ControllerManagerReconciliationLatencyTooHigh`
  - `IRSAOperatorErrorRateTooHigh`
  - `VPAComponentUnavailable`
  - `ContainerdDiskUsage`
  - `StorageOperationsErrorRateTooHigh`
  - `KubeletRuntimeErrorRateTooHigh`

## [0.29.2] - 2024-03-26

### Removed

- Remove `PrometheusUnavailable` SLO as it is not actionnable.

## [0.29.1] - 2024-03-19

### Changed

- Add provider filter to all phoenix alerts.
- Moved `CiliumEndpointRegenerationLatencyTooHigh` alert to cabbage, disabled page alert and ticket alert.

### Removed

- Remove `KubeletStartedContainersErrorRateTooHigh` and `KubeletStartedPodsErrorRateTooHigh` alerts.

## [0.29.0] - 2024-02-27

### Changed

- Add support for pipeline field in slos so we can inhibit alerts in stable-testing installations using `cancel_if_outside_working_hours: '{{ include "workingHoursOnly" . }}'` (the single quotes are mandatory)

## [0.28.3] - 2024-02-27

### Changed

- Lower `AtlasOperatorsReconciliationError`'s objective from 99 to 95.

## [0.28.2] - 2024-02-27

### Changed

- Add `cancel_if_prometheus_agent_down` label to unsilenced API server alerts

## [0.28.1] - 2024-02-21

### Changed

- Add `cancel_if_cluster_status_updating` labels to unsilenced API server alerts

## [0.28.0] - 2024-02-14

### Added

- Add alert on API server instance availability, `ApiServerInstanceUnavailable`.

## [0.27.3] - 2024-02-06

### Changed

- Check `kubernetes` service availability in `ApiServerAvailabilityErrorRateTooHigh` alert.

## [0.27.2] - 2024-01-29

### Fixed

- Fixed missing parenthesis in `NodeConnTrackAlmostExhausted`

## [0.27.1] - 2024-01-22

### Changed

- Removed silence from ApiServerAvailabilityErrorRateTooHigh alert.

## [0.27.0] - 2024-01-16

### Added

- Add Atlas kube-builder operator reconciliation SLOs. Target is defined at 99% for now.

## [0.26.0] - 2024-01-10

### Changed

- Silence `VPAComponentUnavailable`.

## [0.25.0] - 2023-12-19

### Added

- Add conntrack exhaustion SLO.

### Changed

- Exclude `karpenter-renewer` pods from Karpenter SLO

## [0.24.0] - 2023-12-12

### Added

- Uptime alert for Karpenter

## [0.23.0] - 2023-10-04

### Removed

- Removed unneeded node role in `KubeletPLEGDurationTooHigh`.

## [0.22.0] - 2023-09-12

### Changed

- Change ownership from Atlas to Turtles for vertical pod autoscaler related alerts.
- Promote DNSServiceUnavailable, CoreDNSLatencyTooHigh and LocalDNSCacheLatencyTooHigh to 24h.

## [0.21.0] - 2023-08-25

### Added

- New DNSServiceUnavailable SLO based on DNS queries.

### Changed

- Add option to disable alerts on template.
- Disable DNS alerts for external zones.

## [0.20.0] - 2023-08-21

### Changed

- Add `cluster_type` label in template.

## [0.19.1] - 2023-08-17

### Changed

- Made the `PrometheusUnavailable` SLO only evaluate MCs' prometheuses.

## [0.19.0] - 2023-08-17

### Changed

- Move `dns` alerts from kaas/phoenix to empowerment/cabbage.
- Upgrade `PrometheusUnavailable` SLO.

### Removed

- Removed `starboard-exporter` alert.

## [0.18.0] - 2023-08-03

### Changed

- Update vpa's SLO to `VpaComponentUnavailable`.

## [0.17.0] - 2023-07-21

### Added

- Add `CoreDNSExternalDomainsLatencyTooHigh` and `LocalDNSCacheExternalDomainsLatencyTooHigh` DNS SLOs.

### Changed

- Unsilence `DNSResolutionUnavailable` and make it only page during BH.

## [0.16.0] - 2023-07-13

### Changed

- Enable Phoenix's `CoreDNSLatencyTooHigh` and `LocalDNSCacheLatencyTooHigh` SLOs.

## [0.15.0] - 2023-07-13

### Changed

- Only consider `local` DNS queries for latency SLO.

## [0.14.0] - 2023-07-12

### Changed

- Raise success threshold for `CoreDNSLatencyTooHigh` to 0.032s.

## [0.13.0] - 2023-07-12

### Changed

- Add 'silence: true' label to all phoenix's SLOs to be able to selectively enable them.
- Only use `*.local` zone to measure the latency of local DNS cache.

## [0.12.1] - 2023-07-11

### Fixed

- Added quoting to `alertLabels` to avoid validation errors on non-string-like types.

## [0.12.0] - 2023-07-11

### Changed

- Add ops recipe to DNS latency SLOs.
- Make DNS latency SLOs page on BH only.

## [0.11.0] - 2023-07-10

### Changed

- Removed kaas-phoenix-cni-latency-intranode (cilium_node_connectivity_latency_seconds dropped)

## [0.10.0] - 2023-06-26

### Added

- Add missing external labels in aggregations.

## [0.9.0] - 2023-06-22

### Changed

- Add missing dashboard and opsrecipe to Prometheus Availability SLO alert.

## [0.8.4] - 2023-06-22

### Changed

- Reduce Prometheus Availability SLO target to 75%.

### Fixed

- Fix missing cluster id for Prometheus Availability SLO alert.

## [0.8.3] - 2023-06-19

### Fixed

- Rerelease with correct version.

## [0.8.1] - 2023-06-19

### Fixed

- Fix Prometheus Availability SLO target

## [0.8.2] - 2023-06-15

### Changed

- revert kaas-slo team for the SLOs investigations and adjustments

## [0.8.1] - 2023-06-15

### Changed

- create kaas-slo team for the SLOs investigations and adjustments

## [0.8.0] - 2023-06-14

### Added

- Added `ContainerdDiskUsage` slo.

## [0.7.1] - 2023-06-08

### Changed

- Rename ticket severity from slack to notify.

## [0.7.0] - 2023-06-08

### Added

- Added support for annotation in slo definition.

## [0.6.0] - 2023-06-06

### Added

- Added `PrometheusUnavailable` slo.

## [0.5.0] - 2023-06-02

### Changed

- Allow users to add specific labels to their SLO definition.

## [0.4.1] - 2023-06-02

### Added

- Added `vpa-component-restarts` slo.

## [0.4.0] - 2023-05-10

### Changed

- Changed repo and chart name to `sloth-rules`
- Configured the repo according to GS repo's template
- added circleci jobs to push `sloth-rules` to all collections

## [0.3.0] - 2023-02-28

### Added

- Add `application.giantswarm.io/team` label to PrometheusRules.

## [0.2.0] - 2023-02-21

### Added

- Add etcd SLO.

### Changed

- Silence alerts when cluster is creating or deleting.
- Check if generated files are up to date.

### Fixed

- Fix typo in alert name.

## [0.1.0] - 2023-02-20

### Added

- Add API server SLO.
- Add CNI SLO.
- Add Controller-manager SLO.
- Add DNS SLO.
- Add Scheduler SLO.

[Unreleased]: https://github.com/giantswarm/sloth-rules/compare/v0.50.0...HEAD
[0.50.0]: https://github.com/giantswarm/sloth-rules/compare/v0.49.0...v0.50.0
[0.49.0]: https://github.com/giantswarm/sloth-rules/compare/v0.49.0...v0.49.0
[0.49.0]: https://github.com/giantswarm/sloth-rules/compare/v0.48.0...v0.49.0
[0.48.0]: https://github.com/giantswarm/sloth-rules/compare/v0.47.2...v0.48.0
[0.47.2]: https://github.com/giantswarm/sloth-rules/compare/v0.47.1...v0.47.2
[0.47.1]: https://github.com/giantswarm/sloth-rules/compare/v0.47.0...v0.47.1
[0.47.0]: https://github.com/giantswarm/sloth-rules/compare/v0.46.2...v0.47.0
[0.46.2]: https://github.com/giantswarm/sloth-rules/compare/v0.46.1...v0.46.2
[0.46.1]: https://github.com/giantswarm/sloth-rules/compare/v0.46.0...v0.46.1
[0.46.0]: https://github.com/giantswarm/sloth-rules/compare/v0.45.0...v0.46.0
[0.45.0]: https://github.com/giantswarm/sloth-rules/compare/v0.44.1...v0.45.0
[0.44.1]: https://github.com/giantswarm/sloth-rules/compare/v0.44.0...v0.44.1
[0.44.0]: https://github.com/giantswarm/sloth-rules/compare/v0.43.0...v0.44.0
[0.43.0]: https://github.com/giantswarm/sloth-rules/compare/v0.42.0...v0.43.0
[0.42.0]: https://github.com/giantswarm/sloth-rules/compare/v0.41.0...v0.42.0
[0.41.0]: https://github.com/giantswarm/sloth-rules/compare/v0.40.0...v0.41.0
[0.40.0]: https://github.com/giantswarm/sloth-rules/compare/v0.39.0...v0.40.0
[0.39.0]: https://github.com/giantswarm/sloth-rules/compare/v0.38.0...v0.39.0
[0.38.0]: https://github.com/giantswarm/sloth-rules/compare/v0.37.0...v0.38.0
[0.37.0]: https://github.com/giantswarm/sloth-rules/compare/v0.36.0...v0.37.0
[0.36.0]: https://github.com/giantswarm/sloth-rules/compare/v0.35.1...v0.36.0
[0.35.1]: https://github.com/giantswarm/sloth-rules/compare/v0.35.0...v0.35.1
[0.35.0]: https://github.com/giantswarm/sloth-rules/compare/v0.34.3...v0.35.0
[0.34.3]: https://github.com/giantswarm/sloth-rules/compare/v0.34.2...v0.34.3
[0.34.2]: https://github.com/giantswarm/sloth-rules/compare/v0.34.1...v0.34.2
[0.34.1]: https://github.com/giantswarm/sloth-rules/compare/v0.34.0...v0.34.1
[0.34.0]: https://github.com/giantswarm/sloth-rules/compare/v0.33.0...v0.34.0
[0.33.0]: https://github.com/giantswarm/sloth-rules/compare/v0.32.0...v0.33.0
[0.32.0]: https://github.com/giantswarm/sloth-rules/compare/v0.31.4...v0.32.0
[0.31.4]: https://github.com/giantswarm/sloth-rules/compare/v0.31.3...v0.31.4
[0.31.3]: https://github.com/giantswarm/sloth-rules/compare/v0.31.2...v0.31.3
[0.31.2]: https://github.com/giantswarm/sloth-rules/compare/v0.31.1...v0.31.2
[0.31.1]: https://github.com/giantswarm/sloth-rules/compare/v0.31.0...v0.31.1
[0.31.0]: https://github.com/giantswarm/sloth-rules/compare/v0.30.0...v0.31.0
[0.30.0]: https://github.com/giantswarm/sloth-rules/compare/v0.29.7...v0.30.0
[0.29.7]: https://github.com/giantswarm/sloth-rules/compare/v0.29.6...v0.29.7
[0.29.6]: https://github.com/giantswarm/sloth-rules/compare/v0.29.5...v0.29.6
[0.29.5]: https://github.com/giantswarm/sloth-rules/compare/v0.29.3...v0.29.5
[0.29.3]: https://github.com/giantswarm/sloth-rules/compare/v0.29.2...v0.29.3
[0.29.2]: https://github.com/giantswarm/sloth-rules/compare/v0.29.1...v0.29.2
[0.29.1]: https://github.com/giantswarm/sloth-rules/compare/v0.29.0...v0.29.1
[0.29.0]: https://github.com/giantswarm/sloth-rules/compare/v0.28.3...v0.29.0
[0.28.3]: https://github.com/giantswarm/sloth-rules/compare/v0.28.2...v0.28.3
[0.28.2]: https://github.com/giantswarm/sloth-rules/compare/v0.28.1...v0.28.2
[0.28.1]: https://github.com/giantswarm/sloth-rules/compare/v0.28.0...v0.28.1
[0.28.0]: https://github.com/giantswarm/sloth-rules/compare/v0.27.3...v0.28.0
[0.27.3]: https://github.com/giantswarm/sloth-rules/compare/v0.27.2...v0.27.3
[0.27.2]: https://github.com/giantswarm/sloth-rules/compare/v0.27.1...v0.27.2
[0.27.1]: https://github.com/giantswarm/sloth-rules/compare/v0.27.0...v0.27.1
[0.27.0]: https://github.com/giantswarm/sloth-rules/compare/v0.26.0...v0.27.0
[0.26.0]: https://github.com/giantswarm/sloth-rules/compare/v0.25.0...v0.26.0
[0.25.0]: https://github.com/giantswarm/sloth-rules/compare/v0.24.0...v0.25.0
[0.24.0]: https://github.com/giantswarm/sloth-rules/compare/v0.23.0...v0.24.0
[0.23.0]: https://github.com/giantswarm/sloth-rules/compare/v0.22.0...v0.23.0
[0.22.0]: https://github.com/giantswarm/sloth-rules/compare/v0.21.0...v0.22.0
[0.21.0]: https://github.com/giantswarm/sloth-rules/compare/v0.20.0...v0.21.0
[0.20.0]: https://github.com/giantswarm/sloth-rules/compare/v0.19.1...v0.20.0
[0.19.1]: https://github.com/giantswarm/sloth-rules/compare/v0.19.0...v0.19.1
[0.19.0]: https://github.com/giantswarm/sloth-rules/compare/v0.18.0...v0.19.0
[0.18.0]: https://github.com/giantswarm/sloth-rules/compare/v0.17.0...v0.18.0
[0.17.0]: https://github.com/giantswarm/sloth-rules/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/giantswarm/sloth-rules/compare/v0.15.0...v0.16.0
[0.15.0]: https://github.com/giantswarm/sloth-rules/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/giantswarm/sloth-rules/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/giantswarm/sloth-rules/compare/v0.12.1...v0.13.0
[0.12.1]: https://github.com/giantswarm/sloth-rules/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/giantswarm/sloth-rules/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/giantswarm/sloth-rules/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/giantswarm/sloth-rules/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/giantswarm/sloth-rules/compare/v0.8.4...v0.9.0
[0.8.4]: https://github.com/giantswarm/sloth-rules/compare/v0.8.3...v0.8.4
[0.8.3]: https://github.com/giantswarm/sloth-rules/compare/v0.8.1...v0.8.3
[0.8.1]: https://github.com/giantswarm/sloth-rules/compare/v0.8.2...v0.8.1
[0.8.2]: https://github.com/giantswarm/sloth-rules/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/giantswarm/sloth-rules/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/giantswarm/sloth-rules/compare/v0.7.1...v0.8.0
[0.7.1]: https://github.com/giantswarm/sloth-rules/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/giantswarm/sloth-rules/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/giantswarm/sloth-rules/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/giantswarm/sloth-rules/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/giantswarm/sloth-rules/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/giantswarm/sloth-rules/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/giantswarm/sloth-rules/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/sloth-rules/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/giantswarm/sloth-rules/compare/v0.0.0...v0.1.0
