# 🛠️ Lab 3: Build Your Cloud9 Workstation

**Duration:** 51 minutes
**Difficulty:** Introductory
**Day:** 1
**Environment:** AWS Cloud9 on Amazon Linux 2

---

## 📋 Lab Objectives

By the end of this lab, you will have:

- Created your own AWS Cloud9 environment on Amazon Linux 2
- Run `bootstrap.sh` to grow the root disk to 100 GB and install every tool the course needs
- Explored essential Terraform commands and their purposes
- Attached an IAM instance role and switched off Cloud9's managed credentials so Terraform can authenticate
- Created an ECS cluster with Terraform and verified it in the AWS Console
- Experienced the full Terraform lifecycle: `init`, `plan`, `apply`, `destroy`

---

## 🖥️ Exercise 3.1: Create Your Cloud9 Environment

Labs 1 and 2 were entirely console-based. From here on you need a terminal, so
this is where you build your workstation. You will use this environment for the
rest of the course, including the bonus labs.

### Step 1 — Navigate to Cloud9

1. Sign in to the **AWS Management Console**
2. In the top navigation bar, set the region to **US East (N. Virginia) us-east-1**
3. In the search bar, type **Cloud9** and select it from the results

### Step 2 — Create the Environment

1. Click **Create environment**
2. Set the **Name** to your assigned username (e.g., `user1`, `user2`, `user3`)
3. Configure the EC2 instance:

| Setting | Value |
|---------|-------|
| **Environment type** | New EC2 instance |
| **Instance type** | m5.large (8 GiB RAM + 2 vCPU) |
| **Platform** | **Amazon Linux 2** |
| **Timeout** | 30 minutes |
| **Connection** | **Secure Shell (SSH)** |

> **IMPORTANT:** Select **Secure Shell (SSH)** as the connection type. Do **not**
> use AWS Systems Manager (SSM) — it causes networking issues in later exercises.

4. Leave **VPC** and **Subnet** at their default values
5. Click **Create**

### Step 3 — Open the IDE

1. Wait for the environment to provision (this may take 1-2 minutes)
2. Click the **Open** link next to your environment name

> **IMPORTANT:** Every remaining command in this course runs inside the **Cloud9
> terminal** — the shell panel at the bottom of the IDE. If you do not see one,
> go to **Window > New Terminal**.

### Step 4 — Clone the Course Repository

```bash
cd ~/environment
git clone https://github.com/jwkidd3/fargate-ecs.git
```

```bash
# Confirm all five labs are present
ls ~/environment/fargate-ecs/lab-exercises/
```

---

## 🚀 Exercise 3.2: Run the Bootstrap Script

A fresh Cloud9 environment ships with a **10 GB** root disk and no Terraform.
One script fixes both.

### Step 1 — Read Before You Run

Never run a script you have not looked at. Open it and see what it will do:

```bash
cd ~/environment/fargate-ecs
less scripts/bootstrap.sh
```

Press `q` to exit. The script performs six steps:

| # | Step | What It Does |
|---|------|--------------|
| 1 | Grow the disk | Calls `ec2:ModifyVolume` to resize the root EBS volume to 100 GB, then runs `growpart` and `xfs_growfs` so the filesystem actually uses the new space |
| 2 | Terraform | Adds HashiCorp's official RPM repository and installs Terraform |
| 3 | AWS CLI v2 | Upgrades the preinstalled CLI (the ECR bonus lab needs `aws ecr get-login-password`, which v1 does not have) |
| 4 | Utilities | Installs `jq`, `tree`, `git`, `unzip` |
| 5 | Docker | Installs and starts Docker, and adds you to the `docker` group |
| 6 | Completion | Enables Terraform tab completion |

> **Why 100 GB?** The 10 GB default fills up quickly once you start building
> container images in the bonus labs. Resizing now avoids a confusing
> "no space left on device" failure later.

### Step 2 — Run It

```bash
./scripts/bootstrap.sh
```

The disk resize waits on AWS, so the whole run takes **3-5 minutes**. You will
see a `[ ok ]` line for each step as it completes.

