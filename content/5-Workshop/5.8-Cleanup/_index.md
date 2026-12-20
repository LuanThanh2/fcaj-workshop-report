---
title: "Cleanup and cost control"
date: 2026-12-20T00:00:00+07:00
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

### Inventory before cleanup

Proceed only after deciding to end the demo and confirming ownership. The commands below are read-only. Save evidence, protect required data and verify the account before each stage.

```bash
kubectl config current-context
kubectl -n default get ingress,svc,deploy
terraform -chdir="$DATA" state list
terraform -chdir="$EKS" state list
terraform -chdir="$VPC" state list
```

1. **Stage 05.** Remove the lab Ingress from the default namespace. Wait until its ALB, listeners and target groups disappear in EC2. Keep the controller running through this step. Remove the applied application manifests, then both SecretProviderClass objects. Keep the shared namespace.
2. **Stage 04.** Review `terraform plan -destroy -var-file=lab.tfvars` in the correct directory only when removing the entire stack. Check the impact on the table, queue, cache and databases. Inspect final snapshot names in c6 and c9. For a conflict, choose a unique name and confirm the updated Terraform configuration is recorded before deleting the DB. Preserve existing snapshots. Review manually created secrets separately.
3. **Stage 03.** Remove lab Helm releases and add-ons while the EKS API is reachable. Check node groups, instances and EBS volumes, then the EKS cluster. When changing one feature flag at a time, preserve the other switches and inspect each plan.
4. **Stage 02.** After DBs, ALB and EKS release their network interfaces, review removal of NAT, Elastic IP, endpoints and the dedicated network. Verify NAT deletion and address release.
5. **Stage 01.** Retain the S3 backend while stacks depend on it. Before retiring the bucket or its versions, plan how to preserve and migrate remaining state.

**Final check.** Review chargeable resources, retained snapshots and Cost Explorer once reporting catches up. Stopping an EC2 instance manually can trigger replacement by the managed group.

[EKS cluster deletion](https://docs.aws.amazon.com/eks/latest/userguide/delete-cluster.html) · [RDS deletion and snapshots](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html)
