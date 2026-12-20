---
title: "Self-evaluation"
date: 2026-12-20T00:00:00+07:00
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

## What I can verify after five lab stages

At the beginning I treated `Apply complete!` as the end of a task. Deploying Retail Store taught me to ask what still needed checking. Terraform could create an IAM role while I was still unsure where the application's ServiceAccount lived. K9s could show three Ready nodes while only two Pod slots remained for four services.

By December 20, 2026, I could follow a transaction from the UI through the backend services. I could compare the cart quantity, the checkout session and the order ID returned by Orders. I also understood why the SQS message count alone could not establish that a consumer had processed the order.

### Evidence from the project

These preliminary self-ratings cover stages 01–05. I discuss criteria that need attendance records or direct experience with colleagues separately.

| Criterion | Rating | Evidence |
| --- | --- | --- |
| Technical knowledge and skills | Fair | I can explain the four Terraform states and trace a request from the ALB to a Pod. I need more practice estimating capacity in advance. |
| Learning ability | Good | A question about the automatic route table led me to distinguish local, NAT and DynamoDB routes. |
| Initiative | Fair | I proposed grouping billable resources and using `lab.tfvars`. I still need to compare estimates with the costs of individual sessions. |
| Responsibility for the result | Fair | I checked the order ID and cart after purchase. Processing downstream of SQS remains outside the test. |
| Willingness to improve | Fair | I made public and private routes consistent and revisited the plan when the existing route needed importing. |
| Technical communication | Fair | I can explain access controls using Catalog and MySQL. I need to be more concise when moving from a diagram to code. |
| Problem solving | Fair | I can distinguish kubeconfig, DNS and EKS connection timeouts. I still consult documentation and seek guidance for unfamiliar cases. |
| Project contribution | Fair | I practiced configuring infrastructure, applying manifests and checking results in AWS and K9s. I used sample images from AWS and an AI assistant to help with code, troubleshooting and testing. |

### Discipline, teamwork and professional conduct

For **discipline**, I need a consistent record of when a lab starts, when cleanup begins and what is left afterwards. For **teamwork**, I can improve handoffs by documenting which outputs the next operator needs after replacing EKS or RDS. For **professional conduct**, I need to review screenshots and logs for administrative information and internal endpoints before sharing. These observations concern the project. Attendance and collaboration should be assessed from direct experience.

### Overall assessment and next steps

I rate my technical progress as **Fair**. My strongest skill is tracing a transaction and identifying evidence at each step. I still need guidance on planning capacity and responding to a full cluster.

On the next run I want to complete three checks independently.

1. Budget Pod slots for system components, applications and one rollout. Compare my estimates against `allocatable.pods` on each node.
2. Rebuild the cluster, time the run until `verify.sh` succeeds and list the endpoints that required manual changes.
3. Separate Catalog and Orders database accounts. In an isolated environment, check that each service can read only the credentials it needs.

[Worklog](../1-worklog/) · [Transaction evidence](../5-workshop/5.7-verify/) · [Feedback](../7-feedback/)
