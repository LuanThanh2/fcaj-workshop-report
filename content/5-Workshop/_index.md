---
title: "Workshop"
date: 2026-12-20T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Deploying a Microservices Application on Amazon EKS

In this workshop, you will use Terraform to provision AWS infrastructure, deploy the five Retail Store services on Amazon EKS and check their database connections. You will then place a test order to verify that the services work together. You need basic terminal skills and permission to provision resources in an AWS lab account.

| Stage | Outcome |
| --- | --- |
| [5.1 · Overview](5.1-overview/) | Trace a request across five services. |
| [5.2 · Setup](5.2-setup/) | Check account, tools and estimated cost. |
| [5.3 · S3 and VPC](5.3-network/) | Separate four states and verify subnet routes. |
| [5.4 · EKS](5.4-eks/) | Connect to the right cluster and count Pod slots. |
| [5.5 · Data](5.5-data/) | Connect databases, cache, table and queue. |
| [5.6 · Application](5.6-app/) | Deploy the five applications and check the ALB. |
| [5.7 · Verification](5.7-verify/) | Read back a test order and check the cart. |
| [5.8 · Cleanup](5.8-cleanup/) | Release resources in dependency order. |

**Read section 5.8 before provisioning.** To study the recorded results without deploying, start at 5.7. EKS, NAT, ALB, EC2 and data services incur charges. Only use synthetic data on this HTTP lab.

[Architecture and budget in the proposal](../2-proposal/) · [AWS sample application](https://github.com/aws-containers/retail-store-sample-app)

![Retail Store · Aqua Ace GT](../../static/images/5-Workshop/retail-store/home.png)

*Storefront captured on December 20, 2026. Follow the Aqua Ace GT purchase in section 5.7.*
