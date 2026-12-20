---
title: "Week 12 Worklog"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**Parts 03–05 · Provisioning EKS, configuring data services and deploying the UI** · 14/12/2026 – 19/12/2026

### Week 12 objectives

- Provision EKS in the existing VPC and inspect its system components in K9s.
- Provision the data services for four backends and start deploying Retail Store to Kubernetes.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon | **Part 03 · VPC integration**<br>Read the VPC and subnet IDs from part 02. Tag the public and private subnets so the controller can distinguish internet-facing and internal load balancer locations. | 14/12/2026 | 14/12/2026 | [Remote state](https://developer.hashicorp.com/terraform/language/state/remote-state-data)<br>[ALB on EKS](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html) |
| Tue | **Cluster and worker nodes**<br>Separate control plane and node IAM roles. Restrict the public API endpoint to administrator IPs. Launch one On-Demand node and two Spot nodes in private subnets, then check their Ready status in K9s. | 15/12/2026 | 15/12/2026 | [Managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html)<br>[kubeconfig](https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html) |
| Wed | **Add-ons and connectivity**<br>Install the Pod Identity Agent and AWS Load Balancer Controller. Configure Helm and Kubernetes providers to run `aws eks get-token`. Check allowed IPs and refresh kubeconfig after recreating the cluster. | 16/12/2026 | 16/12/2026 | [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)<br>[ALB on EKS](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html) |
| Thu | **Storage and credentials**<br>Check the EBS CSI driver, Secrets Store CSI Driver and AWS Secrets and Configuration Provider (ASCP). Read VPC and EKS outputs for part 04. | 17/12/2026 | 17/12/2026 | [ASCP & EKS](https://docs.aws.amazon.com/eks/latest/userguide/manage-secrets.html)<br>[EKS add-ons](https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.html) |
| Fri | **Part 04 · Catalog database**<br>Create a DB subnet group and allow TCP 3306 from the EKS security group. Use `ephemeral` and `password_wo` for the RDS password. Associate the Catalog role with the `catalog` service account using Pod Identity. | 18/12/2026 | 18/12/2026 | [RDS in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)<br>[Sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) |
| Sat | **Regional restrictions and data services**<br>After an SCP denied access in Oregon, place the Items table in `us-east-1` with EKS. Associate S3 and DynamoDB gateway endpoints with the private route table. Check Redis for Checkout and PostgreSQL and SQS for Orders. | 19/12/2026 | 19/12/2026 | [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)<br>[DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |
| Sat | **Part 05 · UI deployment**<br>Prepare the two SecretProviderClass manifests for Catalog and Orders. Check the context after kubectl tried localhost:8080. Apply the UI service account, ConfigMap, Deployment and Service in the default namespace. | 19/12/2026 | 19/12/2026 | [ASCP & EKS](https://docs.aws.amazon.com/eks/latest/userguide/manage-secrets.html)<br>[Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) |

### Week 12 outcomes

- I observed three Ready workers and checked CoreDNS, `aws-node` and `kube-proxy` in `kube-system`. I accounted for system Pods on each worker when estimating application capacity.
- Part 04 provided the MySQL, Redis and PostgreSQL endpoints, the DynamoDB table name and SQS queue details. I matched those outputs to the application ConfigMaps.
- By 19 December, I had created the UI resources. The next checks were to connect all four backends, access the storefront through Ingress and verify a sample order against the stored data.
