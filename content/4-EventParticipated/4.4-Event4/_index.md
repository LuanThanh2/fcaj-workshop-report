---
title: "Event 4"
date: 2026-11-21
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

## Event report on AWS Student Community Day Vietnam 2026

On the morning of Saturday, November 21, 2026, I attended AWS Student Community Day Vietnam 2026 on the 26th floor of Bitexco Financial Tower in Ho Chi Minh City. The AWS Student Builder Groups at HUFLIT, HCMUTE, PTIT and SGU jointly organized the three-hour event.

### Event objectives

- Help students learn how companies protect their cloud environments.
- Give students from different universities a chance to present technical topics they care about.
- Bring together students exploring cloud computing and AI in Ho Chi Minh City.

### Highlights

1. Security in enterprise cloud environments

   - The speakers shared their experience securing cloud environments in the workplace.
   - The talk brought up a question from my AWS lab. When several applications run on the same cluster, which resources does each application need to access?

2. Supporting young developers

   - The speakers described their experience helping young developers learn and build their programming skills.
   - One small way I could get involved on campus would be to work through a lab with other students and share how we solved the problems we ran into.

3. Presentations by the four AWS Student Builder Groups

   - Representatives from each university took the stage to share a technical topic their group had explored.
   - I paid attention to how each group chose its main points and explained them to students from other universities.

4. Quiz Quest and Word Quest

   - The organizers ran two games that invited the audience to answer questions for a chance to win prizes.

### What I learned

- Reading an architecture diagram – I can follow each connection to identify which application sends a request, whether it reads or writes data and what permissions it needs.
- Presenting a lab – Starting with a familiar situation makes it easier for the audience to understand what each AWS service does.

### Applying these lessons during my internship

The cloud security talk took place during [week 8 of my internship](../../1-Worklog/1.8-Week8/_index.md), when I was learning how to grant permissions to applications on Amazon EKS. Two customer actions in my [Retail Store project proposal](../../2-Proposal/_index.md) helped me explain how this works.

- Adding an item to the cart – The Carts service needs permission to read and update cart data in DynamoDB.
- Placing an order – The Orders service needs permission to send a message about the order to an Amazon SQS queue.

The two services run on the same EKS cluster but need different permissions. This example helped me understand why the project uses separate IAM roles for Carts and Orders.

### My experience at the event

What I liked most was seeing fellow students both organize the event and give the talks. Listening to them, I wondered which part of my lab I would choose if I had just a few minutes to present it. For Retail Store, I would start with a customer clicking Add to cart and explain where the application stores the data.

The room got particularly lively during Quiz Quest and Word Quest. I also had the chance to meet students from other universities who share my interest in cloud computing and AI.

### Event check-in photo

![Selfie in the event hall at AWS Student Community Day Vietnam 2026](../../../static/images/4-EventParticipated/4.4-Event4/image.png?featherlight=true)
Check-in photo
