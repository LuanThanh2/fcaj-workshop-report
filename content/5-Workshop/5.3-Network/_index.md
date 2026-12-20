---
title: "S3 backend and VPC"
date: 2026-12-20T00:00:00+07:00
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### Step 1. Find the Terraform state bucket

Open a terminal in `01_remote_backend_s3bucket/terraform-manifests` and check `c2-variables.tf`. The defaults are `dev` and `us-east-1`, so this directory does not need an additional `.tfvars` file.

Open [Amazon S3](https://s3.console.aws.amazon.com/s3/buckets). Select **General purpose buckets** on the left and enter `tfstate` in Find buckets by name.

![Select General purpose buckets and search by name](../../../static/images/5-Workshop/retail-store/guide-buckets.png)

Terraform stores its record of the infrastructure here. Later we will read this state to retrieve the VPC ID and subnet list when creating the EKS cluster.

If stage 01 already has a bucket, compare the name, Region and state key with `c1-versions.tf`. Review the plan before proceeding. Stop if Terraform unexpectedly proposes creating another bucket or migrating state.

{{< lab-commands "existing" "Check the existing bucket" >}}

<details>
<summary>Starting from scratch? Open the instructions for a new bucket</summary>

1. In a clean copy, open 01 → terraform-manifests. Temporarily remove only the `backend "s3"` block in `c1-versions.tf`. The first run stores state locally because the bucket does not exist yet.
2. Compare the plan with the resources in `c3-s3bucket.tf`.

{{< lab-commands "bucket" "Review the S3 plan" >}}

3. Once the plan matches, create the bucket and note the name returned by Terraform. Use the search field shown above to find it.

{{< lab-commands "create" "Create the bucket and retrieve its name" >}}

</details>

### Step 2. Check versioning and encryption

Select the bucket in the results and open **Properties**.

1. Under Bucket Versioning, look for Enabled to confirm that earlier state versions are retained.
2. Scroll to Default encryption. Read the highlighted Encryption type. This bucket uses SSE-S3.

![The Encryption type field identifies S3-managed encryption keys](../../../static/images/5-Workshop/retail-store/guide-encrypt.png)

Next, open **Permissions → Block public access**. All four settings should be on.

### Step 3. Move state to S3

For a new bucket, back up the local state and confirm that the destination key is empty. Restore the backend inside the `terraform` block and replace `YOUR_STATE_BUCKET` with the real name. Check the source and destination before confirming the copy.

{{< lab-commands "backend" "Configure the backend and migrate state once" >}}

Open **S3 → Objects → bootstrap → dev**. Look for `terraform.tfstate` and confirm that the next plan reports No changes.

Record the bucket name. The remaining Terraform directories share this bucket and each uses its own state key.

<details>
<summary>Where do the other stages find state?</summary>

| Stage | State key |
| --- | --- |
| 01 | `bootstrap/dev/terraform.tfstate` |
| 02 | `vpc/dev/terraform.tfstate` |
| 03 | `eks/dev/terraform.tfstate` |
| 04 | `retail-persistent-endpoints/dev/terraform.tfstate` |

Keys appear as each stage writes its state. The `use_lockfile` option enables [Terraform state locking on S3](https://developer.hashicorp.com/terraform/language/backend/s3).

</details>

### Step 4. Create the VPC and locate the six subnets

In the terminal, switch to `02_VPC_terraform_manifests`. Check these files before running Terraform.

1. In `c1-versions.tf`, set `bucket` to the name confirmed in step 3 and keep `key = "vpc/dev/terraform.tfstate"`.
2. In `terraform.tfvars`, check `vpc_cidr = "10.0.0.0/16"`. This file sets `enable_nat_gateway = false` by default.
3. In `lab.tfvars`, check `enable_nat_gateway = true`. The `-var-file=lab.tfvars` option gives this value precedence and enables the NAT gateway for the lab.
4. For a new VPC, move `imports.tf` outside the lab directory because it references a route in the original VPC.

{{< lab-commands "vpc" "Create the network and get the VPC ID" >}}

In the [VPC Console](https://console.aws.amazon.com/vpc/home?region=us-east-1), select **Your VPCs → dev-vpc → Resource map**. Each zone in the Subnets column contains one public and one private subnet.

![Three pairs of subnets in us-east-1a, us-east-1b and us-east-1c](../../../static/images/5-Workshop/retail-store/guide-vpc-map.png)

This image shows the initial public subnet associations. Next, we check the network after the private route table has been attached.

### Step 5. Check outbound routes

Select **Internet gateways** on the left. Find dev-igw and check that its state is Attached.

![Internet gateways and the Attached state for dev-igw](../../../static/images/5-Workshop/retail-store/guide-igw2.png)

Select **Route tables**. Check Explicit subnet associations for the two highlighted rows. Each should show 3 subnets.

![The private and public route tables each have three subnets](../../../static/images/5-Workshop/retail-store/guide-vpc-routes.png)

Choose **dev-public-rt → Routes**. The `0.0.0.0/0` route points to the internet gateway. The local route for `10.0.0.0/16` still carries traffic between subnets inside the VPC.

![The default route to the internet gateway is Active](../../../static/images/5-Workshop/retail-store/guide-public-route.png)

Return to **dev-private-rt → Routes**. Check that the default route points to the NAT gateway. Under NAT gateways, wait for Available. Under Endpoints, verify that both the S3 and DynamoDB gateway endpoints use the private route table.

With networking ready, we can [create the EKS cluster](../5.4-EKS/_index.md) in the three private subnets.