> **Note:** The script is safe to re-run. Every step checks the current state
> first, so running it twice does no harm.

### Step 3 — Read the Summary

The script ends with an environment summary. Confirm all of the following:

```
  OS               Amazon Linux 2
  Disk (/)         99G total, ... free
  Terraform        Terraform v1.x.x
  AWS CLI          aws-cli/2.x.x ...
  Docker           Docker version ...
  AWS region       us-east-1
  AWS identity     arn:aws:sts::...
```

If the script finished with warnings, **show them to your instructor before
continuing** — most warnings mean a later lab will fail.

### Step 4 — Confirm the Disk Grew

```bash
df -h /
```

The **Size** column should read roughly `99G`. If it still says `10G`, see the
troubleshooting section at the end of this lab.

---

## 📖 Exercise 3.3: Understand Terraform Commands

### Step 1 — Explore the Help Output

Run the following to see all available Terraform commands:

```bash
terraform --help
```

Take a moment to read through the listed commands and their short descriptions.

### Step 2 — Review Essential Commands

The table below summarizes the commands you will use most frequently throughout this course:

| Command | Purpose | When to Use |
|---|---|---|
| `terraform init` | Initialize working directory | First time, or after adding providers |
| `terraform plan` | Preview changes | Before every apply |
| `terraform apply` | Create/update infrastructure | When ready to deploy |
| `terraform destroy` | Remove all infrastructure | When done with resources |
| `terraform state list` | List tracked resources | To see what Terraform manages |
| `terraform state show` | Show resource details | To inspect a specific resource |

> **Tip:** You can also run `terraform <command> --help` to get detailed help for any specific command. For example: `terraform plan --help`.

---

## 🔑 Exercise 3.4: Give Terraform Permission to Call AWS

Cloud9 supplies its own short-lived credentials by default, called **AWS managed temporary
credentials**. They are deliberately restricted — several of the API calls Terraform needs
are blocked outright — so they cannot be used for the rest of this course. Instead you will
attach an IAM role to the EC2 instance behind your Cloud9 environment, then switch the
managed credentials off.

### Step 1 — Attach the IAM Role to Your Instance

1. Open the **EC2 Console** and click **Instances** in the left sidebar
2. Find the instance named `aws-cloud9-<your-environment-name>-...`
3. Select it, then choose **Actions** > **Security** > **Modify IAM role**
4. In the dropdown, select **`Cloud9TerraformRole`**
5. Click **Update IAM role**

> **Note:** the role is already created for you. It grants everything the labs need and
> read-only access to IAM, which Lab 4 requires for its `data "aws_iam_role"` lookup.

### Step 2 — Turn Off AWS Managed Temporary Credentials

Return to the Cloud9 IDE:

1. Click the **gear icon** in the top-right corner to open **Preferences**
2. In the left sidebar, select **AWS Settings**
3. Turn **off** **AWS managed temporary credentials**

> **Why this matters:** while that toggle is on, Cloud9 injects its own restricted
> credentials into every shell, and they take precedence over the instance role. Terraform
> would then fail partway through `apply` with permission errors that look random.

### Step 3 — Remove Any Leftover Credentials File

Cloud9 may have written a credentials file that would still override the instance role:

```bash
rm -f ~/.aws/credentials
```

### Step 4 — Verify You Are Using the Role

```bash
aws sts get-caller-identity
```

You should see an ARN containing **`assumed-role/Cloud9TerraformRole`**, like this:

```
"Arn": "arn:aws:sts::001613358280:assumed-role/Cloud9TerraformRole/i-0abc123def456"
```

If the ARN still says `user/...` or `AWSCloud9...`, the managed credentials are still on
— recheck Step 2, then close and reopen your terminal tab.

### Step 5 — Verify Your AWS Region

Check the currently configured region:

```bash
aws configure get region
```

If the command returns blank or a region other than `us-east-1`, set it explicitly:

```bash
aws configure set region us-east-1
```

Confirm the region is now set:

```bash
aws configure get region
```

You should see:

```
us-east-1
```

---

