---
title: "Week 11 Worklog"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Parts 01–02 · Storing state in S3 and deploying the VPC** · 07/12/2026 – 13/12/2026

### Week 11 objectives

- Create an S3 backend with separate state files for each infrastructure configuration.
- Deploy six subnets through a Terraform module and verify their outbound routes.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon | **Environment setup**<br>Review the AWS CLI configuration on Fedora, choose `us-east-1` and the `dev` environment, and identify shared naming inputs. | 07/12/2026 | 08/12/2026 | [terraform init](https://developer.hashicorp.com/terraform/cli/commands/init)<br>[Input variables](https://developer.hashicorp.com/terraform/language/values/variables) |
| Wed | **Backend design**<br>Choose distinct keys for the bootstrap and VPC states. Plan how to create the bucket before moving its own state to S3. | 09/12/2026 | 09/12/2026 | [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) |
| Thu | **Part 01 · Bucket creation**<br>Define the input variables, a random suffix for the bucket name and the `tfstate_bucket_id` output. Compare the bucket name with its Name tag. | 10/12/2026 | 10/12/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)<br>[Outputs](https://developer.hashicorp.com/terraform/language/values/outputs) |
| Fri | **S3 settings**<br>Enable versioning, SSE-S3 and all four Block Public Access settings in `c3-s3bucket.tf`. Check the Properties and Permissions tabs in the console. | 11/12/2026 | 11/12/2026 | [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)<br>[S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| Sat | **State migration and part 02**<br>Use `terraform init -migrate-state` for the bootstrap configuration and enable `use_lockfile`. Select three Availability Zones and calculate subnet ranges with `cidrsubnet`. | 12/12/2026 | 12/12/2026 | [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)<br>[cidrsubnet](https://developer.hashicorp.com/terraform/language/functions/cidrsubnet) |
| Sun | **Network verification**<br>Check the six subnets in the VPC resource map. Move default routes into separate resources and import the existing public route. Enable the NAT gateway through `lab.tfvars` and expose subnet IDs for EKS. | 13/12/2026 | 13/12/2026 | [Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)<br>[NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) |

### Week 11 outcomes

- Parts 01 and 02 use one bucket with separate state keys. I checked the bucket name with `terraform output -raw tfstate_bucket_id`.
- The VPC uses `10.0.0.0/16`. Public subnets use indices 0, 1 and 2, and private subnets use indices 10, 11 and 12. Each subnet has a `/24` prefix.
- I resolved a plan that proposed creating an existing route. Importing it let Terraform track the route at its new resource address.
