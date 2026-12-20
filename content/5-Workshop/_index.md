---
title: "Workshop"
date: 2026-12-20T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Deploying a microservices application on Amazon EKS

The storefront brings the product catalog, cart and checkout together on one screen. Behind it, five services work together to process a purchase.

In this workshop, we deploy the [Retail Store Sample App](https://github.com/aws-containers/retail-store-sample-app) on Amazon EKS and place a test order to check the deployment.

### A first look at the store

Open [Retail Store](http://retail-store-http-ip-mode-1259408925.us-east-1.elb.amazonaws.com/) and select **Explore** to browse the catalog.

![Explore on the Retail Store home page](../../static/images/5-Workshop/retail-store/guide-store.png)

During testing, we will select the Aqua Ace GT car, add it to the cart and look up the order using its confirmation number.

> The demo uses HTTP. Use fictional details only. [Screenshots and test results](5.7-Verify/_index.md) remain available after cleanup.

### Workshop steps

1. [Follow a request through the architecture](5.1-Overview/_index.md)
2. [Prepare the AWS account, tools and project files](5.2-Setup/_index.md)
3. [Store Terraform state on S3 and build the VPC](5.3-Network/_index.md)
4. [Create the EKS cluster and connect the nodes](5.4-EKS/_index.md)
5. [Set up the data stores for each service](5.5-Data/_index.md)
6. [Deploy the application and expose the store through an ALB](5.6-App/_index.md)
7. [Place an order, read the logs and monitor CloudWatch](5.7-Verify/_index.md)
8. [Clean up resources](5.8-Cleanup/_index.md)

At each step, expand **Lab commands** and run the commands in the indicated folder.