## 🚀 Exercise 3.5: Create an ECS Cluster with Terraform

Now you will create a real AWS resource — an ECS cluster — using Terraform. This exercise walks through the complete `init` → `plan` → `apply` → `destroy` lifecycle and previews the ECS resources you will deploy in Labs 4 and 5.

### Step 1 — Create a Test Directory

```bash
mkdir ~/environment/terraform-test && cd ~/environment/terraform-test
```

### Step 2 — Create the Terraform Configuration

Create a file called `main.tf` and type the following content exactly. Replace `userX` with your assigned username (e.g., `user1`, `user2`, `user3`):

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_ecs_cluster" "test" {
  name = "userX-test-cluster"
}

output "cluster_name" {
  description = "Name of the ECS cluster"
  value       = aws_ecs_cluster.test.name
}

output "cluster_arn" {
  description = "ARN of the ECS cluster"
  value       = aws_ecs_cluster.test.arn
}
```

This configuration does the following:

- Declares the AWS provider from the HashiCorp registry (version 5.x)
- Configures the provider to use the `us-east-1` region
- Creates an **ECS cluster** — the same resource type you created manually in Lab 1
- Outputs the cluster name and ARN

### Step 3 — Initialize the Configuration

```bash
terraform init
```

Terraform will download the AWS provider plugin. You should see a message ending with:

```
Terraform has been successfully initialized!
```

Take a moment to explore what was created:

```bash
ls -la .terraform/
```

```bash
ls -la .terraform/providers/
```

The `.terraform/` directory stores the downloaded provider plugins and other metadata that Terraform needs.

### Step 4 — Preview the Changes

```bash
terraform plan
```

Terraform will show you what it intends to do. You should see:

```
Plan: 1 to add, 0 to change, 0 to destroy.
```

Notice how Terraform tells you **exactly** what it will create before it does anything. Compare this to the console, where you click "Create" and hope for the best.

### Step 5 — Apply the Configuration

```bash
terraform apply
```

When prompted, type **yes** and press Enter.

Terraform will create the ECS cluster and display the outputs:

```
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

Outputs:

