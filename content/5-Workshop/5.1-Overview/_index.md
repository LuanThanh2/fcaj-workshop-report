---
title: "Tracing a purchase"
date: 2026-12-20T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### Before provisioning

![Retail Store · Amazon EKS](../../../static/images/2-Proposal/retail-store.svg)

The browser reaches an internet-facing ALB over HTTP on port 80. The Ingress references the UI Service on port 80. AWS Load Balancer Controller registers UI Pod IPs on target port 8080. The UI calls four backends by Kubernetes Service name.

| Shopper action | Service path | Expected observation |
| --- | --- | --- |
| Open store | Catalog → RDS MySQL | Products are available |
| Add to cart | Carts → DynamoDB | One item in the right cart |
| Enter delivery details | Checkout → Redis | The session can be retrieved |
| Submit order | Checkout → Orders → RDS PostgreSQL | The same order ID is retrievable |
| Observe an event | Orders → SQS | Distinguish queue metrics from message content |

**Checkpoint.** Terraform provisions stages 01–04. Kubernetes YAML deploys stage 05. The diagram shows application traffic. NAT handles relevant outbound connections and plays no role in the inbound browser-to-UI request.

See [ALB on EKS](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html).
