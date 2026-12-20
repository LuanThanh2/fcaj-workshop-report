---
title: "Stage 04 · Connecting data services"
date: 2026-12-20T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### Prepare database credentials

In us-east-1, go to Secrets Manager → Store a new secret → Other type of secret. Check `c6_03_catalog_rds_mysql_credentials.tf` first. The lab expects `retailstore-db-secret-1` with `username` and `password`. Match `username` to `local.catalog_db_username` and generate a password supported by both database engines. If the secret exists, check access and the name first. Avoid overwrites. Keep credentials out of screenshots and Git.

Enable the five stage 04 `lab.tfvars` switches for Catalog, Carts, Checkout, PostgreSQL and SQS. Verify the EKS remote state corresponds to the current cluster.

```hcl
enable_catalog_rds     = true
enable_cart_dynamodb   = true
enable_checkout_redis  = true
enable_orders_postgres = true
enable_orders_sqs      = true
```

```bash
cd "$DATA" || exit 1
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -var-file=lab.tfvars
```

Review the plan and charges. Both RDS instances are Single-AZ with 20 GiB each in private DB subnets. Check `publicly_accessible = false`. Database security groups admit the EKS security group on the corresponding ports for MySQL 3306, Redis 6379 and PostgreSQL 5432.

```bash
terraform apply -var-file=lab.tfvars
terraform output -raw catalog_rds_endpoint
terraform output -raw checkout_redis_endpoint
terraform output -raw orders_rds_postgresql_endpoint
terraform output -raw orders_rds_postgresql_db_name
terraform output -raw orders_sqs_queue_name
terraform output -raw cart_configmap_yaml
aws eks list-pod-identity-associations --cluster-name "$CLUSTER" \
  --region "$AWS_REGION" --namespace default --query 'associations[].serviceAccount'
```

Compare the following values under stage 05 `02_RetailStore_Microservices`. The PostgreSQL endpoint includes its port. Carts uses the AWS SDK regional endpoint. Leave the endpoint override empty.

| Service | Target file | Value |
| --- | --- | --- |
| Catalog | `01_catalog/05_catalog_mysql_externalname_service.yaml` | `catalog_rds_endpoint` |
| Carts | `02_cart/02_cart_configmap.yaml` | `cart_configmap_yaml` · Items · us-east-1 |
| Checkout | `03_checkout/02_checkout_configmap.yaml` | `redis://<host>:6379` |
| Orders | `04_orders/02_orders_configmap.yaml` | `<host>:5432` · ordersdb · `orders_sqs_queue_name` |

**Checkpoint.** RDS and Redis are Available, Items is Active, the queue exists and associations match `catalog`, `carts` and `orders`. An association can precede a ServiceAccount. Recheck after cluster replacement. Terraform reads credentials ephemerally during provisioning. ASCP supplies them when the Pod mounts the volume.

[Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/create_secret.html) · [Pod Identity association](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-association.html)

In EC2 → Security Groups, open the RDS MySQL inbound rules. `security_group_id` identifies the group receiving the rule. `referenced_security_group_id` identifies its allowed source group. Verify the source group is attached to the node network interface in this lab.

[Check the cart and order data in step 5.7](../5.7-verify/)
