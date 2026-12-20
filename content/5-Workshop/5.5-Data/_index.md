---
title: "Configure data services"
date: 2026-12-20T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### Step 1. Prepare the database credentials

We need two databases. Catalog reads products from MySQL, and Orders saves purchases in PostgreSQL. The two services share one secret in this lab.

1. Open [AWS Secrets Manager](https://console.aws.amazon.com/secretsmanager/home?region=us-east-1) in Northern Virginia. Choose **Store a new secret → Other type of secret**.
2. Under Key/value pairs, add `username` and `password`. Match the username to `local.catalog_db_username` in stage 04's `c6_03` file. Generate a random password accepted by both engines.
3. Choose **Next**, enter retailstore-db-secret-1 and select **Store**. If it already exists, check its name and keys before reusing it. Keep values out of screenshots.

### Why do we read the secret twice?

![Terraform uses the secret during RDS creation. ASCP and CSI provide credentials at Pod startup](../../../static/images/5-Workshop/retail-store/guide-secret-en.svg)

- During database creation, Terraform reads the password temporarily and passes it to RDS through `password_wo`.
- At application startup, ASCP retrieves the secret using each service's permissions. When a Pod mounts its volume, the CSI driver synchronizes credentials to `catalog-db` and `orders-db`.

### Step 2. Create the data stores

Open a terminal in `04_AWS_Data_Plane_terraform-manifests`. Use the bucket name confirmed in [section 5.3](../5.3-Network/_index.md) so Terraform reads the VPC and EKS cluster we just created.

| File | What to check |
| --- | --- |
| `c1_versions.tf` | Set `bucket` for the data services state. Keep `key = "retail-persistent-endpoints/dev/terraform.tfstate"`. |
| `c4_datasources_and_locals.tf` | Set `state_bucket` to the same bucket name. The `c3_01_vpc_remote_state.tf` and `c3_02_eks_remote_state.tf` files use it to read the VPC and EKS states. |
| `terraform.tfvars` | Match `aws_region`, `environment_name` and `business_division` to the EKS configuration. This workshop uses `us-east-1`, `dev` and `retail`, respectively. |
| `lab.tfvars` | Check that all five flags in the template are `true` to create MySQL, DynamoDB, Redis, PostgreSQL and SQS. |

Review the plan to confirm that both DBs are Single-AZ, have 20 GiB each and have public access disabled. Make sure no other environment owns the resource names.

{{< lab-commands "stores" "Review the configuration and data store plan" >}}

{{< lab-commands "roles" "Apply the plan and list Pod Identity associations" >}}

#### Check the two Amazon RDS databases

In the AWS Console, open **Aurora and RDS → Databases**. Find mydb3 for Catalog and orders-postgres-db for Orders. When both show Available, we can check the connection settings.

![Both Retail Store databases show Available on the Databases page](../../../static/images/5-Workshop/retail-store/guide-rds-instances.png)

Choose **mydb3 → Connectivity & security**. Under Connect using, choose Endpoints and expand Additional configurations. Check that the VPC is dev-vpc and Publicly accessible is No.

![The MySQL instance belongs to the lab VPC and public access is disabled](../../../static/images/5-Workshop/retail-store/guide-rds-private.png)

Repeat the check for orders-postgres-db. Both services connect from within the VPC.

#### Find the cart table in DynamoDB

Open **DynamoDB → Tables** and find Items. Check for Active under Status and id (S) under Partition key. The S indicates a string key.

![The Tables menu and the active Items table with its id partition key](../../../static/images/5-Workshop/retail-store/guide-dynamodb-items.png)

Open **Items → Indexes**, scroll to Global secondary indexes and find idx_global_customerId. Carts uses this index to look up a customer's cart items by customer ID.

![The active idx_global_customerId index uses customerId as its partition key](../../../static/images/5-Workshop/retail-store/guide-dynamodb-gsi.png)

#### Check session storage and the queue

- In ElastiCache, locate retail-dev-checkout-redis. Wait for the Redis OSS node to become Available before starting Checkout.
- In **SQS → Queues**, find retail-dev-orders-queue in Northern Virginia. We will check this queue again after placing an order.

### Step 3. Check access from EKS

Under **EC2 → Security Groups**, choose retail-dev-rds-mysql-sg and open **Inbound rules**. Find TCP 3306. The Source should match the Cluster security group we noted in [section 5.4](../5.4-EKS/_index.md).

This allows the node running Catalog to connect to MySQL. Check PostgreSQL 5432 and Redis 6379 in the same way.

Next, open **EKS → Clusters → retail-dev-eksdemo1 → Access**. Under Pod Identity associations, look for `catalog`, `carts` and `orders` in the `default` namespace. We can create these IAM associations before deploying Pods.

### Step 4. Point each service to its data store

When a shopper adds a car to the cart, Carts needs to find the Items table. The screenshot shows what to look for on Topology once the application is running.

![Carts using DynamoDB and the Items table during the lab](../../../static/images/5-Workshop/retail-store/guide-cart-table.png)

{{< lab-commands "config" "Read connection details and resource names from Terraform" >}}

Open 05 → 02_RetailStore_Microservices. Compare the four configuration files with the outputs and update them as needed.

<details>
<summary>Which values go in each file?</summary>

| File | Value |
| --- | --- |
| `01_catalog/05_catalog_mysql_externalname_service.yaml` | Set `spec.externalName` to the MySQL hostname without a port. Catalog uses `catalog-mysql:3306`. |
| `02_cart/02_cart_configmap.yaml` | Follow `cart_configmap_yaml`. Use `Items` in `us-east-1`, disable table creation and leave the endpoint empty. |
| `03_checkout/02_checkout_configmap.yaml` | Set `RETAIL_CHECKOUT_PERSISTENCE_REDIS_URL` to `redis://HOST:6379`. |
| `04_orders/02_orders_configmap.yaml` | Use the PostgreSQL endpoint with `:5432`, database `ordersdb` and the queue name for `RETAIL_ORDERS_MESSAGING_SQS_TOPIC`. |

</details>

If a database was recreated, retrieve its new address before [deploying the application](../5.6-App/_index.md).
