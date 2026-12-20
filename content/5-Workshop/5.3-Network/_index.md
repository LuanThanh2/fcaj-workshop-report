---
title: "Stages 01–02 · State and VPC"
date: 2026-12-20T00:00:00+07:00
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### 01 · Choose the correct starting point

**Existing managed bucket.** Check the name, region and key in `c1-versions.tf`. Stop if Terraform unexpectedly requests migration or backend replacement. Run the checks below, then go to stage 02 when the existing plan matches.

**Fresh environment in an isolated copy.** The checked-in backend names a specific bucket. Before the first init, temporarily omit just the `backend "s3"` block in the clean copy of stage 01. Keep the provider and version settings. The initial run uses local state.

```bash
cd "$BOOT" || exit 1
terraform init
terraform validate
terraform plan
```

For a fresh deployment check for the bucket, versioning, SSE-S3 and Block Public Access. Create them and read the physical bucket name.

```bash
terraform apply
terraform output -raw tfstate_bucket_id
```

Restore the backend with this name, key `bootstrap/dev/terraform.tfstate`, region `us-east-1`, `encrypt = true` and `use_lockfile = true`. Only approve copying after checking that the destination key is empty or safe to use.

```bash
terraform init -migrate-state
terraform state list
terraform plan
```

Check the object in S3 and verify the plan. Protect backup state. Update the bucket name in stages 02–04 c1 files, stage 03 `c3_remote-state.tf` and stage 04 `local.state_bucket` in c4.

### 02 · Networking

For a new deployment leave `imports.tf` out of the runnable copy. The old route ID belongs to another VPC. For an existing deployment check the actual route and state before changing imports. See [Terraform import](https://developer.hashicorp.com/terraform/language/import).

Confirm `enable_nat_gateway = true` in `lab.tfvars` for node egress. S3 and DynamoDB endpoints cover only those services.

```bash
cd "$VPC" || exit 1
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -var-file=lab.tfvars
```

Proceed once the plan matches the intended changes and keeps required networks intact.

```bash
terraform apply -var-file=lab.tfvars
terraform output -json private_subnet_ids | jq length
```

**Verification.** VPC Console → Resource map shows three public and three private subnets across three AZs. The public default route points to the IGW. The private route table has a NAT default route, two same-region prefix list routes to gateway endpoints and a local route. The subnet count must return 3.

[S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) · [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)

With `use_lockfile = true`, Terraform locks state on S3. The DynamoDB `Items` table in stage 04 stores shopping carts.
