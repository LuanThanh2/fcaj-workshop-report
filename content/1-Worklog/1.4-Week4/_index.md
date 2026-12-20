---
title: "Week 4 Worklog"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Protecting Amazon S3 objects and understanding Terraform state** · 19/10/2026 – 25/10/2026

### Week 4 objectives

- Understand how S3 identifies objects and keeps versions of the same object.
- Choose how to store infrastructure state for each part of the project.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon | **Buckets and object keys**<br>Break an S3 URI into a bucket name and an object key. Compare two files named `terraform.tfstate` stored under different prefixes. | 19/10/2026 | 19/10/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| Tue | **Object versions**<br>Follow two writes to the same key. Locate the version IDs in the S3 console and identify the current version. | 20/10/2026 | 20/10/2026 | [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) |
| Wed | **Public access settings**<br>Review the four Block Public Access options and group them by how they handle ACLs and bucket policies. | 21/10/2026 | 21/10/2026 | [S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| Thu | **Default encryption**<br>Compare Encryption type with Blocked encryption types in the console. Explain why SSE-S3 and SSE-C can appear on the same screen. | 22/10/2026 | 22/10/2026 | [SSE-S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html) |
| Fri | **State locking**<br>Consider two people running `terraform apply` against the same state. Examine how the S3 backend coordinates writes with `use_lockfile`. | 23/10/2026 | 23/10/2026 | [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)<br>[Terraform state](https://developer.hashicorp.com/terraform/language/state) |

### Week 4 outcomes

- I chose one bucket with a separate key per configuration so that the bucket and network could have independent state files.
- I learned when to use version history to recover an earlier object and when to rely on a lock to prevent concurrent state writes.
