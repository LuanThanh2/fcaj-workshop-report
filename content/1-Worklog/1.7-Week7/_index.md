---
title: "Week 7 Worklog"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Following a request through Kubernetes** · 09/11/2026 – 15/11/2026

### Week 7 objectives

- Read a manifest and connect each Deployment to its Pods and Service.
- Explain how the UI finds a backend after a Pod IP changes.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon | **Pods and worker nodes**<br>Trace how the scheduler selects a node for a Pod. Consider a cluster with an active control plane and no worker nodes. | 09/11/2026 | 09/11/2026 | [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)<br>[Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/) |
| Tue | **Deployments and ReplicaSets**<br>Read the replica count and trace how a Deployment maintains it. Compare replacing a Pod with restoring application data. | 10/11/2026 | 10/11/2026 | [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) |
| Wed | **Selecting Pods by label**<br>Match a Service selector to the Pod template labels. Trace port 80 to the named target port that resolves to container port 8080. | 11/11/2026 | 11/11/2026 | [Service](https://kubernetes.io/docs/concepts/services-networking/service/) |
| Thu | **Name resolution**<br>Use a request to `http://catalog` to distinguish the DNS response from the forwarding rules that kube-proxy installs for a Service. | 12/11/2026 | 12/11/2026 | [Kubernetes DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)<br>[Service](https://kubernetes.io/docs/concepts/services-networking/service/) |
| Fri | **External access**<br>Map the relationship between Ingress, Service and Pod. Identify the next checks when a hostname exists but the application is unavailable. | 13/11/2026 | 13/11/2026 | [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)<br>[Readiness probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/) |

### Week 7 outcomes

- I learned to check the Service name, labels and target port before investigating application code. I can use EndpointSlices and readiness probes to identify missing backends.
- I distinguished application replicas from data replication. The Deployment replica count describes how many Pods it should maintain.
