---
title: "Week 8 Worklog"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Designing an Amazon EKS cluster for the lab** · 16/11/2026 – 22/11/2026

### Week 8 objectives

- Identify which parts of EKS AWS manages and which settings the lab needs.
- Choose an initial node count and consider the effect of a Spot interruption.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon | **Control plane access**<br>Review the Kubernetes API endpoint, certificate and kubeconfig context. Distinguish the local kubectl client from the EKS API server. | 16/11/2026 | 16/11/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)<br>[kubeconfig](https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html) |
| Tue | **EC2 capacity**<br>Compare an all-On-Demand design with a mix of On-Demand and Spot nodes. Identify the private subnets for worker nodes. | 17/11/2026 | 17/11/2026 | [Managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html) |
| Wed | **Spot group limits**<br>Examine minimum, desired and maximum node counts. Consider a traffic increase in a cluster with no node autoscaler. | 18/11/2026 | 18/11/2026 | [Managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html) |
| Thu | **Pod capacity**<br>List system Pods that run on each node. Compare the Pod count limit with the remaining CPU and memory. | 19/11/2026 | 19/11/2026 | [EKS add-ons](https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.html)<br>[Pod resources](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) |
| Fri | **Workload permissions**<br>Examine how EKS Pod Identity associates a service account with an IAM role. Review what the load balancer controller needs to reconcile an Ingress. | 20/11/2026 | 20/11/2026 | [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)<br>[ALB on EKS](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html) |

### Week 8 outcomes

- I chose one On-Demand node and two Spot nodes for the initial lab. Rescheduling after an interruption depends on capacity on the remaining nodes.
- I learned to check both available Pod slots and resource requests. Raising the maximum size allows the group to grow, but a scaling mechanism must decide when to do so.
