---
title: "Stage 03 · EKS and Pod permissions"
date: 2026-12-20T00:00:00+07:00
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

### Cluster and worker nodes

Set `admin_ipv4s` in `terraform.tfvars` to the approved public administrator IPv4 addresses. C7 appends /32. Check the cluster name built from division, environment and short name. Stage 05 `verify.sh` expects the context `retail-dev-eksdemo1`.

For a **new lab**, enable `enable_eks_cluster`, `enable_ondemand_nodegroup` and `enable_spot_nodegroup` and set `spot_desired_size = 3` in `lab.tfvars`. Initially use `enable_eks_addons = false` to check the API before Helm installation. **Keep existing add-ons enabled** on an active cluster to avoid unintended removals.

```bash
cd "$EKS" || exit 1
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -var-file=lab.tfvars
```

Check the private node groups and review any replacements before confirming.

```bash
terraform apply -var-file=lab.tfvars
aws eks update-kubeconfig --region "$AWS_REGION" --name "$CLUSTER" \
  --alias "$CLUSTER" --kubeconfig "$KUBECONFIG"
kubectl config current-context
kubectl get nodes -L eks.amazonaws.com/capacityType
```

Compare EKS Console → Clusters → Compute with K9s `:nodes`. The demo requests one On-Demand and three Spot instances. Spot capacity is variable. On an existing, correctly provisioned cluster, only refresh kubeconfig and run the checks.

### Add-ons

For the new cluster, set `enable_eks_addons = true` and preserve the other switches. Review the plan before applying.

```bash
terraform plan -var-file=lab.tfvars
terraform apply -var-file=lab.tfvars
kubectl -n kube-system get deploy,ds,pods
kubectl get csidriver
kubectl get nodes -o custom-columns='NAME:.metadata.name,PODS:.status.allocatable.pods'
```

Check CoreDNS, aws-node, kube-proxy, Pod Identity Agent, Load Balancer Controller, EBS CSI and Secrets Store CSI with ASCP. EBS CSI is installed for the lab. Orders uses RDS and the five application deployments do not require persistent volume claims.

**Troubleshooting.** For `localhost:8080` check context and KUBECONFIG. For `no such host` compare the endpoint against EKS and inspect DNS. For timeouts verify the network and approved /32. Providers in c12 get the endpoint and CA from Terraform. K9s reads kubeconfig. Check `kubectl describe pod` and Events for Pending reasons before scaling.

[Kubeconfig](https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html) · [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

[EKS architecture and budget](../../2-proposal/) · [Check Pod capacity](../5.7-verify/)
