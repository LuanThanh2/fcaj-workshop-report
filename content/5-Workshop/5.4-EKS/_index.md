---
title: "Create the EKS cluster"
date: 2026-12-20T00:00:00+07:00
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

### Step 1. Create the cluster for Retail Store

We prepared three private subnets in the previous section. Now we will place the EC2 instances that run the application in those subnets and let Amazon EKS manage the Kubernetes control plane.

Open a terminal in `03_EKS_terraform-manifests_with_addons`. Enter the bucket name from [section 5.3](../5.3-Network/_index.md) in two places. Terraform writes the EKS state and reads the network settings from the VPC state.

| File | What to check |
| --- | --- |
| `c1_versions.tf` | Set `bucket` for the EKS backend. Keep `key = "eks/dev/terraform.tfstate"`. |
| `c3_remote-state.tf` | Use the same `bucket` to read the VPC state. Keep the key starting with `vpc/`. |
| `terraform.tfvars` | Replace the example in `admin_ipv4s` with the administrator’s public IPv4 address. The file `c7_eks_cluster.tf` adds `/32` automatically. Check `cluster_version` against the [supported EKS versions](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html) in `us-east-1`. |
| `lab.tfvars` | For a new cluster, enable the cluster and both node groups, set `spot_desired_size = 3`, and change `enable_eks_addons` from the template value of `true` to `false`. We will enable the add-ons in step 4 after connecting to the cluster. |

> For a cluster with add-ons already installed, keep `enable_eks_addons = true` to avoid removing them.

{{< lab-commands "eks" "Configure and create a new cluster and two node groups" >}}

### Step 2. Check the cluster in the AWS Console

Open [Amazon EKS](https://console.aws.amazon.com/eks/home?region=us-east-1#/clusters) → **Clusters** and select retail-dev-eksdemo1. Under Cluster info, wait until Status reads Active.

![The retail-dev-eksdemo1 cluster and its Active status](../../../static/images/5-Workshop/retail-store/guide-eks-active.png)

Active confirms that the Kubernetes control plane is ready. To check networking, open **Networking** on the cluster page.

![VPC, three subnets and cluster security group fields on the EKS page](../../../static/images/5-Workshop/retail-store/guide-eks-net.png)

Compare the VPC and three Subnets with section 5.3. Note the current Cluster security group. We will use it to verify access to MySQL. IDs can change after cluster recreation.

### Step 3. Inspect the machines that will run the store

First, check Cluster health and Node health issues. The two zeros show how many issues EKS reported when we took this screenshot.

![EKS reported no cluster or node health issues at capture time](../../../static/images/5-Workshop/retail-store/guide-node-health.png)

To see the actual machines, select **Compute → Node groups**. The On-Demand group maintains one instance. The Spot group requests three within a range of one to five. These bounds alone do not scale nodes in response to traffic.

The command below sets the current kubectl context to `retail-dev-eksdemo1`. Check the context name before deploying.

{{< lab-commands "context" "Connect kubectl and check each node’s capacity type" >}}

Open K9s, type `:nodes` and press **Enter**. When capacity is available, look for 4 Ready nodes. After recreating a cluster, update kubeconfig so K9s connects to its new endpoint.

### Step 4. Install add-ons and check Pod capacity

In 03 → lab.tfvars, set `enable_eks_addons = true`. Review and apply the plan. In K9s, select the kube-system namespace and type `:pods`.

{{< lab-commands "addons" "Install add-ons and check capacity" >}}

- CoreDNS, aws-node and kube-proxy let Pods discover and reach services.
- AWS Load Balancer Controller provisions the public entry point when we deploy the Ingress.
- Pod Identity Agent, Secrets Store CSI Driver and ASCP provide access to credentials. EBS CSI supports volumes for Pods.

Is there room for the store? During our lab, the four nodes had a combined limit of 35 Pods. System components used 30 slots.

![Of the 35 slots, 30 were in use by system Pods and five remained for the store](../../../static/images/5-Workshop/retail-store/guide-pods-en.svg)

That left 5 slots, one for each service. If a Pod stays Pending, open **Events** and check each node’s Pod limit, CPU and memory.

[Next, set up storage for the store](../5.5-Data/_index.md).
