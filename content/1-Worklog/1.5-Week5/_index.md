---
title: "Week 5 Worklog"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Choosing data services for the shopping flow** · 26/10/2026 – 01/11/2026

### Week 5 objectives

- Identify the data read or written when browsing products, editing a cart and placing an order.
- Identify how the application accesses each service and where database credentials belong.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon | **Relational databases**<br>Compare products with orders and their line items. Study how a DB subnet group lets RDS select a private subnet. | 26/10/2026 | 26/10/2026 | [RDS in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html) |
| Tue | **Shopping cart**<br>Compare updating one item with listing everything in a customer’s cart. Review DynamoDB primary keys and secondary indexes. | 27/10/2026 | 27/10/2026 | [DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |
| Wed | **Checkout session**<br>Identify the values shared by the address, delivery and confirmation screens. Examine how Redis can retrieve a session by customer ID. | 28/10/2026 | 28/10/2026 | [ElastiCache](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) |
| Thu | **Order events**<br>Follow an example from the service that sends an event to the queue that receives it. Distinguish the stored order from its SQS message. | 29/10/2026 | 29/10/2026 | [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| Fri | **Credentials**<br>Compare an RDS login with the IAM permissions an AWS SDK uses for DynamoDB and SQS requests. | 30/10/2026 | 30/10/2026 | [Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)<br>[IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) |

### Week 5 outcomes

- I mapped product and order records to relational storage and identified a customer lookup as the main access pattern for carts.
- I chose two checks for order submission, a persisted order ID and a change in queue depth. A confirmation screen alone would leave event delivery untested.
