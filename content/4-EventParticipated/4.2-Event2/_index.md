---
title: "Event 2"
date: 2026-10-24T09:00:00+07:00
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

## Event report on the First Cloud AI Journey (FCAJ) Meetup

On **Saturday, October 24, 2026**, I attended the First Cloud AI Journey meetup on the 26th floor of Bitexco Financial Tower in Ho Chi Minh City. The event ran from **9 a.m. to noon** and featured five sessions on AWS and AI agents.

### Event objectives

- Learn how to build an AI contact center that can hold a conversation in Vietnamese.
- Explore how teams share resources across AWS accounts and review application security before deployment.
- Understand how teams run AI agents, manage conversation context and use AI in software development.

### Highlights

1. **Hear, Think, Speak – Building a Vietnamese Voice-AI Contact Center on AWS**

   - **Kiệt Trần** (Revve AI) presented the architecture of an AI contact center on AWS. One of the team's goals was to bring response latency down to about **1.8 seconds** to make conversations feel more natural.
   - In the live demo, the AI placed a phone call and conducted an initial screening interview in Vietnamese for a Cloud Engineer position.

2. **AWS Resource Access Manager**

   - **Long Huỳnh** (Styl Solution) showed how teams use [AWS RAM](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html) to share resources across accounts in AWS Organizations. Sharing network resources can simplify central management and reduce the cost of duplicate infrastructure.
   - He also explained how IAM policies interact with [service control policies (SCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html). An SCP can restrict an action in a member account even when an IAM policy allows it.

3. **AWS Pentest with AWS Continuum and AWS Security Agent**

   - **Thịnh Nguyễn** (Styl Solution) walked through how teams review Terraform code and see security findings directly in GitHub pull requests or GitLab merge requests.
   - He also discussed using [AWS Security Agent](https://docs.aws.amazon.com/securityagent/latest/userguide/what-is.html) for automated penetration testing in system integration testing (SIT) or user acceptance testing (UAT) environments before a production release.

4. **Amazon Bedrock AgentCore**

   - **Xuân An** (Lead, AWS Student Builder Group HCMUTE) introduced [AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html) and explained how microVMs isolate individual agent sessions. He also discussed EC2 Spot in the context of operating costs.
   - In [AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-types.html), short-term memory records exchanges within a session. Long-term memory processes information in the background so an agent can recall relevant details in later sessions.

5. **Kiro Crew**

   - **Khoa Kiều** (Tech Lead at ACB) and **Nghi Danh** (AWS Community Builder) discussed how AI agents can support code reviews and system checks around the clock.
   - During the Q&A, they demonstrated **Artifacts** by having Kiro Crew collect job listings and turn the data into a chart directly in the chat.
   - They used **Break down context** to show how many tokens each component consumed. [Auto Compact](https://kiro.dev/docs/crew/chat/sessions/) summarizes earlier exchanges when context usage reaches a configured threshold. The speakers discussed **70–90%** as an example range.

### What I learned

- The pause between turns makes a noticeable difference in a voice conversation. Hearing the screening call helped me understand why the team paid attention to every second of response time.
- I learned to distinguish agent memory from context compaction. Memory helps an agent recall information from previous conversations. Compaction makes room for new information in the current conversation.

### Applying these lessons during my internship

- In [week 2](../../1-Worklog/1.2-Week2/), I studied a case where an action was allowed by IAM but denied in a particular AWS Region. The AWS RAM session helped me understand why I should also check the restrictions that the organization applies to the account.
- In [week 9](../../1-Worklog/1.9-Week9/), I practiced reading `terraform plan` to see which resources Terraform would add, change or delete. When using AI for code review, I could ask an agent to explain a particular change and compare its explanation with the plan before applying it.

### My experience at the event

I enjoyed seeing two different uses of AI in recruitment. In the first session, I heard an AI agent conduct a phone interview in Vietnamese. In the last session, I saw Kiro Crew turn job listings into a chart.

My favorite part was the Q&A about managing context in **Kiro Crew**. I would like to add source code, documentation and error logs to a single session and use **Break down context** to see which takes up the most tokens.
