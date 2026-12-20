---
title: "Workshop Overview"
date: 2026-12-20T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### 1. Introduction

In this workshop, we will deploy an online store on AWS using the Retail Store Sample App. The store uses a microservices architecture. Each service handles one part of the shopping experience and can be deployed independently. For example, we can update the storefront while keeping the same version of the service that records orders.

When we deploy the store, the services need to find each other and reach the right data stores. Kubernetes lets services connect by name and keeps the requested number of copies running across a group of machines called a cluster. With Amazon Elastic Kubernetes Service (Amazon EKS), AWS operates the Kubernetes control plane so we can focus on deploying and connecting the services.

We use Terraform to describe the network, EKS cluster and data stores in configuration files. This approach, called Infrastructure as Code (IaC), lets us preview changes and recreate the environment from the same files.

### 2. Workshop objectives

At each stage, we will check our results before moving on.

- Design a private network with Amazon Virtual Private Cloud (Amazon VPC) and provision the AWS infrastructure with Terraform.
- Create and manage an EKS cluster, check its capacity and deploy five services with Kubernetes.
- Configure connections and permissions so the services can access their data stores, send messages to a queue and serve shoppers through a browser.
- Test and monitor the store by placing an order, reading application logs and tracking response times. At the end of the lab, we will remove resources in dependency order.

### 3. Meet Retail Store

In the catalog, we can filter products by category, compare prices and open a product page. We will follow the Aqua Ace GT, outlined in red below, through checkout. The store calls the shopping cart a Loadout.

![Retail Store catalog with the Aqua Ace GT outlined in red, the Add to Loadout button below it and the cart icon at the top right](../../../static/images/5-Workshop/retail-store/guide-choose.png)

| Service | What we do | How the service responds |
| --- | --- | --- |
| UI (user interface) | Open the store | Displays pages and sends requests to the four internal services. |
| Catalog | Select the Aqua Ace GT | Supplies the car’s name, price and description. |
| Carts | Select **Add to Loadout** | Records the item and its quantity in our cart. |
| Checkout | Enter an address and choose a delivery option | Keeps our selections between steps and submits the purchase to Orders. |
| Orders | Select **Purchase** | Saves the order and returns an ID we can look up. |

### 4. System architecture

We start at Shopper on the left of the diagram, follow the solid line to Retail Store UI and locate the Checkout → Orders path. The red arrow shows where the order creation event goes.

[![Retail Store on AWS. The load balancer routes requests to UI on EKS. Checkout calls Orders, which saves the order in PostgreSQL and sends an event to Amazon SQS.](../../../static/images/2-Proposal/retail-store-overview.svg)](../../../static/images/2-Proposal/retail-store-overview.svg "Open the full-size diagram")

Select the diagram to enlarge it. Dashed blue lines show infrastructure management operations.

1. Network layer. The VPC spans three Availability Zones in Northern Virginia. Each zone has a public subnet for the load balancer and a private subnet for the Amazon EC2 virtual machines running the store.
2. Load balancing layer. An Ingress rule describes how requests from outside the cluster reach the store. The AWS Load Balancer Controller uses this rule to create an Application Load Balancer (ALB). The ALB accepts HTTP requests on port 80 and forwards them directly to the UI Pod’s IP address on port 8080.
3. Application layer. A Pod is the unit Kubernetes uses to run containers, which package application code and libraries. Each microservice has a Deployment to manage its Pods and a Service to give it a stable network name. UI can still call `http://catalog` when the Catalog Pod’s IP address changes.
4. Data layer. Catalog reads the car’s details from MySQL. When we add the car to our cart, Carts updates the `Items` table in DynamoDB. At checkout, UI retrieves the items from Carts and passes them to Checkout, which stores the session in Redis.
5. Security and monitoring. We use EKS Pod Identity to grant AWS permissions through Kubernetes service accounts. Carts can read and update the `Items` table, while Catalog can retrieve MySQL credentials from AWS Secrets Manager. During the test purchase, we use Amazon CloudWatch to track request counts and application response times.

When we select Purchase, Checkout asks Orders to create the order. Orders writes it to PostgreSQL and sends an order creation event to an Amazon Simple Queue Service (Amazon SQS) queue. UI asks Carts to empty the cart and displays the order ID.

### 5. Services and technologies

We can use this table to connect each component in the diagram to its role in the lab.

| Service or technology | Function | Role in the workshop |
| --- | --- | --- |
| Terraform | Manages infrastructure as code | Creates the VPC, EKS cluster and data services. |
| Amazon S3 | Stores objects | Holds the state files Terraform uses to track resources. |
| Amazon VPC | Provides a private network on AWS | Separates the ALB subnets from the application subnets. |
| Amazon EC2 | Provides virtual machines | Runs the store’s Pods in private subnets. |
| Amazon EKS | Operates the Kubernetes control plane | Manages the Retail Store cluster and its On-Demand and Spot EC2 node groups. |
| Kubernetes | Manages containerized applications | Maintains Pods and provides internal names for the services. |
| Application Load Balancer (ALB) | Distributes web requests | Routes browser requests to the UI Pod. |
| Amazon RDS | Manages relational databases | Runs MySQL for Catalog and PostgreSQL for Orders. |
| Amazon DynamoDB | Stores data by key | Records the products and quantities in each cart. |
| Amazon ElastiCache for Redis OSS | Stores data in memory | Keeps the Checkout session between steps. |
| Amazon SQS | Queues messages | Receives order creation events from Orders. |
| AWS Identity and Access Management (IAM) | Manages identities and permissions | Grants separate permissions to Catalog, Carts and Orders through EKS Pod Identity. |
| AWS Secrets Manager | Manages credentials | Stores database credentials for Catalog and Orders. |
| Amazon CloudWatch | Tracks operational metrics | Shows request counts, response times and server errors reported by the ALB. |

### 6. Expected results

Once the store is running, we can open its ALB address, browse the catalog, add one Aqua Ace GT to the cart and complete a test purchase. The store uses HTTP, so we use fictional shipping and payment details throughout.

To answer our opening question, we compare the ID on the confirmation page with the orders that Orders retrieves from PostgreSQL. We expect exactly one matching order. We check the cart separately in DynamoDB to confirm that its quantity has returned to 0.

### 7. Workshop steps

Before we begin, we can review the [cost estimate in the proposal](../../2-Proposal/_index.md). The following sections take us from preparing the environment through removing the store.

- [5.2. Prerequisites](../5.2-Setup/_index.md) – Check the AWS account, tools and project files.
- [5.3. S3 backend and VPC](../5.3-Network/_index.md) – Store Terraform state and set up network routes.
- [5.4. Create the EKS cluster](../5.4-EKS/_index.md) – Connect the EC2 instances and check how many Pods they can run.
- [5.5. Configure data services](../5.5-Data/_index.md) – Prepare the data stores, queue and access permissions.
- [5.6. Deploy Retail Store](../5.6-App/_index.md) – Start the five services and make the storefront accessible through the ALB.
- [5.7. Testing and validation](../5.7-Verify/_index.md) – Match the order ID, read application logs and review CloudWatch metrics.
- [5.8. Clean up resources](../5.8-Cleanup/_index.md) – Remove the application and infrastructure and check for resources that still incur charges.
