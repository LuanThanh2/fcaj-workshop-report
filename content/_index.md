---
title: "Internship Report"
date: 2026-10-01
weight: 1
chapter: false
---

# Internship Report

## Deploying a Microservices Application on Amazon EKS

This project uses the AWS Retail Store sample application to demonstrate how to deploy five services on Amazon EKS. Terraform manages the AWS infrastructure. Kubernetes manages the version and configuration of each service. The report shows how the services communicate, access data and process a test order.

[Architecture and costs](2-proposal/) · [Run the workshop](5-workshop/) · [Review the test results](5-workshop/5.7-verify/)

### Student information

<div style="display:flex;gap:1.6rem;flex-wrap:wrap;align-items:flex-start;margin:1.2rem 0 1.6rem">
<div style="width:168px;max-width:100%;border-radius:6px;overflow:hidden">

![Võ Đàm Thành Luân](../static/images/avatar.jpg)

</div>
<dl style="flex:1 1 320px;margin:0;overflow-wrap:anywhere">
<dt style="font-size:.88em;font-weight:600;color:#465b70">Full Name</dt><dd style="margin:0 0 .46rem 0">Võ Đàm Thành Luân</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">University</dt><dd style="margin:0 0 .46rem 0">Ho Chi Minh City University of Technology and Engineering</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">Major</dt><dd style="margin:0 0 .46rem 0">Information Security</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">Class</dt><dd style="margin:0 0 .46rem 0">22162A</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">Internship Company</dt><dd style="margin:0 0 .46rem 0">Amazon Web Services Viet Nam Company Limited</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">Internship Position</dt><dd style="margin:0 0 .46rem 0">Workforce Bootcamp - First Cloud AI Journey</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">Internship Duration</dt><dd style="margin:0 0 .46rem 0">From 01/10/2026 to 31/12/2026</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">Email</dt><dd style="margin:0 0 .46rem 0">thanhluanvodam7@gmail.com</dd>
<dt style="font-size:.88em;font-weight:600;color:#465b70">Phone Number</dt><dd style="margin:0 0 .46rem 0">0866473785</dd>
</dl>
</div>

### Report contents

1. [Worklog](1-worklog/) covers twelve weeks from October 1 through December 19.
2. [Proposal](2-proposal/) presents the problem, design, budget and risks.
3. [Technical blog](3-blogsposted/) examines how a Go listener and AWS Lambda transfer data from ElastiCache for Redis to DynamoDB.
4. [Events attended](4-eventparticipated/).
5. [Workshop](5-workshop/) includes eight steps from preparation through cleanup.
6. [Self-evaluation](6-self-evaluation/) reflects on the lab.
7. [Experience and feedback](7-feedback/) discusses learning and improvements.

**Scope as of December 20, 2026.** Terraform manages the infrastructure in stages 01–04. Stage 05 deploys five Kubernetes services using prebuilt `1.3.0` images from Amazon ECR Public. Building images and automating releases remain future work.
