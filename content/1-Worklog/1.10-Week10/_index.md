---
title: "Week 10 Worklog"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Planning the five stages of the Retail Store deployment** · 30/11/2026 – 06/12/2026

### Week 10 objectives

- Compare the course examples with what can be deployed in the lab account.
- Identify the outputs each stage needs from earlier stages.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon | **Project scope**<br>Choose Retail Store as the sample application and map the demonstration from browsing a product to recording an order. | 30/11/2026 | 30/11/2026 | [Retail Store](https://github.com/aws-containers/retail-store-sample-app) |
| Tue | **Directory responsibilities**<br>Organize the state bucket, network, cluster and data services into four Terraform configurations. Reserve the fifth directory for Kubernetes manifests. | 01/12/2026 | 01/12/2026 | [Remote state](https://developer.hashicorp.com/terraform/language/state/remote-state-data) |
| Wed | **VPC module comparison**<br>Compare examples `06_06` and `06_07`. Identify the provider and backend in the root and the inputs, subnet calculations, resources and outputs in the child module. | 02/12/2026 | 02/12/2026 | [Terraform modules](https://developer.hashicorp.com/terraform/language/modules)<br>[cidrsubnet](https://developer.hashicorp.com/terraform/language/functions/cidrsubnet)<br>[Udemy course](https://ifg.udemy.com/course/aws-eks-kubernetes-karpenter-devops-production/learn/lecture/54201479#overview) |
| Thu | **Application version**<br>Compare the sample source with the image references in the manifests. Select version `1.3.0` so that the environment variable names match the lab images. | 03/12/2026 | 03/12/2026 | [Retail Store](https://github.com/aws-containers/retail-store-sample-app)<br>[Container images](https://kubernetes.io/docs/concepts/containers/images/) |
| Fri | **Data connections**<br>Map Catalog to MySQL, Carts to DynamoDB, Checkout to Redis and Orders to PostgreSQL and SQS. Identify which services need database passwords or AWS API permissions. | 04/12/2026 | 04/12/2026 | [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)<br>[RDS in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html) |

### Week 10 outcomes

- I mapped the deployment dependencies. EKS consumes subnet IDs, the data layer also needs the cluster name and security group ID, and the application uses the resulting endpoints and resource names.
- I chose to deploy the published images and manage the infrastructure with Terraform. Automated builds and a CI/CD release pipeline were outside this phase.
