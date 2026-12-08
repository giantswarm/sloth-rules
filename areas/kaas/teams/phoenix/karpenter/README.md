## Karpenter

This document describes the SLO for `Karpenter` on Giant Swarm workload and management clusters that run Karpenter.

## Service Overview


Karpenter deployment running on Giant Swarm workload and management clusters to provide autoscaling functionality and wider spot instances support for workloads.
## SLIs and SLOs

|Category |SLI |SLO |
|---------|:---|---:|
| Karpenter |    |    |
| Uptime | The share of scrapes in which the Karpenter controller pods of a cluster are ready | 80% |


## Clarifications and Caveats

- The SLO was set arbitrarily for now, will need to be tested in the real environments and adjusted to a reasonable value.
- The SLI covers the pods of a Deployment called `karpenter`, in the `karpenter` namespace or in `kube-system`. It depends on that name: if the Deployment is renamed, the SLI has no data. The `karpenter-taint-remover` DaemonSet is not part of it: it starts a pod with every new node, which says nothing about whether Karpenter itself is up.
- The SLI is counted per cluster, not per pod, so that a pod with only a few scrapes (new, short-lived, or reported again after a kube-state-metrics restart) cannot dominate the ratio. The alert has no `pod` label.
- Clusters whose `karpenter` Deployment is younger than one hour are skipped.
- A controller pod that is not ready counts as an error. A controller that is gone entirely (pods pending, scaled to zero, Deployment deleted) reports nothing, so the SLI has no data and the alert does not fire.
- With an objective of 80% the page alert cannot fire, its burn-rate thresholds are above an error ratio of 1. The ticket alert fires after about 14 hours (sooner on clusters with less than three days of data) with no ready controller pod, or after more than a day with one of two pods not ready, and only during working hours.
