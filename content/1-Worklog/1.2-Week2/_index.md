---
title: "Week 2 Worklog"
date: 2026-10-06
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Identifying the AWS account, Region and permissions** · 06/10/2026 – 11/10/2026

### Week 2 objectives

- Check the active account and Region before running commands on Fedora.
- Distinguish the operator’s permissions from those that a running service needs.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Tue | **Active identity**<br>Read the `Account` and `Arn` fields returned by `aws sts get-caller-identity` and compare them with the console session. | 06/10/2026 | 06/10/2026 | [get-caller-identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) |
| Wed | **Region selection**<br>Use `aws configure list` to identify the source of each setting. Compare the default Region with an explicit `--region` when listing instances. | 07/10/2026 | 07/10/2026 | [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) |
| Thu | **Roles and policies**<br>Read a trust policy to identify who can assume a role. Compare it with the actions and resources listed in the attached permissions policy. | 08/10/2026 | 08/10/2026 | [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)<br>[IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html) |
| Fri | **Member account restrictions**<br>Study how AWS Organizations applies an SCP. Trace a request that IAM allows but a regional restriction explicitly denies. | 09/10/2026 | 09/10/2026 | [Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) |

### Week 2 outcomes

- When a resource is missing from the console, I check the account, Region and filters before assuming it was never created.
- I learned to identify who can assume a role and what the role permits. I used the same distinction later when reviewing EKS roles.
