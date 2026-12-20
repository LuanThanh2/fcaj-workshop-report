---
title: "Event 3"
date: 2026-11-14T09:00:00+07:00
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

## First Cloud AI Journey (FCAJ) Meetup

### Event details

| Field | Details |
| :-- | :-- |
| Date and time | Saturday, November 14, 2026, 9 a.m. to noon |
| Location | 26th floor, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City |
| My role | Attendee |

### Event objectives

- Understand what it takes to move an AI application from a prototype into production.
- Learn how Cox Automotive and Mobileye manage permissions, connect data sources and evaluate the work of AI agents.
- Follow an employee request through a multi-agent assistant and see how the team deployed it on AWS.

### Speakers

| Speaker | Topic |
| :-- | :-- |
| Khang Duong (FCAJ member) | Moving an AI application from prototype to production |
| Phương Huyền | How Cox Automotive and Mobileye use AI agents |
| Lâm Anh (AI Engineer) | Strands Agents and Amazon Bedrock AgentCore |
| Khuong Huynh and Bao Nguyen | An internal multi-agent assistant and request tracing with Langfuse |

### Session highlights

#### 1. From Prototype to Production – Secure, Reliable, Scalable Enterprise AI on the Cloud

Khang Duong compared a student AI project to a home kitchen and an enterprise AI system to a restaurant chain. The AI model is the recipe. When serving many customers at once, a restaurant also has to plan for peak hours, backup equipment and the cost of each dish.

- An AI application needs to protect data, handle spikes in demand and recover from failures. Measured over a 365-day year, 99.9% availability still allows about 8 hours and 46 minutes of downtime.
- A large model can delegate work to smaller models to reduce costs. For a simple request, passing work between multiple agents can increase both response time and the number of model calls.

#### 2. AI agents at Cox Automotive and Mobileye

Phương Huyền presented two examples of companies using Amazon Bedrock AgentCore.

- At [Cox Automotive](https://aws.amazon.com/solutions/case-studies/cox-auto-case-study/), agents need access to sensitive data across multiple brands. Each agent receives only the permissions it needs for its task. At the time of the presentation, the company had put 17 solutions into production.
- At [Mobileye](https://aws.amazon.com/blogs/machine-learning/how-mobileye-transformed-support-operations-using-amazon-bedrock-agentcore/), the ticketing system runs on an internal network. A program inside the network initiates requests to the agent on AWS and receives the responses. This lets the company keep its internal network closed to inbound connections from the agent.
- Mobileye automated 66% of all support tickets and reported an overall success rate of 98%. An agent can complete every step without raising an error and still give the wrong answer. The team needs to review the steps and evaluate the outcome of each request.

#### 3. Strands Agents and AgentCore Runtime

Lâm Anh divided the system into three layers to explain the responsibilities of each.

- The model processes the input and proposes a response or a tool to call.
- The application uses [Strands Agents](https://strandsagents.com/latest/documentation/docs/) to coordinate calls to the model and tools.
- The runtime platform uses [AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html) to manage the execution environment, isolate sessions and scale resources with demand.

The development team remains responsible for business rules, data access permissions and application testing.

#### 4. Identity, Gateway, Memory and Observability

- Identity links an agent to the user it represents. In the example, the [workload access token](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/obtain-credentials.html) carried both identities so the agent did not have to store the user's password.
- Gateway provides a [common connection between agents and tools](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html). In the refund example, the application automatically processed refunds under USD 100 and referred a USD 200 request to an employee for approval.
- Memory needs to reflect changes in user preferences so that the agent does not keep acting on an earlier choice.
- Observability lets the team see which tools an agent called, how many tokens it used and which step took the longest.

#### 5. An internal multi-agent assistant and Langfuse

Khuong Huynh and Bao Nguyen asked whether companies had to use AgentCore to run AI agents. They presented another deployment option and explained how the team considered security, scalability, reliability and cost.

- When an employee asked about a company policy, the assistant looked up internal documents to answer the question.
- When an employee reported a VPN issue, the assistant drafted a support ticket. The employee reviewed and approved the text before the assistant sent it to Slack.
- The team deployed the application on Amazon ECS with AWS Fargate across two Availability Zones behind an Application Load Balancer (ALB). [Langfuse](https://langfuse.com/docs/observability/overview) recorded the steps, latency and cost of each request.

### What I learned

- When reviewing an action, I need to know which agent performed it and on whose behalf. Both details help me identify which permissions were used.
- For actions that are difficult to undo, such as sending a ticket or issuing a refund, I need to decide which cases can proceed automatically and which require human approval.
- A plausible answer can still rely on incorrect data. I need to check which source the agent consulted and what each tool returned.

### Applying these lessons during my internship

The meetup took place in [week 7](../../1-Worklog/1.7-Week7/_index.md), when I was learning to follow a request from a Kubernetes Service to a Pod. Later, while deploying Retail Store, I found three connections to the talks.

- Permissions. In the [Retail Store architecture](../../2-Proposal/_index.md), Carts and Orders use separate IAM roles through EKS Pod Identity. Carts works with the shopping cart table in DynamoDB, while Orders can send messages to SQS. Each service needs permissions for its own tasks.
- Availability. In the lab, each service had one Pod and both RDS databases used Single-AZ deployments. For a 99.9% availability target, I would first examine what happens to customers when a Pod stops or an Availability Zone becomes unavailable.
- Transaction checks. During [order testing](../../5-Workshop/5.7-Verify/_index.md), I used the confirmation number from the UI to look up the order through the Orders API and checked the cart after checkout. An empty cart alone could not tell me whether the order had been saved. That helped me see why tracing individual steps in Langfuse is useful when evaluating an agent.

### My experience at the event

I attended the meetup with Cao Cự Giang, a member of my internship team. The VPN demo stood out to me. The assistant had already drafted the ticket, but it waited for the employee to approve it. That pause gave the employee a chance to correct the details before the request reached the support team.

At the end of the meetup, the audience took part in an online quiz. The organizers then shared a feedback form.

### Event check-in photo

![Group selfie in the meeting room at the FCAJ Meetup](../../../static/images/4-EventParticipated/4.3-Event3/image.png?featherlight=true)
Check-in photo
