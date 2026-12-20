---
title: "Week 9 Worklog"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Organizing infrastructure code with Terraform** · 23/11/2026 – 29/11/2026

### Week 9 objectives

- Follow the steps from a Terraform configuration to a proposed AWS change.
- Separate reusable code from environment-specific values.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon | **Working directory initialization**<br>Locate the version constraint, AWS provider and backend configuration. Review what `terraform init` prepares for each root module. | 23/11/2026 | 23/11/2026 | [terraform init](https://developer.hashicorp.com/terraform/cli/commands/init) |
| Tue | **Input variables**<br>Compare variable defaults with assignments in `terraform.tfvars`. Identify when the lab requires an explicit `-var-file=lab.tfvars`. | 24/11/2026 | 24/11/2026 | [Input variables](https://developer.hashicorp.com/terraform/language/values/variables) |
| Wed | **Change review**<br>Compare validation, planning and application. Recognize additions, updates, replacements and deletions in a plan. | 25/11/2026 | 25/11/2026 | [terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan) |
| Thu | **Root and child modules**<br>Follow a CIDR value from the root configuration to a VPC module input. Trace the VPC ID back through `module.vpc.vpc_id`. | 26/11/2026 | 26/11/2026 | [Terraform modules](https://developer.hashicorp.com/terraform/language/modules)<br>[Outputs](https://developer.hashicorp.com/terraform/language/values/outputs) |
| Fri | **State and outputs**<br>Examine a state that contains resources but has no root outputs. Identify the values the root module must expose for another configuration to consume. | 27/11/2026 | 27/11/2026 | [Terraform state](https://developer.hashicorp.com/terraform/language/state)<br>[Remote state](https://developer.hashicorp.com/terraform/language/state/remote-state-data) |

### Week 9 outcomes

- I learned to follow references between resources, variables and outputs. File numbers help me navigate the code while Terraform uses dependencies to order operations.
- I separated environment values from switches for paid resources and made a fresh plan part of the review when changing variable files.
