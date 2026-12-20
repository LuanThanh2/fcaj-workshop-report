---
title: "Experience and feedback"
date: 2026-12-20T00:00:00+07:00
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

## A question I want to remember

**Why does the MySQL security group refer to the EKS security group?**

During stage 04, I wanted to put the EC2 instance or VPC name directly into the MySQL rule. The fields `security_group_id` and `referenced_security_group_id` looked almost identical. Opening Inbound rules and identifying the receiving side made them easier to read. I was editing the rule on MySQL. The allowed sources were network interfaces associated with the specified security group, with access to TCP port 3306.

Since then I have used three questions when a connection fails. Is there a route to the destination? Which sources are allowed to connect? Where does the application obtain its credentials? Seeing all three questions in a single deployment connected the lab to my information security studies.

### How I learn best

I like editing one piece of Terraform, reading the plan and looking for that change in the AWS console or K9s. Once, the console displayed a route table before I had created one. Another time all three nodes were Ready while the cluster had only two Pod slots left. Each unexpected result gave me a specific question to investigate.

The most satisfying part of the lab was opening the store, choosing a product and verifying the order ID behind the interface. It also clarified what remains in my original plan. The project now covers infrastructure through deployment on EKS. Building an image, testing it and releasing it through a pipeline are skills I want to develop next.

### Three suggestions for the programme

1. **Ask participants to predict the result before applying a change.** After defining three subnets, each participant could sketch the routing table they expect. A mentor could use differences from the console to explain the behavior.
2. **Dedicate a session to rebuilding an environment.** One group could record EKS and RDS outputs while another reconnects using those notes. A stale kubeconfig or ConfigMap would reveal missing handoff details. Redacted logs could support this exercise on a limited budget.
3. **Cover cleanup during the first session.** A short table listing ongoing charges, ownership, data to retain and where to verify removal would help students plan ahead. Guidance on lab budgets and the support contact for account restrictions would be useful when receiving an account.

If I could choose one change, I would prioritize the rebuild exercise. Losing the K9s connection after recreating a cluster under the same name was particularly memorable. For remote support, a short report covering the goal, command, expected result and redacted error would make discussions with mentors easier.

### Who would benefit?

I would recommend the practical exercises to students interested in tracing a request from the browser through networking, application logic and data storage. I would start with one small purchase flow, leave time for verification and set a spending limit before provisioning resources. Given the opportunity to continue, I would use the same store to practice releasing a new version and rolling it back after a failed test.

[Return to the workshop](../5-workshop/) · [Read the self-evaluation](../6-self-evaluation/)
