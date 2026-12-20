---
title: "Proposal"
date: 2026-12-20T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Deploying a Microservices Application on Amazon EKS

### 1. Executive summary

An online store regularly updates its storefront and product catalog. Developers need to release a change to one service while keeping the others on their current versions. When rebuilding the environment, operators also need to ensure that each service has the correct database connection and access permissions.

We propose deploying a microservices application on Amazon Elastic Kubernetes Service (Amazon EKS). The [AWS Retail Store Sample App](https://github.com/aws-containers/retail-store-sample-app) has five services. UI renders the storefront, Catalog supplies product details, Carts manages shopping carts, Checkout coordinates the purchase and Orders records each order.

Terraform manages AWS infrastructure. Kubernetes manages each service on EKS. The team can review infrastructure changes, deploy services individually and check connectivity after each update.

### 2. Problem, objectives and scope

#### Why use a common deployment process?

A storefront redesign involves updating only the UI. Recreating the MySQL database requires checking the endpoint in the Catalog configuration. If Catalog still points to the old database, the home page might return HTTP 200 while shoppers cannot browse products. The deployment process needs to identify which components change and how to verify the services that depend on them.

#### Objectives and acceptance criteria

| Objective | Approach | Acceptance check |
| --- | --- | --- |
| Rebuild a consistent environment | Manage networking, EKS and data services in Terraform. | Review the deployment plan against the configuration and check the required outputs. |
| Update services independently | Give each microservice its own Deployment and Service. | Update the UI and verify that the other four services retain their current versions. |
| Verify the deployed system | Check Pods, internal connectivity and a sample transaction. | All five Deployments are ready, the UI can reach four APIs and Orders returns the test order ID. |

#### Project scope

- AWS infrastructure. Use Terraform to provision a VPC, an Amazon EKS cluster and data services in `us-east-1`.
- Application deployment. Deploy the five Retail Store services on EKS using Kubernetes manifests and version `1.3.0` container images from Amazon ECR Public.
- Testing. Verify access through the Application Load Balancer, check connectivity between services and test the purchase flow from product selection to order confirmation.

### 3. Solution architecture

When a shopper opens the store, the Application Load Balancer (ALB) in the public subnets forwards the request to the UI Pod’s IP address. The UI and four backend services run on Amazon EKS nodes in private subnets. Each branch on the right shows where a service reads or writes data.

[![Retail Store in a VPC spanning three Availability Zones. The ALB routes requests to the UI on EKS. Carts reaches DynamoDB through a gateway endpoint, Catalog uses MySQL, and Checkout uses Redis and calls Orders. Orders writes to PostgreSQL and sends events to SQS.](../../static/images/2-Proposal/retail-store-overview.svg)](../../static/images/2-Proposal/retail-store-overview.svg "Open the full-size architecture diagram")

When the shopper places an order, Checkout calls Orders. Orders writes the order to PostgreSQL and publishes an event to Amazon SQS along the dashed red arrow.

#### 3.1. Application architecture

Each microservice has a Deployment that manages its Pods and a Service that provides a stable internal address. The UI calls four APIs by Service name. When Kubernetes replaces a Pod, the Pod IP may change while the Service name stays the same.

**Technology choices and service responsibilities**

| Service | Technology | Responsibility and data |
| --- | --- | --- |
| UI | Java, Spring Boot | Renders the store and calls four internal APIs through Kubernetes Services. |
| Catalog | Go, RDS for MySQL | Looks up products in the `catalogdb` database. |
| Carts | Java, Spring Boot, DynamoDB | Updates quantities in the `Items` table and retrieves a shopper’s cart by customer ID. |
| Checkout | Node.js, NestJS, ElastiCache for Redis OSS | Keeps session data as the shopper moves between delivery and confirmation screens. |
| Orders | Java, Spring Boot, RDS for PostgreSQL, Amazon SQS | Saves orders in `ordersdb`, supports order lookup and publishes events for further processing. |

Updating Catalog. The team would change the image version in the Catalog Deployment and monitor the new Pod. The UI would continue to call `http://catalog`. Once the Pod is ready, the team would check that Catalog can retrieve the product list from MySQL.

#### 3.2. AWS infrastructure and request flow

The VPC spans three Availability Zones in Northern Virginia. The pilot uses one On-Demand EC2 instance and three Spot instances. Both RDS instances run in Single-AZ mode.

1. Open the store. The browser sends HTTP requests to a public Application Load Balancer (ALB) on port 80. The AWS Load Balancer Controller reads the Ingress and configures the ALB to forward traffic directly to the UI Pod IP on port 8080.
2. Choose a product. The UI retrieves product details from Catalog. When the shopper adds an item, Carts writes to DynamoDB through a VPC gateway endpoint.
3. Confirm the details. Checkout keeps the session in Redis as the shopper moves through delivery and simulated payment.
4. Place the order. Checkout calls Orders. Orders writes the purchase to PostgreSQL and publishes an event to Amazon SQS. The UI displays an order ID for the shopper to keep.
5. Look up the order. An operator checks the ID against the Orders API, then reviews the cart and the queue.

Network design. The nodes share a NAT gateway in `us-east-1a` for public APIs such as SQS and Secrets Manager. Separate gateway endpoints route same-region DynamoDB and S3 traffic directly from the VPC. A NAT outage could interrupt event publication or requests for new credentials.

#### 3.3. Application permissions and data protection

- Application permissions. EKS Pod Identity associates each relevant service account with an IAM role. Carts can work with the cart table. Catalog and Orders can read database credentials. Orders can also send messages to SQS.
- Credentials. Terraform uses `password_wo` when creating the RDS instances. At Pod startup, the AWS Secrets and Configuration Provider (ASCP) and the Secrets Store CSI Driver read one shared pilot secret and sync two Kubernetes Secrets, `catalog-db` and `orders-db`.
- Network access. Destination security groups allow connections from the EKS security group to MySQL on port 3306, PostgreSQL on 5432 and Redis on 6379.

### 4. Implementation plan

Infrastructure. Four Terraform configurations provision the state backend, VPC, EKS cluster and data services. Each has its own state file in Amazon S3. The team reviews `terraform plan` before applying changes.

EKS cluster. Two EC2 node groups run in private subnets. The AWS Load Balancer Controller manages the ALB based on the Ingress. The Pod Identity Agent and Secrets Store CSI Driver help workloads obtain AWS permissions and database credentials.

Application deployment. The team compares database endpoints with Terraform outputs, updates ConfigMaps and applies Kubernetes manifests with `kubectl`. Each service has its own manifests so the team can update it independently.

Verification and handover. The team checks Deployment status, ALB target health and data service connections. The handover guide explains how to repeat these steps, run a test transaction and remove resources.

### 5. Timeline and milestones

| Period | Phase | Deliverable |
| --- | --- | --- |
| 1 Oct – 1 Nov 2026 | Preparation | Define AWS access, network boundaries and state storage. |
| 2 Nov – 6 Dec | Design | Map connections, access permissions and storage requirements for the five services. |
| 7–13 Dec | Infrastructure | Set up S3, the VPC and the application subnets. |
| 14–19 Dec | Integration | Provision EKS, connect data services and deploy the UI. |
| 20 Dec | Evaluation | Check all five Deployments, verify ALB connectivity and place a test order. |

### 6. Estimated budget

We recommend running the environment only during scheduled trials. The estimate compares a four-hour session with 730 hours of continuous operation in `us-east-1` using the pilot configuration.

| Component | Sizing assumption | 4 hours (USD) | 730 hours (USD) |
| --- | --- | ---: | ---: |
| EKS | One cluster under standard version support | 0.40 | 73.00 |
| EC2 | One On-Demand `t3.small` and three Spot instances | 0.20 | 37.08 |
| EBS | Four 20 GiB root volumes, assumed gp3 | 0.04 | 6.40 |
| RDS | MySQL `db.t3.micro` and PostgreSQL `db.t4g.micro`, each Single-AZ with 20 GiB gp3 | 0.16 | 28.69 |
| ElastiCache | One Redis OSS `cache.t3.micro` node | 0.07 | 12.41 |
| ALB | One ALB averaging 0.1 LCU | 0.09 | 17.01 |
| NAT gateway | One gateway processing 1 GB and 20 GB respectively | 0.23 | 33.75 |
| Public IPv4 | Three ALB addresses and one NAT address assumed | 0.08 | 14.60 |
| S3, DynamoDB, SQS, Secrets Manager | One secret, 0.1 GB each in S3 and DynamoDB, plus request charges | < 0.01 | 0.53 |
| Estimated total | Rounded after summing | 1.27 | 223.48 |

Cost drivers. EKS and the NAT gateway account for about 48% of the 730-hour estimate. Both charges continue if the team only scales down EC2. After preserving evidence and deciding which data to retain, operators will remove resources in dependency order.

The assumed [Spot rate](https://aws.amazon.com/ec2/spot/pricing/) is USD 0.010 per instance-hour. An increase of USD 0.005 per instance-hour would add USD 10.95 for three instances over 730 hours. The estimate excludes taxes, discounts, free allowances, surplus CPU credits, cross-AZ transfers, outbound internet traffic and retained snapshots.

### 7. Risks and mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Stale configuration after recreating EKS or RDS | Tools may target the wrong cluster or services may lose database access. | Update kubeconfig, verify Pod Identity associations and compare ConfigMaps with Terraform outputs. |
| Spot interruption when the cluster has no spare Pod capacity | Each service has one replica. Its replacement may have to wait. | Reserve capacity, increase replicas and test node replacement before increasing traffic. |
| Failure of a Single-AZ RDS instance or the only Redis node | Shoppers could lose their session or temporarily lose access to order history. | Test RDS recovery from a backup. Evaluate RDS Multi-AZ and Redis replicas. |
| Public HTTP and shared credentials | The test configuration could expose real customer data. | Use synthetic data only. Add HTTPS and separate database accounts and secrets before launch. |

### 8. Deployment results and next steps

On 20 December 2026, the team deployed five microservices on Amazon EKS using one On-Demand EC2 instance and three Spot instances. A test order helped verify how the services worked together.

| Check | Observed result |
| --- | --- |
| Application readiness | All five Deployments had 1/1 Pods ready. The cluster reached its limit of 35 Pods, with 30 system Pods and 5 application Pods. |
| Access through the ALB | The home page returned HTTP 200. The `/topology` page showed that the UI reached all four internal APIs. |
| Data integration | The team accessed the UI through `kubectl port-forward` and added one item. DynamoDB and the Redis checkout session both recorded a quantity of one. The Orders API returned exactly one order matching the confirmation ID. |
| Event publication | The approximate number of available SQS messages increased from zero to one. The team did not inspect the message body. |

The next tests will focus on repeatable deployments and independent updates. The team will rebuild the environment from code, reserve capacity for new Pods, update the UI and repeat the purchase through the ALB. During the update, the team will monitor HTTP errors and verify that the other four services retain their current versions.

#### Project team

| Full name | Email |
| --- | --- |
| Võ Đàm Thành Luân | <thanhluanvodam7@gmail.com> |
| Cao Cự Giang | <tigiang2004@gmail.com> |
