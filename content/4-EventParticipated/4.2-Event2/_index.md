---
title: "Event 2"
date: 2026-10-24T09:00:00+07:00
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

## First Cloud AI Journey: Weekly Meet Up

### Event details

| Field | Details |
| :-- | :-- |
| Date and time | Saturday, October 24, 2026, 9 a.m. to noon |
| Location | 26th floor, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City |
| My role | Attendee |

### Event objectives

- Learn how an AI contact center can interview candidates in Vietnamese.
- Explore how engineering teams share AWS resources across accounts and review security before deployment.
- Understand how teams run AI agents, manage memory and decide which actions require approval.

### Speakers

| Speaker | Affiliation and role | Topic |
| :-- | :-- | :-- |
| Kiệt Trần | Revve AI | Vietnamese voice AI on AWS |
| Long Huỳnh | Styl Solution | AWS Resource Access Manager |
| Thịnh Nguyễn | Styl Solution | AWS Continuum and AWS Security Agent |
| Xuân An | Lead, AWS Student Builder Group HCMUTE | Amazon Bedrock AgentCore |
| Nghị Danh | AI Engineer at Renova Cloud, AWS Community Builder | Permissions in Kiro Crew |
| Khoa Kiều | Tech Lead at ACB | Kiro Crew demo on Amazon EC2 |

### Session highlights

#### 1. Hear, Think, Speak – Building a Vietnamese Voice-AI Contact Center on AWS

During the live demo, the AI called a candidate and conducted a screening interview in Vietnamese for a Cloud Engineer position. I noticed the pause between the end of the candidate's answer and the AI's response.

- The system converts speech to text, sends the text to a large language model (LLM) and converts the reply back to speech. The text stage lets the team check the response before the caller hears it.
- According to the measurements Kiệt presented, the system waited 0.3–1.8 seconds to determine whether the caller had finished speaking. The model then took about 0.47 seconds to return its first token.
- In the team's tests, the system correctly detected the end of a speaker's turn 79% of the time in Vietnamese and 94% in English.

#### 2. AWS Resource Access Manager

Long described an infrastructure team that manages a VPC in a dedicated account and shares subnets through [AWS RAM](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html). Other teams can deploy applications in those subnets without creating additional VPCs.

- When comparing subnets across accounts, I need to check the [Availability Zone ID](https://docs.aws.amazon.com/ram/latest/userguide/working-with-az-ids.html). The same name, such as `us-east-1a`, can refer to different Availability Zones in different accounts.
- An action allowed by an IAM policy can still fall outside the limits set by a [service control policy (SCP)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) that applies to the member account.

#### 3. AWS Pentest with AWS Continuum and AWS Security Agent

Thịnh gave an example of a manual penetration test that could take several weeks and cost USD 5,000–20,000 to outsource. He described two stages at which teams can check application security.

- During code review, [AWS Security Agent](https://docs.aws.amazon.com/securityagent/latest/userguide/what-is.html) can review Terraform code and comment directly on GitHub pull requests or GitLab merge requests.
- Once the application is running, teams can test it in a system integration testing (SIT) or user acceptance testing (UAT) environment before release.

In the scenarios he described, the tool stopped at steps requiring multifactor authentication (MFA), biometrics or mutual TLS (mTLS). Identifying business logic errors still requires an understanding of the intended workflow.

#### 4. Amazon Bedrock AgentCore

- Xuân An explained how [AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html) isolates sessions using microVMs. He also discussed EC2 Spot in the context of operating costs.
- An account quota prevented him from creating a runtime during the demo. He recommended checking quotas in advance and requesting an increase from AWS if needed.
- [AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-types.html) stores exchanges within a session in short-term memory. Long-term memory processes information in the background so the agent can recall relevant details in later sessions.

#### 5. Kiro Crew

- Nghị Danh explained how the team limited the permissions of an agent running around the clock. In the setup he presented, the agent needed approval before deploying CloudFormation changes. The system blocked deletion commands and masked secrets.
- Khoa Kiều ran Kiro Crew on EC2 and sent a Telegram message to check the status of a database. The agent checked AWS services every five minutes and notified a shared channel when it detected a problem.
- He also presented a pull request review application he built and used Artifacts to turn job listings into a chart in the chat.
- During the Q&A, the speakers used Break down context to show each component's token usage. [Auto Compact](https://kiro.dev/docs/crew/chat/sessions/) summarizes earlier exchanges when context usage reaches a configured threshold. The speakers discussed 70–90% as an example range.

### What I learned

- Voice AI needs to recognize when the caller has finished speaking. If the wait is too short, the AI may interrupt. If it is too long, both sides sit in silence even when the model responds quickly.
- Memory and context compaction serve different purposes. Memory helps an agent recall information from previous sessions, while compaction makes room for new information in the current conversation.
- Agent permissions depend on the task. I would let an agent check service health on a schedule and require human review and approval for infrastructure changes.

### Applying these lessons during my internship

- In [week 2](../../1-Worklog/1.2-Week2/_index.md), I studied permission limits on member accounts. In [week 12](../../1-Worklog/1.12-Week12/_index.md), I encountered an SCP restriction in Oregon and placed the DynamoDB `Items` table in `us-east-1`, the same Region as the EKS cluster. This helped me understand why I need to check both the deployment Region and the organization's policies.
- In [week 9](../../1-Worklog/1.9-Week9/_index.md), I practiced reading `terraform plan` to identify resources that Terraform would create, update, replace or delete. If I use AI for code review, I will compare the agent's explanation with the plan before running `terraform apply`.

### My experience at the event

Two examples from recruitment stayed with me. In the first session, I heard an AI agent interview a candidate in Vietnamese. In the last session, I watched Kiro Crew turn job listings into a chart.

My favorite part was the Q&A about managing context in Kiro Crew. I would like to use Break down context to compare the token usage of source code, documentation and error logs in a single session.

### Event check-in photo

![Check-in photo in the meeting room at Bitexco](../../../static/images/4-EventParticipated/4.2-Event2/image.png?featherlight=true)
Check-in photo
