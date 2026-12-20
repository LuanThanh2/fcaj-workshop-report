---
title: "Worklog"
date: 2026-10-01
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

### Deploying Retail Store on Amazon EKS with Terraform

This worklog covers 12 weeks from 1 October to 19 December 2026. I started with AWS accounts, networking and storage. I then used Terraform to provision infrastructure and Kubernetes manifests to deploy the first part of the Retail Store application.

I reconstructed the weekly schedule from study notes and project files. From week 2 onward, dates for individual study sessions are approximate.

### Weekly worklog

| Week | Period | Focus |
| :--: | :-- | :-- |
| 1 | 01/10 – 05/10 | [Getting started with AWS, the AWS CLI and Amazon EC2](1.1-Week1/_index.md) |
| 2 | 06/10 – 11/10 | [Identifying the AWS account, Region and permissions](1.2-Week2/_index.md) |
| 3 | 12/10 – 18/10 | [Planning subnets and tracing routes in Amazon VPC](1.3-Week3/_index.md) |
| 4 | 19/10 – 25/10 | [Protecting Amazon S3 objects and understanding Terraform state](1.4-Week4/_index.md) |
| 5 | 26/10 – 01/11 | [Choosing data services for the shopping flow](1.5-Week5/_index.md) |
| 6 | 02/11 – 08/11 | [From Retail Store source code to a running container](1.6-Week6/_index.md) |
| 7 | 09/11 – 15/11 | [Following a request through Kubernetes](1.7-Week7/_index.md) |
| 8 | 16/11 – 22/11 | [Designing an Amazon EKS cluster for the lab](1.8-Week8/_index.md) |
| 9 | 23/11 – 29/11 | [Organizing infrastructure code with Terraform](1.9-Week9/_index.md) |
| 10 | 30/11 – 06/12 | [Planning the five stages of the Retail Store deployment](1.10-Week10/_index.md) |
| 11 | 07/12 – 13/12 | [Parts 01–02 · Storing state in S3 and deploying the VPC](1.11-Week11/_index.md) |
| 12 | 14/12 – 19/12 | [Parts 03–05 · Provisioning EKS, configuring data services and deploying the UI](1.12-Week12/_index.md) |

### Project status on 19 December

| Part | Result |
| :-- | :-- |
| 01 · S3 | Separate Terraform state keys, object versioning and S3 locking. |
| 02 · VPC | Three public and three private subnets across three Availability Zones, with gateway endpoints for S3 and DynamoDB. |
| 03 · EKS | A cluster with On-Demand and Spot node groups, Pod Identity and add-ons for load balancing, storage and secrets. |
| 04 · Data services | RDS for MySQL and PostgreSQL, DynamoDB, ElastiCache for Redis and SQS. |
| 05 · Retail Store | Two SecretProviderClass definitions and the UI resources in the default namespace. |

### References

- [Ultimate DevOps Real-World Project Implementation AWS Cloud](https://www.udemy.com/course/aws-eks-kubernetes-karpenter-devops-production/) – Udemy course.
