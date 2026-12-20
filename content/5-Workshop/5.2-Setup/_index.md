---
title: "Prerequisites"
date: 2026-12-20T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

We will download the project, check our AWS account and prepare the configuration files. Review the [cost estimate](../../2-Proposal/_index.md) and [cleanup steps](../5.8-Cleanup/_index.md) before creating resources in section 5.3.

### Step 1. Open a Bash shell

Use the same shell for the remaining steps so that the tools can find the project files and AWS configuration.

| Operating system | Getting started |
| --- | --- |
| Windows | Install [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/en-us/windows/wsl/install) and open Ubuntu from the Start menu. Install the tools and download the project inside Ubuntu. |
| macOS | Open Terminal, type `bash` and press Enter. |
| Linux | Open a terminal. If the current shell is different, type `bash` to switch to Bash. |

### Step 2. Download the project from GitHub

Open the [workshop repository](https://github.com/LuanThanh2/Deploying-a-Microservices-Based-Application-on-Amazon-EKS) on the `main` branch and select **Code**. Choose one of the following download methods.

![The Code menu on GitHub with the HTTPS copy button and Download ZIP highlighted](../../../static/images/5-Workshop/retail-store/guide-github-download.png)

#### Option 1. Clone with Git

If [Git](https://git-scm.com/downloads) is installed, open a terminal in the directory where we want to keep the project. The first command downloads the repository into a new folder called `retail-store-eks`. The second opens that folder.

```bash
git clone https://github.com/LuanThanh2/Deploying-a-Microservices-Based-Application-on-Amazon-EKS.git retail-store-eks
cd retail-store-eks
```

#### Option 2. Download a ZIP file

Select **Download ZIP** as shown above or [download the main branch as a ZIP file](https://github.com/LuanThanh2/Deploying-a-Microservices-Based-Application-on-Amazon-EKS/archive/refs/heads/main.zip). Extract the archive and open a terminal in the folder whose name ends in `-main`. In VS Code, choose **File → Open Folder** to open the extracted folder, then **Terminal → New Terminal** and select Bash.

#### Check the project directory

Run `ls`. If the output shows just one directory ending in `-main`, open that directory. The project root should contain all five folders shown below.

![The five directories from 01 for Terraform state to 05 for the Retail Store manifests](../../../static/images/5-Workshop/retail-store/guide-folders.png)

Folders `01` through `04` contain Terraform configurations for S3, the VPC, the EKS cluster and the data services. Folder `05` contains the Kubernetes manifests for the five microservices. Kubernetes pulls version `1.3.0` of the container images from Amazon ECR Public.

### Step 3. Install and check the tools

Select a tool name to open its installation guide. On Windows, use the Linux packages inside the WSL environment from step 1.

| Tool | How we use it |
| --- | --- |
| [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) | Check the AWS identity and configure access to EKS. |
| [Terraform](https://developer.hashicorp.com/terraform/install) | Provision AWS infrastructure. Folders 03 and 04 require version `1.12.0` or later. |
| [kubectl](https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html) | Deploy and inspect the application. Choose a version within one minor version of the Kubernetes version on EKS. |
| [jq](https://jqlang.org/download/) and [curl](https://curl.se/download.html) | Read JSON and check the storefront’s HTTP response. |
| [K9s](https://k9scli.io/topics/install/) | Optionally inspect nodes and Pods in a terminal. |

```bash
aws --version
terraform version
kubectl version --client
command -v jq curl
```

The first three commands show version numbers. The last one should print paths for both `jq` and `curl`.

### Step 4. Verify the AWS account and Region

Sign in to the [AWS Management Console](https://console.aws.amazon.com/console/home?region=us-east-1) with the lab account. Open **Region** at the top right and choose United States (N. Virginia), region code `us-east-1`.

![The Northern Virginia Region selector in the AWS Console](../../../static/images/5-Workshop/retail-store/guide-region.png)

In the terminal, [configure AWS CLI authentication](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-authentication.html). The CLI can use a different identity from the one signed in to the browser.

<details>
<summary>Sign in with IAM Identity Center if the organization uses it</summary>

To create a profile, run `aws configure sso` and follow the [AWS instructions](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html). Use the sign-in URL and IAM Identity Center Region provided by the organization. This Region can differ from the deployment Region.

Replace `lab` below with the profile name.

```bash
export AWS_PROFILE=lab
aws sso login --profile "$AWS_PROFILE"
```

</details>

Check which account the terminal is using.

```bash
aws sts get-caller-identity --region us-east-1
```

Compare `Account` with the account ID in the console and `Arn` with the assigned identity. If they do not match, check the selected profile before continuing.

<details>
<summary>Permissions needed for the remaining exercises</summary>

- Manage S3, VPC, EC2, EKS, Elastic Load Balancing, RDS, DynamoDB, ElastiCache, SQS and Secrets Manager.
- Create IAM roles, attach policies and pass roles to services using `iam:PassRole`.
- Access EKS to deploy the application, read logs and use `services/proxy` for testing. If Terraform and kubectl use separate identities, grant each identity the access it needs.
- View CloudWatch metrics. Creating alarms is only required for the optional exercise in section 5.7.

</details>

### Step 5. Prepare the configuration files

In each of the `02`, `03` and `04` folders, copy both templates and remove `.example` from the copies to get `terraform.tfvars` and `lab.tfvars`. Keep any existing files.

![The lab.tfvars.example and terraform.tfvars.example templates in the EKS directory on GitHub](../../../static/images/5-Workshop/retail-store/guide-github-tfvars.png)

In section 5.3, we start with the S3 bucket in folder `01`. In that folder, run `terraform apply` without `-var-file`.

For each of the three folders with `lab.tfvars`, follow the configuration steps in its section, then open a terminal in that folder and run these commands in order.

```bash
terraform init
terraform plan -var-file=lab.tfvars
terraform apply -var-file=lab.tfvars
```

Review the resources Terraform will create, change or delete before entering `yes`.

[Next · 5.3. Create the S3 backend and VPC](../5.3-Network/_index.md)
