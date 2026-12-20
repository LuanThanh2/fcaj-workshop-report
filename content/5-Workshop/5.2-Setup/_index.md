---
title: "Preparing the account and source"
date: 2026-12-20T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### Keep one Bash session open

Use the lab's own `devops-on-aws` stages 01–05, Terraform 1.12 or later, AWS CLI v2, a compatible kubectl, jq, curl and Python 3. K9s is optional. The upstream AWS repository contains application code. These paths refer to the separate lab infrastructure. Adjust `LAB` if using a different working copy.

```bash
export AWS_REGION=us-east-1
export LAB="$HOME/Cloud/Workshop/devops-on-aws"
export BOOT="$LAB/01_remote_backend_s3bucket/terraform-manifests"
export VPC="$LAB/02_VPC_terraform_manifests"
export EKS="$LAB/03_EKS_terraform-manifests_with_addons"
export DATA="$LAB/04_AWS_Data_Plane_terraform-manifests"
export APP="$LAB/05_RetailStore_k8s_manifests_with_Data_Plane"
export CLUSTER=retail-dev-eksdemo1
export KUBECONFIG="$HOME/.kube/$CLUSTER.yaml"
terraform version
aws --version
aws sts get-caller-identity
kubectl version --client
for dir in "$BOOT" "$VPC" "$EKS" "$DATA" "$APP"; do
  test -d "$dir" || printf 'Missing directory %s\n' "$dir"
done
for cmd in jq curl python3 bash; do command -v "$cmd"; done
```

Confirm the intended lab account and permissions to provision resources, pass IAM roles and manage EKS. Mask account IDs, ARNs and IPs in screenshots. Verify that the configured EKS version is supported in this region. For a new account start with clean source files, excluding old state, caches, saved plans and credentials. Preserve the original environment.

**Budget.** One On-Demand and three Spot instances plus dependencies have an estimated cost of USD 1.27 for 4 hours or USD 223.48 for 730 hours. Spot is assumed at USD 0.010 per instance-hour. Provisioning time, retained snapshots and resources left running can add charges. Use the [AWS Pricing Calculator](https://calculator.aws/) to estimate costs for your session.

**Checkpoint.** Verify the account, region and five paths. Subsequent apply commands can incur charges. Review each plan before confirming.
