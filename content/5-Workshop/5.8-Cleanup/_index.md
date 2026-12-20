---
title: "Clean up resources"
date: 2026-12-20T00:00:00+07:00
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

### Why remove the application first?

The controller in EKS must still be running when we delete the Ingress so it can remove the load balancer. Terraform needs access to S3 state throughout cleanup. We therefore work backwards from stage 05 to 01.

![Remove the Ingress and ALB, data services, EKS and VPC before reviewing S3 state](../../../static/images/5-Workshop/retail-store/guide-cleanup-en.svg)

> **Wait until the demo is over.** The commands below delete resources. Save evidence, back up data and verify the account, Region, cluster and ownership of every resource first. Review each plan before entering `yes`.

Run the cleanup commands from `05_RetailStore_k8s_manifests_with_Data_Plane`. Each `-chdir` option selects the Terraform folder for that step.

{{< lab-commands "inventory" "Inventory the resources before deleting anything" >}}

### Step 1. Remove the public entry point and application

If we created the alarm in section 5.7, open **CloudWatch → Alarms** and remove only retail-ui-unhealthy. Leave shared SNS topics in place.

{{< lab-commands "unalb" "Delete the store Ingress" >}}

Open **EC2 → Load Balancers** and **Target Groups**. Wait for retail-store-http-ip-mode and its target group to disappear. If they remain, keep EKS and NAT running while inspecting Ingress events and controller logs.

Then remove all five services and the secret provider configuration. Keep the default namespace.

{{< lab-commands "unapp" "Remove the components deployed in stage 05" >}}

### Step 2. Back up and remove the data services

Under **RDS → Snapshots → Manual**, look for `retail-dev-catalog-final-01` and `retail-dev-orders-final-01`. Both DBs require a final snapshot in the current configuration.

If a name already exists, set a unique `final_snapshot_identifier` in the corresponding `c6_04` or `c9_03` file. Run a normal stage 04 plan and apply with `lab.tfvars` to record the change before deletion. Stop if the plan would unexpectedly replace a DB.

Back up any required DynamoDB, Redis and SQS data separately. Check the proposed deletions before confirming.

{{< lab-commands "checkdb" "Preview stage 04 deletions" >}}

{{< lab-commands "undb" "Remove stage 04 resources after review" >}}

Check that both DBs, the cache, `Items` table and queue are gone. We created retailstore-db-secret-1 manually. Schedule deletion only after all consumers have stopped using it.

### Step 3. Remove add-ons before deleting EKS

In 03 → lab.tfvars, disable only `enable_eks_addons`. Keep the cluster and both node groups running until Helm has finished removing the add-ons.

{{< lab-commands "unaddons" "Review and uninstall add-ons" >}}

{{< lab-commands "uneks" "Review the plan and delete the cluster and both node groups" >}}

Open **EKS → Clusters** and **EC2 → Instances**. Check that the cluster and lab instances have been removed. Review **EC2 → Volumes** for leftover disks.

### Step 4. Remove networking and check the Elastic IP

Before removing the network, choose **VPC → Elastic IPs → Tags**. Note the address with the Name and Project tags shown below.

![The dev-nat-eip and retail-store tags identify the lab Elastic IP before cleanup](../../../static/images/5-Workshop/retail-store/guide-eip.png)

Wait for services to release their network interfaces and confirm that no other project uses the VPC.

{{< lab-commands "unvpc" "Remove the VPC and networking resources from stage 02" >}}

Return to Elastic IPs to confirm the address has been released. Check NAT gateways and Endpoints as well.

### Step 5. Review retained resources

- In S3, keep the bucket while Terraform uses the state. When retiring the entire project, back up and migrate stage 01 state to another backend before handling the bucket and object versions.
- In Billing and Cost Management, review retained snapshots, EBS volumes and secrets. Check **Cost Explorer** after billing data updates.

The demo URL stops working after ALB removal. The [recorded test results](../5.7-Verify/_index.md) remain available.