cluster_arn = "arn:aws:ecs:us-east-1:123456789012:cluster/userX-test-cluster"
cluster_name = "userX-test-cluster"
```

### Step 6 — Verify in the AWS Console

1. Open the **ECS Console**: [https://console.aws.amazon.com/ecs](https://console.aws.amazon.com/ecs)
2. Click **Clusters** in the left navigation
3. Confirm that `userX-test-cluster` appears in the cluster list with **ACTIVE** status

You just created the same type of resource from Lab 1 — but with a single command instead of clicking through the console.

### Step 7 — Destroy the Cluster

```bash
terraform destroy
```

When prompted, type **yes** and press Enter. Terraform will remove the ECS cluster.

```
Destroy complete! Resources: 1 destroyed.
```

### Step 8 — Verify Cleanup

1. Return to the **ECS Console** and refresh the Clusters page
2. Confirm that `userX-test-cluster` is **no longer listed**

One command created the cluster. One command destroyed it. In Lab 4, you will use this same workflow to deploy an entire ECS Fargate stack — cluster, security groups, ALB, task definition, and service — all at once.

### Step 9 — Remove the Test Directory

```bash
cd ~/environment && rm -rf terraform-test
```

---

## ✅ Lab Summary

Use the checklist below to confirm you have completed all objectives:

- [ ] Cloud9 environment is running (m5.large, Amazon Linux, SSH, us-east-1)
- [ ] Course repository is cloned to `~/environment/fargate-ecs`
- [ ] Terraform is installed and `terraform version` returns a valid version
- [ ] You understand the essential Terraform commands (`init`, `plan`, `apply`, `destroy`, `state list`, `state show`)
- [ ] `aws sts get-caller-identity` returns an ARN containing `assumed-role/Cloud9TerraformRole`
- [ ] You created an ECS cluster with `terraform apply` and verified it in the console
- [ ] You destroyed the ECS cluster with `terraform destroy` and confirmed it was removed
- [ ] The test directory has been cleaned up

**Connection to next lab:** You just used Terraform to create and destroy a single ECS cluster. In Lab 4, you will use the same workflow to deploy an **entire ECS Fargate stack** — cluster, security groups, ALB, task definition, and service — from a single `main.tf` file.

---

## 🔍 Troubleshooting

### Cloud9 IDE does not open

Verify you are in the **us-east-1** region. Check that pop-ups are not blocked in your browser. Try refreshing the page. If the issue persists, delete the environment and recreate it.

### "Unable to access your environment"

Wait 1-2 minutes and try again. Cloud9 environments can take time to fully provision. If the error continues, delete and recreate the environment.

### "terraform: command not found"

- Re-run the bootstrap script: `./scripts/bootstrap.sh` (it is safe to run twice)
- Check whether the binary landed on your PATH:
  ```bash
  which terraform
  ```
- If the install step reported a failure, install it directly and tell your instructor:
  ```bash
  sudo yum install -y yum-utils
  sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/AmazonLinux/hashicorp.repo
  sudo yum -y install terraform
  ```

### The disk is still 10 GB after running bootstrap.sh

Check what the script reported. The resize is best-effort by design, so the
script continues installing tools even when it cannot grow the volume.

- **"Could not find the root EBS volume"** or **"ec2:ModifyVolume failed"** — your
  environment lacks EC2 permissions. Ask your instructor; the tools are still
  installed and Labs 3-5 will work on a 10 GB disk. Only the ECR bonus lab needs
  the extra space.
- **"volume was modified in the last 6 hours"** — AWS enforces a cooldown between
  EBS modifications. The volume may already be 100 GB at the AWS level while the
  filesystem has not caught up. Grow just the filesystem:
  ```bash
  sudo growpart $(lsblk -no pkname $(findmnt -no SOURCE /) | sed 's|^|/dev/|') 1
  sudo xfs_growfs -d /
  df -h /
  ```
- **The summary shows 99G but `df -h /` shows 10G** — the filesystem grow did not
  run. Use the two commands above.

### bootstrap.sh exits with "The AWS CLI was not found"

You are not in a Cloud9 terminal. Confirm you clicked **Open** on your Cloud9
environment and are typing into the shell panel at the bottom of the IDE, not a
local terminal on your own machine.

### "Permission denied" when running bootstrap.sh

The executable bit was lost in transit. Restore it:

```bash
chmod +x ~/environment/fargate-ecs/scripts/bootstrap.sh
```

### AWS Credentials Error

Terraform in this course authenticates through the **instance role**, not Cloud9's managed
credentials. If you hit credential or permission errors:

1. Run `aws sts get-caller-identity` — the ARN must contain `assumed-role/Cloud9TerraformRole`
2. If it shows `user/...` or `AWSCloud9...` instead, the managed credentials are still on:
   gear icon > **AWS Settings** > turn **off** **AWS managed temporary credentials**
3. Run `rm -f ~/.aws/credentials`, then close and reopen the terminal tab
4. If the ARN is still wrong, confirm in the **EC2 Console** that `Cloud9TerraformRole` is
   attached to your `aws-cloud9-*` instance (Actions > Security > Modify IAM role)

### "No valid credential sources found"

This means no credentials were found at all — the managed credentials are off (correct) but
the instance role is missing.

1. Open the **EC2 Console** > **Instances** > your `aws-cloud9-*` instance
2. Check **Actions** > **Security** > **Modify IAM role** — it should be `Cloud9TerraformRole`
3. Attach it if blank, then close and reopen the Cloud9 terminal tab

### "AccessDenied" or "UnauthorizedOperation" partway through `terraform apply`

Almost always the managed credentials are still on and are overriding the instance role.
Recheck Exercise 3.4 Steps 2 and 3, then re-run `terraform apply`.

### Terraform Init Fails to Download Provider

- Verify internet connectivity: `curl -s https://registry.terraform.io` should return a response
- Check that the HashiCorp repository was added correctly: `yum repolist | grep hashicorp`
- Ensure your `main.tf` file has no syntax errors: `terraform validate`
