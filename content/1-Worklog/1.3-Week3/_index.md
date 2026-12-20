---
title: "Week 3 Worklog"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Planning subnets and tracing routes in Amazon VPC** · 12/10/2026 – 18/10/2026

### Week 3 objectives

- Sketch a network for a public storefront and private databases.
- Trace a packet using its destination and the route table associated with its subnet.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon | **VPC address space**<br>Split a sample `10.0.0.0/16` block into `/24` ranges and check for overlapping addresses. | 12/10/2026 | 12/10/2026 | [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| Tue | **Availability Zones**<br>Pair a public subnet with a private subnet in each zone. Mark where the load balancer and application hosts would run. | 13/10/2026 | 13/10/2026 | [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| Wed | **Main route table**<br>Identify the table used by a subnet without an explicit association. Follow the local route between two addresses in the VPC. | 14/10/2026 | 14/10/2026 | [Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) |
| Thu | **Outbound access**<br>Compare a default route through an internet gateway with one through a NAT gateway. Trace the NAT gateway back to its public subnet. | 15/10/2026 | 15/10/2026 | [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)<br>[Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) |
| Fri | **Database traffic**<br>Trace a MySQL connection on TCP 3306. Identify the security group that owns the inbound rule and the group referenced as its source. | 16/10/2026 | 16/10/2026 | [Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) |

### Week 3 outcomes

- I planned three pairs of subnets across three Availability Zones and reused the address layout in the VPC module in part 02.
- I could explain why a public subnet still has local connectivity. Its route table retains the local route and uses the default route when no more specific route matches.
