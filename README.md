<p align="center"><img src="docs/diagrams/banner.svg" alt="AWS Terraform Multi-Environment Infrastructure: VPC, ALB, Auto Scaling and S3 remote state, built step by step" width="100%"></p>

<p align="center">
A production-style AWS network, load balancer and auto scaling setup, built with <b>Terraform modules</b> and <b>remote state in S3</b>.<br>
Built, tested, broken on purpose, fixed and destroyed again, step by step.
</p>

<p align="center">
<img alt="Terraform" src="https://img.shields.io/badge/Terraform-1.16.5-7B42BC?logo=terraform&logoColor=white">
<img alt="AWS provider" src="https://img.shields.io/badge/AWS%20provider-5.100.0-FF9900?logo=amazonaws&logoColor=white">
<img alt="Region" src="https://img.shields.io/badge/Region-ap--south--1%20(Mumbai)-232F3E">
<img alt="State" src="https://img.shields.io/badge/State-S3%20%2B%20lock%20file-3F8624">
<img alt="Status" src="https://img.shields.io/badge/Dev%20environment-built%20%26%20destroyed-lightgrey">
</p>

---

## Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [Tech stack](#3-tech-stack)
4. [Repository structure](#4-repository-structure)
5. [How I worked: workflow and notes](#5-how-i-worked-workflow-and-notes)
6. [Step-by-step build (Steps 1 to 14)](#6-step-by-step-build)
7. [Errors and troubleshooting](#7-errors-and-troubleshooting)
8. [Security](#8-security)
9. [Clean up](#9-clean-up)
10. [How to reproduce this project](#10-how-to-reproduce-this-project)

---

<p align="center"><img src="docs/diagrams/sec-overview.svg" alt="1. Overview" width="100%"></p>

## 1. Overview

**What this project is.** A complete AWS environment written as code with Terraform. One command builds a network, a load balancer and a group of web servers that heal themselves. One command removes everything again.

**Why I built it.** I wanted real hands-on practice with the things a DevOps / SRE engineer does every day:

- split infrastructure into reusable **modules**
- keep **state** in a safe shared place (S3) with **locking**
- read a **plan** before every change
- find and fix **drift** and **partial applies**
- **import** a resource that already exists
- **destroy** everything and prove it is gone

I started from reference code, built my own repository, and changed and fixed it for my own AWS account. I ran every command myself, took a screenshot at each important point and wrote a notes file for each step (see [`docs/`](docs/)). The replay of all steps was done on **29 and 30 November 2026**. The first build and the code changes were done in October 2026.

### What was built

| | |
|---|---|
| Region | `ap-south-1` (Mumbai), 3 Availability Zones |
| Dev environment | **30 AWS resources** in 4 modules |
| Standalone practice | **7 AWS resources** in one folder (no modules) |
| State backend | S3 bucket with versioning, encryption and public access blocked. Locking with an S3 lock file (`use_lockfile = true`) |
| Naming | every resource starts with `jb-` |

### Scope

- The `dev` environment was deployed, tested and destroyed. The code is split into modules plus one folder per environment (`envs/dev`), so more environments can be added the same way.
- I ran Terraform by hand from the terminal. Section 5 shows the exact Terraform and Git workflow I used.
- It is a **learning project**. Every practice resource was destroyed after use.
- I also tracked each step as a ticket in Jira by myself, for practice.

---

<p align="center"><img src="docs/diagrams/sec-architecture.svg" alt="2. Architecture" width="100%"></p>

## 2. Architecture

### 2.1 Dev environment (30 resources)

The moving dots show requests (orange and pink), health checks (green) and outbound traffic through the NAT gateway (amber, dashed).

<p align="center"><img src="docs/diagrams/architecture-request-flow.svg" alt="Animated diagram: a user request goes through the internet gateway to the load balancer, then to one of two servers in private subnets. Servers reach the internet only through the NAT gateway." width="100%"></p>

Same design as a simple diagram:

```mermaid
flowchart LR
    subgraph vpc["VPC 10.0.0.0/16 - ap-south-1"]
        direction LR
        subgraph pub["3 public subnets (1a, 1b, 1c)"]
            alb["Application Load Balancer<br/>jb-app-dev-alb"]
            nat["NAT gateway<br/>(1 only, to save cost)"]
        end
        subgraph priv["3 private subnets (1a, 1b, 1c)"]
            asg["Auto Scaling Group<br/>jb-app-dev-asg<br/>min 1 / desired 2 / max 4<br/>t3.micro, Amazon Linux 2023<br/>app on :8080"]
        end
        alb -->|":8080 (health check /health)"| asg
        asg -->|outbound only| nat
    end

    user([User / browser]) -->|HTTP :80| alb
    nat --> igw["Internet gateway"] --> net(["Internet"])
    iam["IAM role + instance profile<br/>(least privilege)"] -.-> asg
    sm["Secrets Manager<br/>jb/dev/app-secret"] -.->|read one secret| iam
```

**How a request travels:** the user reaches the load balancer on port 80. The load balancer checks `/health` on each server and sends traffic only to healthy servers on port 8080. The servers sit in **private subnets** and have **no public IP**. They go out to the internet only through the NAT gateway.

| Module | Resources | What it creates |
|---|---|---|
| `network` | 18 | VPC, 3 public + 3 private subnets, internet gateway, Elastic IP, NAT gateway, 2 route tables, 6 route table associations |
| `security` | 6 | IAM role, IAM policy, policy attachment, instance profile, 2 security groups (`jb-app-dev-alb-sg`, `jb-app-dev-app-sg`) |
| `alb` | 3 | Application Load Balancer, target group (port 8080, health check `/health`), HTTP:80 listener |
| `compute` | 3 | Launch template, Auto Scaling Group, CPU target tracking policy (60%) |
| **Total** | **30** | `terraform state list` shows 33 lines = 30 resources + 3 data sources |

**Security rules**

| Security group | Inbound | Source |
|---|---|---|
| `jb-app-dev-alb-sg` | TCP 80 and 443 | internet (`0.0.0.0/0`) |
| `jb-app-dev-app-sg` | TCP 8080 | **only** the ALB security group |

### 2.2 State layout (remote backend)

```mermaid
flowchart LR
    boot["modules/backend-bootstrap<br/>(run once, local state)"] -->|creates| bucket[("S3 bucket<br/>jb-tfstate-aps1-d14j2<br/>versioning + encryption<br/>public access blocked")]
    dev["envs/dev"] -->|"envs/dev/terraform.tfstate"| bucket
    imp["envs/import-demo"] -->|"envs/import-demo/terraform.tfstate"| bucket
    sa["standalone"] -->|"standalone/terraform.tfstate<br/>(moved from local)"| bucket
```

| Configuration | Where its state lives |
|---|---|
| `modules/backend-bootstrap` | local file (never committed) |
| `envs/dev` | S3 key `envs/dev/terraform.tfstate` |
| `envs/import-demo` | S3 key `envs/import-demo/terraform.tfstate` |
| `standalone` | local first, then moved to S3 key `standalone/terraform.tfstate` |

Locking uses an **S3 lock file** (`use_lockfile = true`, needs Terraform 1.10 or newer). The bootstrap also created a DynamoDB table `jb-tf-state-lock`, but dev does not use it (the line is commented out in `backend.tf`).

### 2.3 Standalone practice setup (7 resources)

```mermaid
flowchart LR
    b([Browser]) -->|HTTP :80| igw[Internet gateway] --> ec2["1 EC2 web server<br/>public subnet, Apache"]
    subgraph vpc["VPC jb-standalone-vpc 10.0.0.0/16"]
        ec2
    end
```

VPC, public subnet, internet gateway, route table, route table association, security group (port 80 only) and one EC2 server.

---

<p align="center"><img src="docs/diagrams/sec-stack.svg" alt="3. Tech stack" width="100%"></p>

## 3. Tech stack

| Area | Tools |
|---|---|
| Infrastructure as Code | Terraform 1.16.5, AWS provider 5.100.0 |
| Cloud | AWS: VPC, EC2, Auto Scaling, ALB, IAM, S3, Secrets Manager, DynamoDB |
| CLI and scripting | AWS CLI 2.37.10, Bash, `curl`, AWS CLI `--query` filters |
| Version control | Git 2.53.0, GitHub |
| Workstation | Ubuntu on WSL, VS Code |
| Server OS | Amazon Linux 2023, small Python web server run by `systemd` |

---

<p align="center"><img src="docs/diagrams/sec-structure.svg" alt="4. Repository structure" width="100%"></p>

## 4. Repository structure

```text
aws-terraform-multi-env-infra/
├── modules/
│   ├── backend-bootstrap/   # state bucket + lock table (run once)
│   ├── network/             # VPC, subnets, gateways, route tables
│   ├── security/            # IAM role, policy, security groups
│   ├── alb/                 # load balancer, target group, listener
│   └── compute/             # launch template, auto scaling group
│       └── templates/user_data.sh.tpl   # start-up script for the servers
├── envs/
│   ├── dev/                 # root module that calls the 4 modules
│   └── import-demo/         # terraform import practice
├── standalone/              # single-folder setup (no modules)
├── docs/
│   ├── step notes (one file per step)
│   └── screenshots/         # all screenshots used in this README
├── .gitignore               # state files, .tfvars and .terraform/ are ignored
└── README.md
```

**Step notes in `docs/`:**
[Step 1](docs/step-01-environment-setup-and-aws-access.md) ·
[Step 2](docs/step-02-source-code-and-git-repository.md) ·
[Step 3](docs/step-03-remote-state-backend.md) ·
[Step 4](docs/step-04-network-module-region.md) ·
[Step 5](docs/step-05-dev-network-deployment.md) ·
[Step 6](docs/step-06-security-module.md) ·
[Step 7](docs/step-07-alb-module.md) ·
[Step 8](docs/step-08-compute-module.md) ·
[Step 9](docs/step-09-app-verification.md) ·
[Step 10](docs/step-10-state-and-lock.md) ·
[Step 11](docs/drift-demo.md) ·
[Step 12](docs/step-12-terraform-import.md) ·
[Step 13](docs/step-13-destroy-and-cleanup.md) ·
[Step 14](docs/step-14-standalone.md)

---

<p align="center"><img src="docs/diagrams/sec-workflow.svg" alt="5. How I worked: workflow and notes" width="100%"></p>

## 5. How I worked: workflow and notes

### 5.0 The big picture: code to cloud

<p align="center"><img src="docs/diagrams/flow-code-to-cloud.svg" alt="Animated diagram: I write Terraform code in VS Code, push it to GitHub, run Terraform commands against AWS, and keep the state in an S3 bucket." width="100%"></p>

### 5.1 Terraform workflow (used in every step)

```mermaid
flowchart LR
    A["Edit code"] --> B["terraform init"] --> C["terraform validate"] --> D["terraform plan"]
    D --> E{"Plan is what<br/>I expect?"}
    E -- no --> A
    E -- yes --> F["terraform apply"] --> G["Verify:<br/>plan again, AWS CLI,<br/>console, curl"]
    G --> H["Write notes<br/>+ git commit + push"]
    G --> I["terraform destroy<br/>at the end of the session"]
```

Rules I followed:

- Always run `plan` and **read the summary** (`X to add, Y to change, Z to destroy`) before typing `yes`.
- Run `plan` again after `apply`. The goal is **No changes**.
- Check the real result in AWS (CLI and console). "No changes" does not prove the app works.
- Destroy at the end of the session and check that nothing is left.

### 5.2 Git and notes workflow (used in every step)

After each step I wrote a notes file, checked it for secrets, and pushed only that file:

```bash
cat > docs/step-XX-name.md << 'EOF'
...notes...
EOF

grep -nE 'AKIA|ASIA|[0-9]{12}|arn:aws|@gmail' docs/step-XX-name.md   # no output = clean
git status
git add docs/step-XX-name.md          # never "git add ." (keeps tfvars/state out)
git commit -m "docs: add Step XX ... notes"
git push
```

### 5.3 Where each step changed the code

This table shows **what I wrote or changed in each step, and where**.

| Step | What changed | Files |
|---|---|---|
| 1 | Tools and AWS access only. No code. | - |
| 2 | Created my own repo, copied 5 modules + `envs/dev` | whole project |
| 3 | Own tags, region `us-east-1` to `ap-south-1` | `modules/backend-bootstrap/main.tf`, `variables.tf` |
| 4 | Availability Zones to `ap-south-1a/b/c` | `modules/network/variables.tf` |
| 5 | Backend to S3, `name_prefix = "jb-app-dev"`, modules switched on one by one | `envs/dev/backend.tf`, `main.tf`, `outputs.tf` |
| 6 | Security module on, secret ARN in a git-ignored file | `envs/dev/main.tf`, `terraform.tfvars` (not committed) |
| 7 | ALB module on, output `alb_dns_name` | `envs/dev/main.tf`, `outputs.tf` |
| 8 | Compute module: public Amazon Linux 2023 image, new start-up script, `app_port` variable, health check grace period 60 to 120 s | `modules/compute/*`, `envs/dev/main.tf` |
| 9 | No code change. Troubleshooting and tests. | - |
| 10 | No code change. Lock test and partial-apply fix. | - |
| 11 | No code change. Drift demo. | - |
| 12 | New practice folder for import | `envs/import-demo/*` |
| 13 | No code change. Destroy and verify. | - |
| 14 | New single-folder setup. SSH rule removed, Amazon Linux 2023, own prefix `jb-standalone`, state moved to S3 | `standalone/*` |

---

<p align="center"><img src="docs/diagrams/sec-steps.svg" alt="6. Step-by-step build" width="100%"></p>

## 6. Step-by-step build

<p align="center"><img src="docs/diagrams/build-journey.svg" alt="Animated timeline of the 14 build steps" width="100%"></p>

Every step has the same shape: **goal, theory, what I did, commands, result, screenshots**. In the screenshots the account ID, user ID, email and public IPs are hidden.

| # | Step | Result |
|---|---|---|
| 1 | [Tools and AWS access](#step-1-tools-and-aws-access) | CLI works with an IAM user |
| 2 | [Own Git repository](#step-2-own-git-repository) | Code on GitHub |
| 3 | [Remote state backend](#step-3-remote-state-backend) | S3 bucket + lock table (5 resources) |
| 4 | [Network module](#step-4-network-module) | AZs changed to Mumbai |
| 5 | [Dev network deployment](#step-5-dev-network-deployment) | 18 resources built and destroyed |
| 6 | [Security module](#step-6-security-module) | 24 resources (18 + 6) |
| 7 | [Load balancer module](#step-7-load-balancer-module) | 27 resources, 503 as expected |
| 8 | [Compute module](#step-8-compute-module) | 30 resources, 2 servers running |
| 9 | [App test and self-healing](#step-9-app-test-and-self-healing) | 200 OK, replacement server |
| 10 | [State and locking](#step-10-state-and-locking) | Lock error seen, partial apply fixed |
| 11 | [Drift demo](#step-11-drift-demo) | Manual delete found and restored |
| 12 | [Terraform import](#step-12-terraform-import) | Existing bucket brought under Terraform |
| 13 | [Destroy and clean up](#step-13-destroy-and-clean-up) | 30 destroyed, nothing left |
| 14 | [Standalone and state migration](#step-14-standalone-and-state-migration) | 7 resources, state moved to S3 |

### Step 1: Tools and AWS access

<p align="center"><img src="docs/diagrams/step-01-flow.svg" alt="Animated flow diagram for Step 1: Tools and AWS access" width="100%"></p>

**Goal.** Get a safe workstation that can talk to AWS.

**Theory.** Terraform needs an AWS identity. I did not use the root user. I made an IAM user `terraform-jb-user` for the CLI. It has `AdministratorAccess` because this is a learning account.

**What I did**

- Checked Terraform, AWS CLI and Git versions (Terraform 1.10 or newer is needed for S3 lock files).
- Created a new access key for the CLI and deleted the old one (check "Last used" first).
- Ran `aws configure` (region `ap-south-1`) and confirmed the identity.
- Ran read-only pre-flight checks to be sure nothing was already running.
- Set a monthly AWS Budget alert for practice.

**Commands**

```bash
terraform version
aws --version
git --version
git config --global user.name
aws configure                       # region: ap-south-1, output: json
aws sts get-caller-identity         # which identity is the CLI using?
aws iam list-attached-user-policies --user-name terraform-jb-user
aws s3api get-bucket-versioning --bucket jb-tfstate-aps1-d14j2

# pre-flight (read only)
aws dynamodb list-tables --region ap-south-1
aws secretsmanager list-secrets --region ap-south-1 --query "SecretList[].Name"
aws ec2 describe-instances --region ap-south-1 --filters Name=instance-state-name,Values=pending,running --query "Reservations[].Instances[].InstanceId"
aws ec2 describe-nat-gateways --region ap-south-1 --query "NatGateways[?State!='deleted'].NatGatewayId"
aws elbv2 describe-load-balancers --region ap-south-1 --query "LoadBalancers[].LoadBalancerName"
aws ec2 describe-addresses --region ap-south-1 --query "Addresses[].PublicIp"
```

**Result**

| Check | Result |
|---|---|
| Terraform / AWS CLI / Git | 1.16.5 / 2.37.10 / 2.53.0 |
| CLI identity | `terraform-jb-user` |
| State bucket versioning | Enabled |
| Running servers, NAT gateways, load balancers, Elastic IPs | none |

<p align="center"><img src="docs/screenshots/s01-01-tool-versions.jpg" alt="Tool versions: Terraform 1.16.5, AWS CLI 2.37.10, Git 2.53.0. The Git name check is also shown (email hidden)." width="900"><br><sub><b>Screenshot 1.1.</b> Tool versions: Terraform 1.16.5, AWS CLI 2.37.10, Git 2.53.0. The Git name check is also shown (email hidden).</sub></p>

<p align="center"><img src="docs/screenshots/s01-02-cli-identity.jpg" alt="CLI identity check: the CLI uses the IAM user terraform-jb-user, region ap-south-1, policy AdministratorAccess, and the state bucket has versioning Enabled." width="900"><br><sub><b>Screenshot 1.2.</b> CLI identity check: the CLI uses the IAM user <code>terraform-jb-user</code>, region <code>ap-south-1</code>, policy <code>AdministratorAccess</code>, and the state bucket has versioning <code>Enabled</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s01-03-preflight-checks.jpg" alt="Read-only pre-flight checks: no running servers, NAT gateways, load balancers or Elastic IPs. The secret jb/dev/app-secret exists." width="900"><br><sub><b>Screenshot 1.3.</b> Read-only pre-flight checks: no running servers, NAT gateways, load balancers or Elastic IPs. The secret <code>jb/dev/app-secret</code> exists.</sub></p>

<p align="center"><img src="docs/screenshots/s01-04-notes-pushed.jpg" alt="Step 1 notes committed and pushed (commit 058742d)." width="900"><br><sub><b>Screenshot 1.4.</b> Step 1 notes committed and pushed (commit <code>058742d</code>).</sub></p>

Notes: [docs/step-01](docs/step-01-environment-setup-and-aws-access.md)

---

### Step 2: Own Git repository

<p align="center"><img src="docs/diagrams/step-02-flow.svg" alt="Animated flow diagram for Step 2: Own Git repository" width="100%"></p>

**Goal.** Put the project in my own GitHub repository.

**Theory.** Git saves versions of the code. `.gitignore` keeps state files, `.tfvars` files and `.terraform/` out of Git, because state can hold secrets. The file `.terraform.lock.hcl` is different: it records provider versions and **is** committed.

**What I did.** Made the project folder, ran `git init`, copied only the 5 modules, `envs/dev` and `.gitignore` from the reference code, made the first commit and pushed it to GitHub.

**Commands**

```bash
mkdir ~/projects/aws-terraform-multi-env-infra && cd ~/projects/aws-terraform-multi-env-infra
git init -b main
# copy modules/{backend-bootstrap,network,security,alb,compute}, envs/dev and .gitignore
git status
git add .
git commit -m "Add initial Terraform project structure"
git remote add origin https://github.com/Jhansi-112/aws-terraform-multi-env-infra.git
git push -u origin main

# checks
git --no-pager show --stat 23c47ce
git remote -v
git ls-files | grep -E '\.terraform/|tfstate|tfvars'    # no output = nothing sensitive tracked
```

**Result.** Commit `23c47ce`: 20 files. No state or tfvars file is tracked.

<p align="center"><img src="docs/screenshots/s02-01-project-files.jpg" alt="My project folder: 5 modules and the envs folder. git show --stat 23c47ce lists the files in the first commit." width="900"><br><sub><b>Screenshot 2.1.</b> My project folder: 5 modules and the <code>envs</code> folder. <code>git show --stat 23c47ce</code> lists the files in the first commit.</sub></p>

<p align="center"><img src="docs/screenshots/s02-02-initial-commit-and-remote.jpg" alt="First commit: 20 files, 702 lines added. git remote -v shows my GitHub repository as origin." width="900"><br><sub><b>Screenshot 2.2.</b> First commit: 20 files, 702 lines added. <code>git remote -v</code> shows my GitHub repository as <code>origin</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s02-03-gitignore-check.jpg" alt=".gitignore rules. The git ls-files | grep check prints nothing, so no state or tfvars file is tracked. Working tree is clean." width="900"><br><sub><b>Screenshot 2.3.</b> <code>.gitignore</code> rules. The <code>git ls-files | grep</code> check prints nothing, so no state or tfvars file is tracked. Working tree is clean.</sub></p>

<p align="center"><img src="docs/screenshots/s02-04-notes-pushed.jpg" alt="Step 2 notes committed and pushed (commit b98e908)." width="900"><br><sub><b>Screenshot 2.4.</b> Step 2 notes committed and pushed (commit <code>b98e908</code>).</sub></p>

Notes: [docs/step-02](docs/step-02-source-code-and-git-repository.md)

---

### Step 3: Remote state backend

<p align="center"><img src="docs/diagrams/step-03-flow.svg" alt="Animated flow diagram for Step 3: Remote state backend" width="100%"></p>

**Goal.** Create the S3 bucket that will hold Terraform state for the other environments.

**Theory.** The bucket must exist **before** another configuration can use it as a backend. So a small "bootstrap" module creates it first and keeps its own state locally. The bucket has versioning (to recover old state), default encryption and a public access block.

**What I did.** Changed the tags to my names and the default region to `ap-south-1` (commit `1aebae5`), then ran init, validate and plan. The 5 resources already existed from the first build, so the replay confirmed them.

| Resource | Purpose |
|---|---|
| `aws_s3_bucket.tf_state` | bucket for state files |
| `aws_s3_bucket_versioning.tf_state` | keeps old versions |
| `aws_s3_bucket_server_side_encryption_configuration.tf_state` | default encryption |
| `aws_s3_bucket_public_access_block.tf_state` | blocks public access |
| `aws_dynamodb_table.tf_lock` | lock table (older locking method) |

**Commands** (run in `modules/backend-bootstrap`)

```bash
git --no-pager show 1aebae5 -- main.tf variables.tf
terraform init
terraform validate
terraform state list
terraform plan -var="state_bucket_name=jb-tfstate-aps1-d14j2"
```

**Result.** `validate` OK, 5 resources in state, `plan`: **No changes**. Bucket versioning: Enabled.

<p align="center"><img src="docs/screenshots/s03-01-bootstrap-tags-change.jpg" alt="Commit 1aebae5: the resource tags in the bootstrap module changed to my own names (jb-terraform-state, jb-tf-state-lock)." width="900"><br><sub><b>Screenshot 3.1.</b> Commit <code>1aebae5</code>: the resource tags in the bootstrap module changed to my own names (<code>jb-terraform-state</code>, <code>jb-tf-state-lock</code>).</sub></p>

<p align="center"><img src="docs/screenshots/s03-02-bootstrap-region-and-init.jpg" alt="Same commit: default region changed from us-east-1 to ap-south-1. Then terraform init in modules/backend-bootstrap." width="900"><br><sub><b>Screenshot 3.2.</b> Same commit: default region changed from <code>us-east-1</code> to <code>ap-south-1</code>. Then <code>terraform init</code> in <code>modules/backend-bootstrap</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s03-03-validate-state-plan.jpg" alt="terraform validate passes, state list shows 5 resources, and plan says No changes." width="900"><br><sub><b>Screenshot 3.3.</b> <code>terraform validate</code> passes, <code>state list</code> shows 5 resources, and <code>plan</code> says <b>No changes</b>.</sub></p>

<p align="center"><img src="docs/screenshots/s03-04-state-bucket-console.jpg" alt="The state bucket jb-tfstate-aps1-d14j2 in Mumbai. Bucket Versioning: Enabled." width="900"><br><sub><b>Screenshot 3.4.</b> The state bucket <code>jb-tfstate-aps1-d14j2</code> in Mumbai. Bucket Versioning: Enabled.</sub></p>

<p align="center"><img src="docs/screenshots/s03-05-lock-table-console.jpg" alt="DynamoDB table jb-tf-state-lock (key LockID), created by the bootstrap. Dev uses the S3 lock file instead." width="900"><br><sub><b>Screenshot 3.5.</b> DynamoDB table <code>jb-tf-state-lock</code> (key <code>LockID</code>), created by the bootstrap. Dev uses the S3 lock file instead.</sub></p>

<p align="center"><img src="docs/screenshots/s03-06-notes-pushed.jpg" alt="Step 3 notes committed and pushed (commit 0934ece)." width="900"><br><sub><b>Screenshot 3.6.</b> Step 3 notes committed and pushed (commit <code>0934ece</code>).</sub></p>

**Problem faced earlier.** The first bucket name had capital letters and AWS rejected it. S3 bucket names must be lowercase. Fix: `jb-tfstate-aps1-d14j2`.

Notes: [docs/step-03](docs/step-03-remote-state-backend.md)

---

### Step 4: Network module

<p align="center"><img src="docs/diagrams/step-04-flow.svg" alt="Animated flow diagram for Step 4: Network module" width="100%"></p>

**Goal.** Review the network module and set the Availability Zones for Mumbai. Nothing is created in AWS in this step.

**Theory.** A **public subnet** has a route to an internet gateway. A **private subnet** does not. A **NAT gateway** lets private subnets go out to the internet without being reachable from it. `count` makes several similar resources from one block. Modules share values through **outputs** (`vpc_id`, `public_subnet_ids`, `private_subnet_ids`).

| Design item | Value |
|---|---|
| VPC CIDR | `10.0.0.0/16` |
| Public subnets | `10.0.0.0/24`, `10.0.1.0/24`, `10.0.2.0/24` |
| Private subnets | `10.0.10.0/24`, `10.0.11.0/24`, `10.0.12.0/24` |
| NAT gateway | 1, in the first public subnet (lower cost; not safe against an AZ failure) |

**What I did.** Read the 3 module files, found that names use `name_prefix` (so the VPC is `jb-app-dev-vpc`), and changed the default Availability Zones. 10 resource blocks become **18 resources** with `count`.

**Commands**

```bash
cat modules/network/variables.tf
grep -n 'name_prefix' modules/network/main.tf
grep -n '^resource' modules/network/main.tf
cat modules/network/outputs.tf
git --no-pager show --stat --patch c6870a2
```

**Result.** Commit `c6870a2`: 1 file, 1 line changed: `us-east-1a/b/c` to `ap-south-1a/b/c`.

<p align="center"><img src="docs/screenshots/s04-01-network-module-review.jpg" alt="Reading the network module: variables and CIDRs, name_prefix in the Name tags, the 10 resource blocks and the outputs." width="900"><br><sub><b>Screenshot 4.1.</b> Reading the network module: variables and CIDRs, <code>name_prefix</code> in the Name tags, the 10 resource blocks and the outputs.</sub></p>

<p align="center"><img src="docs/screenshots/s04-02-az-change-commit.jpg" alt="Commit c6870a2: the Availability Zones changed from us-east-1a/b/c to ap-south-1a/b/c. Working tree is clean." width="900"><br><sub><b>Screenshot 4.2.</b> Commit <code>c6870a2</code>: the Availability Zones changed from <code>us-east-1a/b/c</code> to <code>ap-south-1a/b/c</code>. Working tree is clean.</sub></p>

<p align="center"><img src="docs/screenshots/s04-03-notes-pushed.jpg" alt="Step 4 notes committed and pushed (commit 6825b28)." width="900"><br><sub><b>Screenshot 4.3.</b> Step 4 notes committed and pushed (commit <code>6825b28</code>).</sub></p>

Notes: [docs/step-04](docs/step-04-network-module-region.md)

---

### Step 5: Dev network deployment

<p align="center"><img src="docs/diagrams/step-05-flow.svg" alt="Animated flow diagram for Step 5: Dev network deployment" width="100%"></p>

**Goal.** Connect `envs/dev` to the S3 backend, deploy only the network module, verify it, and destroy it.

**Theory.** `envs/dev` is the **root module**: the folder where I run Terraform. It calls the child modules and passes values to them. Because the code has all modules switched on, I turned the other modules off by loading older file versions from Git history. These temporary changes were **not committed**.

**What I did**

- `backend.tf`: bucket `jb-tfstate-aps1-d14j2`, key `envs/dev/terraform.tfstate`, `use_lockfile = true`, `encrypt = true`.
- Loaded the network-only version of `main.tf` and `outputs.tf` from Git history.
- Put a temporary value in the git-ignored `terraform.tfvars` (the variable `app_secret_arn` is required, but the security module is still off).
- init, validate, plan, apply, checked in the console, planned again, destroyed.

**Commands** (run in `envs/dev`)

```bash
terraform init
terraform state list                                  # empty at the start
git show 808f43a:envs/dev/main.tf > main.tf           # network only
git show 808f43a:envs/dev/outputs.tf > outputs.tf
[ -f terraform.tfvars ] || echo 'app_secret_arn = "temporary-value"' > terraform.tfvars
terraform validate
terraform plan
terraform apply
terraform state list
terraform plan                                        # No changes
# ... check VPC, subnets, gateways in the console ...
terraform destroy
terraform state list                                  # empty again
cd ../.. && git restore envs/dev/main.tf envs/dev/outputs.tf && git status
```

**Result**

| Check | Result |
|---|---|
| First plan | 18 to add |
| apply | 18 added |
| second plan | No changes |
| State object in S3 | present (25.7 KB) |
| destroy | 18 destroyed, no NAT gateway or Elastic IP left |

<p align="center"><img src="docs/screenshots/s05-01-backend-config.jpg" alt="envs/dev/backend.tf: S3 bucket, state key envs/dev/terraform.tfstate, use_lockfile = true. Then terraform init starts." width="900"><br><sub><b>Screenshot 5.1.</b> <code>envs/dev/backend.tf</code>: S3 bucket, state key <code>envs/dev/terraform.tfstate</code>, <code>use_lockfile = true</code>. Then <code>terraform init</code> starts.</sub></p>

<p align="center"><img src="docs/screenshots/s05-02-network-only-version.jpg" alt="init, an empty state list, then the older main.tf and outputs.tf are loaded from Git history with git show 808f43a:... so that only the network module is on." width="900"><br><sub><b>Screenshot 5.2.</b> <code>init</code>, an empty <code>state list</code>, then the older <code>main.tf</code> and <code>outputs.tf</code> are loaded from Git history with <code>git show 808f43a:...</code> so that only the network module is on.</sub></p>

<p align="center"><img src="docs/screenshots/s05-03-validate-and-plan.jpg" alt="A temporary value in terraform.tfvars, then terraform validate succeeds and terraform plan starts." width="900"><br><sub><b>Screenshot 5.3.</b> A temporary value in <code>terraform.tfvars</code>, then <code>terraform validate</code> succeeds and <code>terraform plan</code> starts.</sub></p>

<p align="center"><img src="docs/screenshots/s05-04-plan-18-to-add.jpg" alt="terraform plan ends with Plan: 18 to add, 0 to change, 0 to destroy." width="900"><br><sub><b>Screenshot 5.4.</b> <code>terraform plan</code> ends with <b>Plan: 18 to add, 0 to change, 0 to destroy</b>.</sub></p>

<p align="center"><img src="docs/screenshots/s05-05-apply-18-added.jpg" alt="terraform apply: Apply complete! Resources: 18 added." width="900"><br><sub><b>Screenshot 5.5.</b> <code>terraform apply</code>: <b>Apply complete! Resources: 18 added</b>.</sub></p>

<p align="center"><img src="docs/screenshots/s05-06-state-list-18.jpg" alt="terraform state list shows the 18 network resources." width="900"><br><sub><b>Screenshot 5.6.</b> <code>terraform state list</code> shows the 18 network resources.</sub></p>

<p align="center"><img src="docs/screenshots/s05-07-plan-no-changes.jpg" alt="A second plan says No changes. Code and AWS match." width="900"><br><sub><b>Screenshot 5.7.</b> A second <code>plan</code> says <b>No changes</b>. Code and AWS match.</sub></p>

**Checks in the AWS console**

<p align="center"><img src="docs/screenshots/s05-08-vpc-console.jpg" alt="Console: VPC jb-app-dev-vpc with CIDR 10.0.0.0/16." width="900"><br><sub><b>Screenshot 5.8.</b> Console: VPC <code>jb-app-dev-vpc</code> with CIDR <code>10.0.0.0/16</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s05-09-subnets-console.jpg" alt="Console: the public and private subnets in the three Availability Zones." width="900"><br><sub><b>Screenshot 5.9.</b> Console: the public and private subnets in the three Availability Zones.</sub></p>

<p align="center"><img src="docs/screenshots/s05-10-igw-console.jpg" alt="Console: internet gateway jb-app-dev-igw, attached to the VPC." width="900"><br><sub><b>Screenshot 5.10.</b> Console: internet gateway <code>jb-app-dev-igw</code>, attached to the VPC.</sub></p>

<p align="center"><img src="docs/screenshots/s05-11-nat-console.jpg" alt="Console: NAT gateway jb-app-dev-nat, state Available." width="900"><br><sub><b>Screenshot 5.11.</b> Console: NAT gateway <code>jb-app-dev-nat</code>, state Available.</sub></p>

<p align="center"><img src="docs/screenshots/s05-12-route-tables-console.jpg" alt="Console: route tables jb-app-dev-public-rt and jb-app-dev-private-rt, 3 subnets each." width="900"><br><sub><b>Screenshot 5.12.</b> Console: route tables <code>jb-app-dev-public-rt</code> and <code>jb-app-dev-private-rt</code>, 3 subnets each.</sub></p>

<p align="center"><img src="docs/screenshots/s05-13-state-in-s3.jpg" alt="The state file envs/dev/terraform.tfstate (25.7 KB) is stored in the S3 bucket." width="900"><br><sub><b>Screenshot 5.13.</b> The state file <code>envs/dev/terraform.tfstate</code> (25.7 KB) is stored in the S3 bucket.</sub></p>

**Destroy**

<p align="center"><img src="docs/screenshots/s05-14-destroy-18.jpg" alt="terraform destroy: 18 destroyed. Then the checks show no NAT gateway and no Elastic IP." width="900"><br><sub><b>Screenshot 5.14.</b> <code>terraform destroy</code>: <b>18 destroyed</b>. Then the checks show no NAT gateway and no Elastic IP.</sub></p>

<p align="center"><img src="docs/screenshots/s05-15-notes-pushed.jpg" alt="Step 5 notes committed and pushed (commit 77722bf)." width="900"><br><sub><b>Screenshot 5.15.</b> Step 5 notes committed and pushed (commit <code>77722bf</code>).</sub></p>

**Problem faced.** `terraform validate` said `Module not installed` after I switched a module on: run `terraform init` again. And the required variable `app_secret_arn` blocked the plan while the security module was off: I used a temporary value, then the real secret ARN before applying the security module.

Notes: [docs/step-05](docs/step-05-dev-network-deployment.md)

---

### Step 6: Security module

<p align="center"><img src="docs/diagrams/step-06-flow.svg" alt="Animated flow diagram for Step 6: Security module" width="100%"></p>

**Goal.** Add an IAM role for the servers and security groups for the load balancer and the app.

**Theory.** An **IAM role** gives a server temporary credentials, so no access keys are stored on it. An **instance profile** passes the role to EC2. A **security group** is a stateful firewall: reply traffic for an allowed connection is allowed automatically. **Least privilege** means only the access that is needed.

**Resources added (6):** IAM role `jb-app-dev-ec2-role`, policy `jb-app-dev-ec2-least-priv`, policy attachment, instance profile `jb-app-dev-ec2-profile`, security groups `jb-app-dev-alb-sg` and `jb-app-dev-app-sg`.

| What the policy allows | Scope |
|---|---|
| Session Manager messaging | all resources (`*`) |
| Write CloudWatch log streams and events | log groups under `/jb-app-dev/` |
| Read a secret value | only the one app secret |

| Security group | Inbound |
|---|---|
| `jb-app-dev-alb-sg` | TCP 80 and 443 from the internet |
| `jb-app-dev-app-sg` | TCP 8080 only from the ALB security group |

**Secret handling.** The secret `jb/dev/app-secret` lives in Secrets Manager. The code only receives its **ARN**, which I keep in `envs/dev/terraform.tfvars`. Git ignores that file, so the ARN is never pushed.

**Commands** (in `envs/dev`)

```bash
git show 951ea42:envs/dev/main.tf > main.tf       # network + security on
git show 951ea42:envs/dev/outputs.tf > outputs.tf
terraform init
terraform validate
terraform plan
terraform apply
terraform state list
```

**Result.** `apply`: **24 added** (18 network + 6 security). State: 26 entries (24 resources + 2 data sources). The network was built again because it was destroyed at the end of Step 5.

<p align="center"><img src="docs/screenshots/s06-01-plan-24-to-add.jpg" alt="Plan: 24 to add (18 network + 6 security)." width="900"><br><sub><b>Screenshot 6.1.</b> Plan: <b>24 to add</b> (18 network + 6 security).</sub></p>

<p align="center"><img src="docs/screenshots/s06-02-apply-24-added.jpg" alt="terraform apply: 24 added, then state list." width="900"><br><sub><b>Screenshot 6.2.</b> <code>terraform apply</code>: <b>24 added</b>, then <code>state list</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s06-03-iam-role.jpg" alt="Console: IAM role jb-app-dev-ec2-role with the customer managed policy jb-app-dev-ec2-least-priv attached." width="900"><br><sub><b>Screenshot 6.3.</b> Console: IAM role <code>jb-app-dev-ec2-role</code> with the customer managed policy <code>jb-app-dev-ec2-least-priv</code> attached.</sub></p>

<p align="center"><img src="docs/screenshots/s06-04-security-groups.jpg" alt="Console: the two new security groups, jb-app-dev-alb-sg and jb-app-dev-app-sg." width="900"><br><sub><b>Screenshot 6.4.</b> Console: the two new security groups, <code>jb-app-dev-alb-sg</code> and <code>jb-app-dev-app-sg</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s06-05-alb-sg-rules.jpg" alt="ALB security group: inbound TCP 80 and 443." width="900"><br><sub><b>Screenshot 6.5.</b> ALB security group: inbound TCP 80 and 443.</sub></p>

<p align="center"><img src="docs/screenshots/s06-06-app-sg-rules.jpg" alt="App security group: one inbound rule, TCP 8080, and the source is the ALB security group." width="900"><br><sub><b>Screenshot 6.6.</b> App security group: one inbound rule, TCP 8080, and the source is the ALB security group.</sub></p>

<p align="center"><img src="docs/screenshots/s06-07-notes-pushed.jpg" alt="Step 6 notes committed and pushed (commit a97da62)." width="900"><br><sub><b>Screenshot 6.7.</b> Step 6 notes committed and pushed (commit <code>a97da62</code>).</sub></p>

Notes: [docs/step-06](docs/step-06-security-module.md)

---

### Step 7: Load balancer module

<p align="center"><img src="docs/diagrams/step-07-flow.svg" alt="Animated flow diagram for Step 7: Load balancer module" width="100%"></p>

**Goal.** Add a public Application Load Balancer, a target group and an HTTP listener.

**Theory.** A **listener** waits for requests on a port. A **target group** holds the servers that receive them. A **health check** decides whether a target can receive traffic.

| Resource | Details |
|---|---|
| Load balancer `jb-app-dev-alb` | internet-facing, 3 public subnets |
| Target group `jb-app-dev-tg` | HTTP, port 8080 |
| Listener | HTTP 80 forwards to the target group |

Health check: path `/health`, success code `200`, interval 15 s, timeout 5 s, healthy threshold 2, unhealthy threshold 3.

**Commands** (in `envs/dev`)

```bash
git show f048853:envs/dev/main.tf > main.tf        # + alb on
git show f048853:envs/dev/outputs.tf > outputs.tf
terraform init
terraform validate
terraform plan
terraform apply
terraform state list
curl -i "http://$(terraform output -raw alb_dns_name)"
```

**Result.** `apply`: **3 added**. State: 29 entries. The page returned **503 Service Temporarily Unavailable**. This was **expected**: the listener forwards to the target group, but no app servers exist yet.

<p align="center"><img src="docs/screenshots/s07-01-plan-3-to-add.jpg" alt="Plan: 3 to add (load balancer, target group, listener). The health check settings are visible in the plan." width="900"><br><sub><b>Screenshot 7.1.</b> Plan: <b>3 to add</b> (load balancer, target group, listener). The health check settings are visible in the plan.</sub></p>

<p align="center"><img src="docs/screenshots/s07-02-apply-alb.jpg" alt="terraform apply: the load balancer took 2m26s to create. 3 added, output alb_dns_name." width="900"><br><sub><b>Screenshot 7.2.</b> <code>terraform apply</code>: the load balancer took 2m26s to create. <b>3 added</b>, output <code>alb_dns_name</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s07-03-state-list.jpg" alt="terraform state list now includes the ALB resources." width="900"><br><sub><b>Screenshot 7.3.</b> <code>terraform state list</code> now includes the ALB resources.</sub></p>

<p align="center"><img src="docs/screenshots/s07-04-alb-console.jpg" alt="Console: jb-app-dev-alb, state Active, internet-facing." width="900"><br><sub><b>Screenshot 7.4.</b> Console: <code>jb-app-dev-alb</code>, state Active, internet-facing.</sub></p>

<p align="center"><img src="docs/screenshots/s07-05-target-group-console.jpg" alt="Console: target group jb-app-dev-tg, HTTP, port 8080." width="900"><br><sub><b>Screenshot 7.5.</b> Console: target group <code>jb-app-dev-tg</code>, HTTP, port 8080.</sub></p>

<p align="center"><img src="docs/screenshots/s07-06-health-check-settings.jpg" alt="Health check: path /health, interval 15 s, timeout 5 s, healthy 2, unhealthy 3, success code 200. There are 0 targets yet." width="900"><br><sub><b>Screenshot 7.6.</b> Health check: path <code>/health</code>, interval 15 s, timeout 5 s, healthy 2, unhealthy 3, success code 200. There are 0 targets yet.</sub></p>

<p align="center"><img src="docs/screenshots/s07-07-curl-503.jpg" alt="curl -i to the load balancer returns 503. This is expected: no app servers exist yet." width="900"><br><sub><b>Screenshot 7.7.</b> <code>curl -i</code> to the load balancer returns <b>503</b>. This is expected: no app servers exist yet.</sub></p>

<p align="center"><img src="docs/screenshots/s07-08-notes-pushed.jpg" alt="Step 7 notes committed and pushed (commit 02df046)." width="900"><br><sub><b>Screenshot 7.8.</b> Step 7 notes committed and pushed (commit <code>02df046</code>).</sub></p>

Notes: [docs/step-07](docs/step-07-alb-module.md)

---

### Step 8: Compute module

<p align="center"><img src="docs/diagrams/step-08-flow.svg" alt="Animated flow diagram for Step 8: Compute module" width="100%"></p>

**Goal.** Create the app servers behind the load balancer, managed by an Auto Scaling Group with CPU-based scaling.

**Theory.** A **launch template** is the blueprint for a server. An **Auto Scaling Group** decides how many servers run and where. **User data** is a script that runs at the first start. The **grace period** gives a new server time to start before health checks can replace it. **Warm-up** delays counting a new server's metrics for scaling.

| Setting | Value |
|---|---|
| Image | latest Amazon Linux 2023 (x86_64) |
| Instance type | `t3.micro` |
| Desired / min / max | 2 / 1 / 4 |
| Subnets | private subnets (no public IP) |
| Health check type | EC2 and ELB, grace period **120 s** |
| Scaling | CPU target tracking at 60%, warm-up 300 s |

The start-up script ([`user_data.sh.tpl`](modules/compute/templates/user_data.sh.tpl)) writes `ok` to `/opt/app/health`, writes a home page that says `Hello from dev - <hostname>`, and starts a small Python web server on port 8080 as a `systemd` service.

**Changes I made to the reference code**

| Change | Reason |
|---|---|
| Public Amazon Linux 2023 image | the code expected a custom image that I did not have |
| New start-up script and web server | the load balancer needs an answer on `/health` |
| New `app_port` variable | one value for the app port |
| Grace period 60 to 120 seconds | servers were judged unhealthy and replaced too early |

**Commands** (in `envs/dev`)

```bash
git restore main.tf outputs.tf      # latest code, all 4 modules on
terraform init
terraform validate
terraform plan
terraform apply
aws ec2 describe-instances --region ap-south-1 \
  --filters Name=tag:aws:autoscaling:groupName,Values=jb-app-dev-asg Name=instance-state-name,Values=pending,running \
  --query "Reservations[].Instances[].{AZ:Placement.AvailabilityZone,PublicIP:PublicIpAddress,State:State.Name,Type:InstanceType}" --output table
terraform state list | wc -l
```

**Result.** `apply`: **3 added**. 2 servers running (t3.micro, no public IP, status checks 3/3). State: **33** entries (30 resources + 3 data sources). EC2 status checks do not prove the app works, so the app is tested through the load balancer in Step 9.

<p align="center"><img src="docs/screenshots/s08-01-restore-latest-code.jpg" alt="git restore main.tf outputs.tf brings back the latest code (all four modules on). user_data.sh.tpl is open in the editor." width="900"><br><sub><b>Screenshot 8.1.</b> <code>git restore main.tf outputs.tf</code> brings back the latest code (all four modules on). <code>user_data.sh.tpl</code> is open in the editor.</sub></p>

<p align="center"><img src="docs/screenshots/s08-02-init-validate.jpg" alt="terraform init and terraform validate: Success." width="900"><br><sub><b>Screenshot 8.2.</b> <code>terraform init</code> and <code>terraform validate</code>: Success.</sub></p>

<p align="center"><img src="docs/screenshots/s08-03-plan-3-to-add.jpg" alt="Plan: 3 to add (launch template, Auto Scaling Group, scaling policy). New output: asg_name." width="900"><br><sub><b>Screenshot 8.3.</b> Plan: <b>3 to add</b> (launch template, Auto Scaling Group, scaling policy). New output: <code>asg_name</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s08-04-apply-3-added.jpg" alt="terraform apply: 3 added. Outputs alb_dns_name and asg_name." width="900"><br><sub><b>Screenshot 8.4.</b> <code>terraform apply</code>: <b>3 added</b>. Outputs <code>alb_dns_name</code> and <code>asg_name</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s08-05-instances-cli.jpg" alt="aws ec2 describe-instances: 2 servers running, t3.micro, no public IP, in two Availability Zones." width="900"><br><sub><b>Screenshot 8.5.</b> <code>aws ec2 describe-instances</code>: 2 servers running, <code>t3.micro</code>, no public IP, in two Availability Zones.</sub></p>

<p align="center"><img src="docs/screenshots/s08-06-instances-console.jpg" alt="Console: both servers running, status checks 3/3 passed." width="900"><br><sub><b>Screenshot 8.6.</b> Console: both servers running, status checks 3/3 passed.</sub></p>

<p align="center"><img src="docs/screenshots/s08-07-asg-capacity.jpg" alt="Console: jb-app-dev-asg, desired 2, minimum 1, maximum 4, status At desired capacity." width="900"><br><sub><b>Screenshot 8.7.</b> Console: <code>jb-app-dev-asg</code>, desired 2, minimum 1, maximum 4, status At desired capacity.</sub></p>

<p align="center"><img src="docs/screenshots/s08-08-health-grace-120.jpg" alt="Health checks: type EC2 and ELB, grace period 120 seconds." width="900"><br><sub><b>Screenshot 8.8.</b> Health checks: type EC2 and ELB, grace period <b>120</b> seconds.</sub></p>

<p align="center"><img src="docs/screenshots/s08-09-scaling-policy.jpg" alt="Scaling policy jb-app-dev-cpu-target-tracking: keep average CPU at 60, warm-up 300 seconds, scale in enabled." width="900"><br><sub><b>Screenshot 8.9.</b> Scaling policy <code>jb-app-dev-cpu-target-tracking</code>: keep average CPU at 60, warm-up 300 seconds, scale in enabled.</sub></p>

<p align="center"><img src="docs/screenshots/s08-10-state-list-33.jpg" alt="terraform state list | wc -l gives 33 (30 resources + 3 data sources)." width="900"><br><sub><b>Screenshot 8.10.</b> <code>terraform state list | wc -l</code> gives <b>33</b> (30 resources + 3 data sources).</sub></p>

<p align="center"><img src="docs/screenshots/s08-11-notes-pushed.jpg" alt="Step 8 notes committed and pushed (commit 591643b)." width="900"><br><sub><b>Screenshot 8.11.</b> Step 8 notes committed and pushed (commit <code>591643b</code>).</sub></p>

**Problem faced earlier.** With a 60 second grace period, new servers were marked unhealthy and replaced before the app was ready. Fix: grace period 120 seconds in `modules/compute/main.tf`.

Notes: [docs/step-08](docs/step-08-compute-module.md)

---

### Step 9: App test and self-healing

<p align="center"><img src="docs/diagrams/step-09-flow.svg" alt="Animated flow diagram for Step 9: App test and self-healing" width="100%"></p>

**Goal.** Test the app through the load balancer and check that the Auto Scaling Group replaces a server that is terminated.

**Theory.** **Target health** is the load balancer's view of whether a server answers the health check. **Self-healing** means failed servers are replaced automatically. **Connection draining** gives open requests time to finish before a target is removed.

**What happened.** `terraform plan` showed `desired_capacity 1 -> 2`: AWS had 1 server, my code says 2. I ran `apply`, and it stopped after 10 minutes with an error. I did **not** apply again. I checked the reason first (see [troubleshooting](#step-9-apply-timed-out-waiting-for-2-healthy-servers)).

**Commands**

```bash
terraform plan
terraform apply          # timed out after 10 minutes

# find out why
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names jb-app-dev-asg --region ap-south-1
aws autoscaling describe-scaling-activities --auto-scaling-group-name jb-app-dev-asg --region ap-south-1 --max-items 6

# temporary fix for testing (manual, outside Terraform)
aws autoscaling update-auto-scaling-group --auto-scaling-group-name jb-app-dev-asg \
  --min-size 2 --desired-capacity 2 --region ap-south-1

# target health
TG=$(aws elbv2 describe-target-groups --names jb-app-dev-tg --region ap-south-1 --query "TargetGroups[0].TargetGroupArn" --output text)
aws elbv2 describe-target-health --target-group-arn "$TG" --region ap-south-1 --output table \
  --query "TargetHealthDescriptions[].{Instance:Target.Id,Health:TargetHealth.State,Reason:TargetHealth.Reason}"

# health page and load balancing
curl -i "http://$(terraform output -raw alb_dns_name)/health"
for i in 1 2 3 4 5 6; do curl -s "http://$(terraform output -raw alb_dns_name)"; done
```

**Error and diagnosis**

<p align="center"><img src="docs/screenshots/s09-01-plan-desired-1-to-2.jpg" alt="terraform plan shows desired_capacity 1 -> 2: AWS had 1 server, the code says 2." width="900"><br><sub><b>Screenshot 9.1.</b> <code>terraform plan</code> shows <code>desired_capacity 1 -> 2</code>: AWS had 1 server, the code says 2.</sub></p>

<p align="center"><img src="docs/screenshots/s09-02-apply-timeout.jpg" alt="The apply stops after 10 minutes: want exactly 2 healthy instance(s) in Auto Scaling Group, have 1." width="900"><br><sub><b>Screenshot 9.2.</b> The apply stops after 10 minutes: <code>want exactly 2 healthy instance(s) in Auto Scaling Group, have 1</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s09-03-check-asg.jpg" alt="First check: the Auto Scaling Group shows Desired 1 and one InService server. Then the scaling activity history." width="900"><br><sub><b>Screenshot 9.3.</b> First check: the Auto Scaling Group shows Desired 1 and one <code>InService</code> server. Then the scaling activity history.</sub></p>

**Workaround and tests**

<p align="center"><img src="docs/screenshots/s09-04-cli-workaround.jpg" alt="The temporary fix with the AWS CLI (--min-size 2 --desired-capacity 2), then the target health shows 2 healthy servers." width="900"><br><sub><b>Screenshot 9.4.</b> The temporary fix with the AWS CLI (<code>--min-size 2 --desired-capacity 2</code>), then the target health shows 2 healthy servers.</sub></p>

<p align="center"><img src="docs/screenshots/s09-05-health-and-balancing.jpg" alt="/health returns 200 OK with body ok. Six requests to the load balancer are answered by two different servers." width="900"><br><sub><b>Screenshot 9.5.</b> <code>/health</code> returns <b>200 OK</b> with body <code>ok</code>. Six requests to the load balancer are answered by two different servers.</sub></p>

<p align="center"><img src="docs/screenshots/s09-06-browser-page.jpg" alt="The app page opened in the browser through the load balancer address." width="900"><br><sub><b>Screenshot 9.6.</b> The app page opened in the browser through the load balancer address.</sub></p>

**Self-healing test.** I terminated one app server in the EC2 console. The Auto Scaling Group took it out of service, launched a replacement, and later both targets were healthy again. Six new requests were answered by 2 servers.

<p align="center"><img src="docs/screenshots/s09-07-terminate-instance.jpg" alt="Self-healing test: one app server is terminated by hand in the EC2 console." width="900"><br><sub><b>Screenshot 9.7.</b> Self-healing test: one app server is terminated by hand in the EC2 console.</sub></p>

<p align="center"><img src="docs/screenshots/s09-08-asg-activity.jpg" alt="Auto Scaling activity: a new server is launched and the terminated one is taken out of service." width="900"><br><sub><b>Screenshot 9.8.</b> Auto Scaling activity: a new server is launched and the terminated one is taken out of service.</sub></p>

<p align="center"><img src="docs/screenshots/s09-09-recovered.jpg" alt="After recovery: 2 healthy targets and replies from both servers." width="900"><br><sub><b>Screenshot 9.9.</b> After recovery: 2 healthy targets and replies from both servers.</sub></p>

<p align="center"><img src="docs/screenshots/s09-10-notes-pushed.jpg" alt="Step 9 notes committed and pushed (commit 0207f1c)." width="900"><br><sub><b>Screenshot 9.10.</b> Step 9 notes committed and pushed (commit <code>0207f1c</code>).</sub></p>

**Results**

| Check | Result |
|---|---|
| Targets after the workaround | 2 healthy |
| `/health` | 200 OK, body `ok` |
| Load balancing | 2 different servers answered |
| Replacement after termination | new server launched |
| Targets after recovery | 2 healthy |

Notes: [docs/step-09](docs/step-09-app-verification.md)

---

### Step 10: State and locking

<p align="center"><img src="docs/diagrams/step-10-flow.svg" alt="Animated flow diagram for Step 10: State and locking" width="100%"></p>

**Goal.** Check where the state lives, compare it with AWS, and test state locking with two terminals.

**Theory.** A **state lock** stops two Terraform runs from using the same state at the same time. With `use_lockfile = true`, Terraform puts a `.tflock` file next to the state in S3 while a run holds the lock. `-var` gives a value for one command only. It does not change the code.

**Commands**

```bash
cd envs/dev
terraform init
terraform apply                      # 30 added
terraform plan                       # No changes

# state checks
terraform state list | wc -l
terraform state show module.network.aws_vpc.main
aws ec2 describe-vpcs --region ap-south-1 --filters Name=tag:Name,Values=jb-app-dev-vpc \
  --query "Vpcs[].{VpcId:VpcId,CIDR:CidrBlock}" --output table
aws s3api list-object-versions --bucket jb-tfstate-aps1-d14j2 --prefix envs/dev/terraform.tfstate \
  --query "length(Versions[?Key=='envs/dev/terraform.tfstate'])" --no-cli-pager

# lock test
# Terminal 1:
terraform apply -var="app_port=8081"     # wait at "Enter a value:" (lock is held)
# Terminal 2:
terraform plan                           # fails: Error acquiring the state lock
# Terminal 1: type  no
```

**Results**

| Check | Result |
|---|---|
| Items in `state list` | 33 (30 resources + 3 data sources) |
| VPC ID and CIDR in state and AWS | match (`10.0.0.0/16`) |
| State file in S3 | `envs/dev/terraform.tfstate` |
| Saved state versions (CLI) | 57 (includes earlier practice sessions) |
| Second Terraform run during the lock | blocked: `Error acquiring the state lock` (`PreconditionFailed`) |
| After typing `no` | apply cancelled, `.tflock` gone, state file remains |

I did not use `force-unlock`, and I did not open or download the state file (state can hold sensitive data).

**Full build and state checks**

<p align="center"><img src="docs/screenshots/s10-01-start-clean.jpg" alt="Start of the session: clean git status, identity check, terraform init." width="900"><br><sub><b>Screenshot 10.1.</b> Start of the session: clean <code>git status</code>, identity check, <code>terraform init</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s10-02-apply-30-added.jpg" alt="Full dev build: Apply complete! Resources: 30 added (the load balancer took 2m12s)." width="900"><br><sub><b>Screenshot 10.2.</b> Full dev build: <b>Apply complete! Resources: 30 added</b> (the load balancer took 2m12s).</sub></p>

<p align="center"><img src="docs/screenshots/s10-03-plan-no-changes.jpg" alt="terraform plan right after the apply: No changes." width="900"><br><sub><b>Screenshot 10.3.</b> <code>terraform plan</code> right after the apply: <b>No changes</b>.</sub></p>

<p align="center"><img src="docs/screenshots/s10-04-state-file-s3.jpg" alt="The state file envs/dev/terraform.tfstate in S3 (65.1 KB)." width="900"><br><sub><b>Screenshot 10.4.</b> The state file <code>envs/dev/terraform.tfstate</code> in S3 (65.1 KB).</sub></p>

<p align="center"><img src="docs/screenshots/s10-05-state-vs-aws.jpg" alt="terraform state show for the VPC and aws ec2 describe-vpcs give the same VPC ID and CIDR." width="900"><br><sub><b>Screenshot 10.5.</b> <code>terraform state show</code> for the VPC and <code>aws ec2 describe-vpcs</code> give the same VPC ID and CIDR.</sub></p>

**Lock test**

<p align="center"><img src="docs/screenshots/s10-06-tflock-file.jpg" alt="While the first apply waits at the approval question, the lock file terraform.tfstate.tflock (239 B) exists in S3." width="900"><br><sub><b>Screenshot 10.6.</b> While the first apply waits at the approval question, the lock file <code>terraform.tfstate.tflock</code> (239 B) exists in S3.</sub></p>

<p align="center"><img src="docs/screenshots/s10-07-lock-error.jpg" alt="Left: terraform apply -var=app_port=8081 waits at Enter a value. Right: terraform plan in a second terminal fails with Error acquiring the state lock (PreconditionFailed)." width="900"><br><sub><b>Screenshot 10.7.</b> Left: <code>terraform apply -var="app_port=8081"</code> waits at "Enter a value". Right: <code>terraform plan</code> in a second terminal fails with <b>Error acquiring the state lock</b> (<code>PreconditionFailed</code>).</sub></p>

<p align="center"><img src="docs/screenshots/s10-08-apply-cancelled.jpg" alt="Typing no gives Apply cancelled. A normal plan in the other terminal now shows 0 to add, 3 to change, 0 to destroy." width="900"><br><sub><b>Screenshot 10.8.</b> Typing <code>no</code> gives "Apply cancelled". A normal <code>plan</code> in the other terminal now shows 0 to add, 3 to change, 0 to destroy.</sub></p>

<p align="center"><img src="docs/screenshots/s10-09-lock-released.jpg" alt="After the cancel, the .tflock file is gone. Only the state file remains in S3." width="900"><br><sub><b>Screenshot 10.9.</b> After the cancel, the <code>.tflock</code> file is gone. Only the state file remains in S3.</sub></p>

**My mistake and the fix.** In one earlier run of the `8081` test I typed `yes` by mistake. That made a **partial apply**: the app security group and launch template changed, but the target group stayed on 8080. The next normal plan showed `0 to add, 3 to change, 0 to destroy`. I compared AWS with the code, read the plan, and applied the normal code. Details are in [troubleshooting](#step-10-partial-apply-after-the-lock-test).

<p align="center"><img src="docs/screenshots/s10-10-fix-apply.jpg" alt="The fix: the normal terraform apply (no -var). Result: 0 added, 3 changed, 0 destroyed." width="900"><br><sub><b>Screenshot 10.10.</b> The fix: the normal <code>terraform apply</code> (no <code>-var</code>). Result: 0 added, <b>3 changed</b>, 0 destroyed.</sub></p>

<p align="center"><img src="docs/screenshots/s10-11-after-fix-checks.jpg" alt="After the fix: plan says No changes. The app security group is back on 8080 and the target health is checked." width="900"><br><sub><b>Screenshot 10.11.</b> After the fix: <code>plan</code> says No changes. The app security group is back on 8080 and the target health is checked.</sub></p>

<p align="center"><img src="docs/screenshots/s10-12-asg-desired-1.jpg" alt="Console: the Auto Scaling Group desired capacity is 1 again (changed by auto scaling, not by me)." width="900"><br><sub><b>Screenshot 10.12.</b> Console: the Auto Scaling Group desired capacity is 1 again (changed by auto scaling, not by me).</sub></p>

<p align="center"><img src="docs/screenshots/s10-13-asg-activity.jpg" alt="Scaling activity history: ELB health check failures and replacements, then the low CPU alarm lowering the count from 2 to 1." width="900"><br><sub><b>Screenshot 10.13.</b> Scaling activity history: ELB health check failures and replacements, then the low CPU alarm lowering the count from 2 to 1.</sub></p>

<p align="center"><img src="docs/screenshots/s10-14-notes-pushed.jpg" alt="Step 10 notes committed and pushed (commit 3a409c0)." width="900"><br><sub><b>Screenshot 10.14.</b> Step 10 notes committed and pushed (commit <code>3a409c0</code>).</sub></p>

Notes: [docs/step-10](docs/step-10-state-and-lock.md)

---

### Step 11: Drift demo

<p align="center"><img src="docs/diagrams/step-11-flow.svg" alt="Animated flow diagram for Step 11: Drift demo" width="100%"></p>

**Goal.** Make a change in AWS outside Terraform, see the effect, and use Terraform to detect and fix it.

**Theory.** **Drift** means the real resources no longer match Terraform because someone changed them by hand. `terraform plan` refreshes the real state and shows the difference. Terraform does not fix drift by itself: I have to run `plan` and `apply`.

**What I did.** I checked the plan first so that old differences would not be mixed with the new one (it showed only `desired_capacity 1 -> 2`). Then, in the console, I deleted the load balancer listener `HTTP:80` and ran the checks.

**Commands**

```bash
cd envs/dev
terraform plan
curl -i http://$(terraform output -raw alb_dns_name)/health        # 200 OK before

# console: EC2 > Load Balancers > jb-app-dev-alb > Listeners > HTTP:80 > Delete

curl -i --max-time 10 http://$(terraform output -raw alb_dns_name)/health   # fails now
terraform plan                                                      # shows the listener will be created
terraform apply                                                     # restores it

# recovery checks
terraform plan
TG=$(aws elbv2 describe-target-groups --region ap-south-1 --names jb-app-dev-tg --query "TargetGroups[0].TargetGroupArn" --output text)
aws elbv2 describe-target-health --region ap-south-1 --target-group-arn "$TG" --query "TargetHealthDescriptions[].TargetHealth.State" --output text
curl -i --max-time 10 http://$(terraform output -raw alb_dns_name)/health
```

**Result**

| Check | Result |
|---|---|
| Before | plan: 0 to add, 1 to change (server count only). `/health`: 200 OK |
| After the delete | `curl: (7) Failed to connect ... port 80`. The load balancer stays Active. |
| Plan | `module.alb.aws_lb_listener.http will be created`: 1 to add, 1 to change |
| Apply | 1 added, 1 changed |
| After | plan: No changes. Targets healthy. 200 OK. |

<p align="center"><img src="docs/screenshots/s11-01-drift-start.jpg" alt="Starting point: plan shows only desired_capacity 1 -> 2, and /health returns 200 OK." width="900"><br><sub><b>Screenshot 11.1.</b> Starting point: <code>plan</code> shows only <code>desired_capacity 1 -> 2</code>, and <code>/health</code> returns 200 OK.</sub></p>

<p align="center"><img src="docs/screenshots/s11-02-listener-before.jpg" alt="Console: the load balancer listener HTTP:80 before I delete it." width="900"><br><sub><b>Screenshot 11.2.</b> Console: the load balancer listener <code>HTTP:80</code> before I delete it.</sub></p>

<p align="center"><img src="docs/screenshots/s11-03-delete-listener.jpg" alt="Console: deleting the HTTP:80 listener (confirmation window)." width="900"><br><sub><b>Screenshot 11.3.</b> Console: deleting the <code>HTTP:80</code> listener (confirmation window).</sub></p>

<p align="center"><img src="docs/screenshots/s11-04-listener-deleted.jpg" alt="Console: Successfully deleted listener. The load balancer itself stays Active." width="900"><br><sub><b>Screenshot 11.4.</b> Console: "Successfully deleted listener". The load balancer itself stays Active.</sub></p>

<p align="center"><img src="docs/screenshots/s11-05-drift-detected.jpg" alt="curl fails (cannot connect to port 80). terraform plan now says the listener will be created: 1 to add, 1 to change." width="900"><br><sub><b>Screenshot 11.5.</b> <code>curl</code> fails (cannot connect to port 80). <code>terraform plan</code> now says the listener <b>will be created</b>: 1 to add, 1 to change.</sub></p>

<p align="center"><img src="docs/screenshots/s11-06-apply-restore.jpg" alt="terraform apply: 1 added, 1 changed. The listener is created again." width="900"><br><sub><b>Screenshot 11.6.</b> <code>terraform apply</code>: 1 added, 1 changed. The listener is created again.</sub></p>

<p align="center"><img src="docs/screenshots/s11-07-listener-back.jpg" alt="Console: HTTP:80 listener is back and forwards to jb-app-dev-tg." width="900"><br><sub><b>Screenshot 11.7.</b> Console: <code>HTTP:80</code> listener is back and forwards to <code>jb-app-dev-tg</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s11-08-recovered.jpg" alt="plan: No changes. Both targets healthy. curl returns 200 OK." width="900"><br><sub><b>Screenshot 11.8.</b> <code>plan</code>: No changes. Both targets healthy. <code>curl</code> returns 200 OK.</sub></p>

<p align="center"><img src="docs/screenshots/s11-09-notes-pushed.jpg" alt="Step 11 notes committed and pushed (commit 4e492fa)." width="900"><br><sub><b>Screenshot 11.9.</b> Step 11 notes committed and pushed (commit <code>4e492fa</code>).</sub></p>

Notes: [docs/drift-demo](docs/drift-demo.md)

---

### Step 12: Terraform import

<p align="center"><img src="docs/diagrams/step-12-flow.svg" alt="Animated flow diagram for Step 12: Terraform import" width="100%"></p>

**Goal.** Bring a bucket that was created **outside** Terraform under Terraform management, without creating it again.

**Theory.** `terraform import` records an existing resource in the state. It does **not** write the code and does not create anything. I write the resource block first, then import. A resource block alone does not connect an existing resource: the first plan would try to create it.

**What I did.** I used a separate folder (`envs/import-demo`) with its own state key, so the dev environment was not touched. I created the bucket with the AWS CLI, planned (1 to add), imported it, planned again (No changes), restored the final code with 2 tags, applied, verified the tags and destroyed the demo bucket.

**Commands**

```bash
cd envs/import-demo
terraform init
terraform state list                                      # empty
aws s3api head-bucket --bucket jb-import-demo-aps1-d14j2  # 404 before

aws s3api create-bucket --bucket jb-import-demo-aps1-d14j2 --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1

# main.tf (temporary, bucket name only):
#   resource "aws_s3_bucket" "imported" { bucket = "jb-import-demo-aps1-d14j2" }
terraform plan                                            # 1 to add

terraform import aws_s3_bucket.imported jb-import-demo-aps1-d14j2
terraform state list
terraform plan                                            # No changes

git restore main.tf                                       # final code, with 2 tags
terraform apply                                           # 0 added, 1 changed
aws s3api get-bucket-tagging --bucket jb-import-demo-aps1-d14j2 --output table
terraform plan                                            # No changes

pwd                                                       # check the folder first!
terraform destroy
terraform state list
aws s3api head-bucket --bucket jb-import-demo-aps1-d14j2  # 404 again
```

**Result**

| Check | Before import | After import |
|---|---|---|
| `terraform state list` | no resources | `aws_s3_bucket.imported` |
| `terraform plan` | 1 to add | No changes |

Then 1 change (tags `Name = jb-import-demo`, `Project = project6`), and 1 destroyed at the end. I checked the folder before `destroy` because the dev environment was still running.

<p align="center"><img src="docs/screenshots/s12-01-import-demo-setup.jpg" alt="envs/import-demo: the main.tf, the backend key envs/import-demo/terraform.tfstate, and terraform init." width="900"><br><sub><b>Screenshot 12.1.</b> <code>envs/import-demo</code>: the <code>main.tf</code>, the backend key <code>envs/import-demo/terraform.tfstate</code>, and <code>terraform init</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s12-02-before-bucket.jpg" alt="state list is empty and aws s3api head-bucket returns 404. The bucket does not exist yet." width="900"><br><sub><b>Screenshot 12.2.</b> <code>state list</code> is empty and <code>aws s3api head-bucket</code> returns 404. The bucket does not exist yet.</sub></p>

<p align="center"><img src="docs/screenshots/s12-03-bucket-console.jpg" alt="Console: the S3 bucket exists after I create it with the AWS CLI." width="900"><br><sub><b>Screenshot 12.3.</b> Console: the S3 bucket exists after I create it with the AWS CLI.</sub></p>

<p align="center"><img src="docs/screenshots/s12-04-bucket-created-cli.jpg" alt="aws s3api create-bucket, then head-bucket works. terraform state list is still empty." width="900"><br><sub><b>Screenshot 12.4.</b> <code>aws s3api create-bucket</code>, then <code>head-bucket</code> works. <code>terraform state list</code> is still empty.</sub></p>

<p align="center"><img src="docs/screenshots/s12-05-plan-1-to-add.jpg" alt="With a resource block that has only the bucket name, plan says 1 to add. Terraform does not know the bucket yet." width="900"><br><sub><b>Screenshot 12.5.</b> With a resource block that has only the bucket name, <code>plan</code> says <b>1 to add</b>. Terraform does not know the bucket yet.</sub></p>

<p align="center"><img src="docs/screenshots/s12-06-import-successful.jpg" alt="terraform import aws_s3_bucket.imported jb-import-demo-aps1-d14j2: Import successful!" width="900"><br><sub><b>Screenshot 12.6.</b> <code>terraform import aws_s3_bucket.imported jb-import-demo-aps1-d14j2</code>: <b>Import successful!</b></sub></p>

<p align="center"><img src="docs/screenshots/s12-07-after-import.jpg" alt="state list shows the bucket. plan now says No changes." width="900"><br><sub><b>Screenshot 12.7.</b> <code>state list</code> shows the bucket. <code>plan</code> now says <b>No changes</b>.</sub></p>

<p align="center"><img src="docs/screenshots/s12-08-restore-code.jpg" alt="git restore main.tf brings back the final code with 2 tags. Then apply starts." width="900"><br><sub><b>Screenshot 12.8.</b> <code>git restore main.tf</code> brings back the final code with 2 tags. Then <code>apply</code> starts.</sub></p>

<p align="center"><img src="docs/screenshots/s12-09-apply-tags.jpg" alt="terraform apply: 0 added, 1 changed, 0 destroyed (the two tags)." width="900"><br><sub><b>Screenshot 12.9.</b> <code>terraform apply</code>: 0 added, <b>1 changed</b>, 0 destroyed (the two tags).</sub></p>

<p align="center"><img src="docs/screenshots/s12-10-tags-check.jpg" alt="aws s3api get-bucket-tagging shows Name and Project. plan: No changes." width="900"><br><sub><b>Screenshot 12.10.</b> <code>aws s3api get-bucket-tagging</code> shows <code>Name</code> and <code>Project</code>. <code>plan</code>: No changes.</sub></p>

<p align="center"><img src="docs/screenshots/s12-11-tags-console.jpg" alt="Console: the bucket shows 2 tags." width="900"><br><sub><b>Screenshot 12.11.</b> Console: the bucket shows 2 tags.</sub></p>

<p align="center"><img src="docs/screenshots/s12-12-destroy-demo.jpg" alt="terraform destroy removes only the demo bucket. state list is empty and head-bucket returns 404." width="900"><br><sub><b>Screenshot 12.12.</b> <code>terraform destroy</code> removes only the demo bucket. <code>state list</code> is empty and <code>head-bucket</code> returns 404.</sub></p>

<p align="center"><img src="docs/screenshots/s12-13-bucket-gone.jpg" alt="Console: the demo bucket cannot be found any more." width="900"><br><sub><b>Screenshot 12.13.</b> Console: the demo bucket cannot be found any more.</sub></p>

<p align="center"><img src="docs/screenshots/s12-14-notes-pushed.jpg" alt="Step 12 notes committed and pushed (commit e3f986d)." width="900"><br><sub><b>Screenshot 12.14.</b> Step 12 notes committed and pushed (commit <code>e3f986d</code>).</sub></p>

Notes: [docs/step-12](docs/step-12-terraform-import.md)

---

### Step 13: Destroy and clean up

<p align="center"><img src="docs/diagrams/step-13-flow.svg" alt="Animated flow diagram for Step 13: Destroy and clean up" width="100%"></p>

**Goal.** Remove the dev environment and prove nothing is left running.

**Theory.** `terraform destroy` removes only what is in **that** state. Preview it first with `plan -destroy`. After destroy, check in AWS and not only in the Terraform output.

**Commands**

```bash
cd envs/dev
terraform state list | wc -l                                  # 33
terraform plan -destroy -no-color | grep -E '^Plan:|Error'    # Plan: 0 to add, 0 to change, 30 to destroy.

# what is running in the region before the destroy
aws ec2 describe-instances --region ap-south-1 --filters Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query "Reservations[].Instances[].[Tags[?Key=='Name']|[0].Value,State.Name]" --output text --no-cli-pager
aws elbv2 describe-load-balancers --region ap-south-1 --query "LoadBalancers[].LoadBalancerName" --no-cli-pager
aws ec2 describe-nat-gateways --region ap-south-1 --filter Name=state,Values=pending,available,deleting \
  --query "NatGateways[].State" --no-cli-pager
aws ec2 describe-addresses --region ap-south-1 --query "length(Addresses)" --no-cli-pager

terraform destroy
terraform state list                                          # empty
```

After the destroy I ran the same AWS checks again, plus a check for target groups and Auto Scaling Groups. Nothing was left. (The account also has two stopped servers that are not part of this project. I did not touch them.)

**Result.** `Destroy complete! Resources: 30 destroyed` (the Auto Scaling Group took 6m7s). The state is empty. No load balancer, target group, Auto Scaling Group, active NAT gateway or Elastic IP is left.

Not removed on purpose (not in the dev state): the state bucket, the lock table, the secret in Secrets Manager, and the IAM user with its access key.

<p align="center"><img src="docs/screenshots/s13-01-before-destroy.jpg" alt="Before the destroy: state list has 33 lines, plan -destroy says 30 to destroy, and the AWS CLI shows what is running in the region." width="900"><br><sub><b>Screenshot 13.1.</b> Before the destroy: <code>state list</code> has 33 lines, <code>plan -destroy</code> says <b>30 to destroy</b>, and the AWS CLI shows what is running in the region.</sub></p>

<p align="center"><img src="docs/screenshots/s13-02-destroy-30.jpg" alt="terraform destroy: Destroy complete! Resources: 30 destroyed (the Auto Scaling Group took 6m7s)." width="900"><br><sub><b>Screenshot 13.2.</b> <code>terraform destroy</code>: <b>Destroy complete! Resources: 30 destroyed</b> (the Auto Scaling Group took 6m7s).</sub></p>

<p align="center"><img src="docs/screenshots/s13-03-after-destroy.jpg" alt="After the destroy: empty state, servers terminated, no load balancer, target group or Auto Scaling Group, no NAT gateway, Elastic IP count 0." width="900"><br><sub><b>Screenshot 13.3.</b> After the destroy: empty state, servers terminated, no load balancer, target group or Auto Scaling Group, no NAT gateway, Elastic IP count 0.</sub></p>

<p align="center"><img src="docs/screenshots/s13-04-notes-pushed.jpg" alt="Step 13 notes committed and pushed (commit faecd1d)." width="900"><br><sub><b>Screenshot 13.4.</b> Step 13 notes committed and pushed (commit <code>faecd1d</code>).</sub></p>

Before the destroy, the Elastic IP count was **4**, and after it **0**. See [troubleshooting](#step-13-elastic-ip-count-went-from-4-to-0).

Notes: [docs/step-13](docs/step-13-destroy-and-cleanup.md)

---

### Step 14: Standalone and state migration

<p align="center"><img src="docs/diagrams/step-14-flow.svg" alt="Animated flow diagram for Step 14: Standalone and state migration" width="100%"></p>

**Goal.** Build one web server with a single-folder setup (no modules), start with local state, then move the state to S3.

**Theory.** **State migration** moves Terraform's state records to a new backend. It does not create a new server. Each configuration needs its **own state key**.

**Changes I made before the apply**

| Change | Reason |
|---|---|
| Removed the SSH rule and `ssh_cidr` | SSH was open to any IPv4 address by default and was not needed |
| Image filter: Amazon Linux 2 to Amazon Linux 2023 | Amazon Linux 2 is past its end of support date |
| Name prefix `jb-standalone` | my own naming |
| Local backend changed to S3 (after the apply) | state migration practice |

**Commands** (in `standalone`)

```bash
terraform init
terraform validate
terraform plan                       # 7 to add
terraform apply                      # 7 added
curl -i --max-time 10 "$(terraform output -raw web_url)"
ls -l terraform.tfstate && terraform state list

# change backend "local" to backend "s3" in main.tf:
#   bucket = "jb-tfstate-aps1-d14j2", key = "standalone/terraform.tfstate",
#   region = "ap-south-1", use_lockfile = true, encrypt = true
terraform init -migrate-state        # answer: yes
aws s3 ls s3://jb-tfstate-aps1-d14j2/standalone/
terraform plan                       # No changes

terraform plan -destroy              # 7 to destroy
terraform destroy
terraform state list                 # empty

# before pushing
git status --short -uall
git check-ignore -v standalone/terraform.tfstate standalone/.terraform
```

**Result**

| Check | Result |
|---|---|
| plan / apply | 7 to add / 7 added |
| Web response | 200 OK, Apache, page "Hello from Terraform standalone demo" |
| State entries | 8 (7 resources + 1 data source) |
| After migration | state file in S3 (17.3 KB), plan: No changes |
| Old local state file | still on disk (ignored by Git, not shared) |
| destroy | 7 destroyed, server terminated, VPC count 0 |

**Build**

<p align="center"><img src="docs/screenshots/s14-01-ami-filter.jpg" alt="The image filter in standalone/main.tf changed to Amazon Linux 2023 (al2023-ami-2023.-x86_64)." width="900"><br><sub><b>Screenshot 14.1.</b> The image filter in <code>standalone/main.tf</code> changed to Amazon Linux 2023 (<code>al2023-ami-2023.*-x86_64</code>).</sub></p>

<p align="center"><img src="docs/screenshots/s14-02-init.jpg" alt="terraform init in standalone: local backend, AWS provider v5.100.0." width="900"><br><sub><b>Screenshot 14.2.</b> <code>terraform init</code> in <code>standalone</code>: local backend, AWS provider v5.100.0.</sub></p>

<p align="center"><img src="docs/screenshots/s14-03-plan-7-to-add.jpg" alt="terraform plan: 7 to add." width="900"><br><sub><b>Screenshot 14.3.</b> <code>terraform plan</code>: <b>7 to add</b>.</sub></p>

<p align="center"><img src="docs/screenshots/s14-04-plan-filtered.jpg" alt="The plan filtered to the key lines: 7 resources, t3.micro, and the security group has only port 80 (no port 22)." width="900"><br><sub><b>Screenshot 14.4.</b> The plan filtered to the key lines: 7 resources, <code>t3.micro</code>, and the security group has only port 80 (no port 22).</sub></p>

<p align="center"><img src="docs/screenshots/s14-05-apply-7-added.jpg" alt="terraform apply: 7 added. The public IP is hidden." width="900"><br><sub><b>Screenshot 14.5.</b> <code>terraform apply</code>: <b>7 added</b>. The public IP is hidden.</sub></p>

<p align="center"><img src="docs/screenshots/s14-06-instance-console.jpg" alt="Console: the standalone server is running (t3.micro, 3/3 checks)." width="900"><br><sub><b>Screenshot 14.6.</b> Console: the standalone server is running (<code>t3.micro</code>, 3/3 checks).</sub></p>

<p align="center"><img src="docs/screenshots/s14-07-vpc-console.jpg" alt="Console: VPC jb-standalone-vpc." width="900"><br><sub><b>Screenshot 14.7.</b> Console: VPC <code>jb-standalone-vpc</code>.</sub></p>

**Test**

<p align="center"><img src="docs/screenshots/s14-08-curl-200.jpg" alt="curl -i to web_url: HTTP/1.1 200 OK from Apache with Hello from Terraform standalone demo." width="900"><br><sub><b>Screenshot 14.8.</b> <code>curl -i</code> to <code>web_url</code>: <b>HTTP/1.1 200 OK</b> from Apache with "Hello from Terraform standalone demo".</sub></p>

<p align="center"><img src="docs/screenshots/s14-09-browser-page.jpg" alt="The same page in the browser." width="900"><br><sub><b>Screenshot 14.9.</b> The same page in the browser.</sub></p>

**State migration**

<p align="center"><img src="docs/screenshots/s14-10-local-state.jpg" alt="The local terraform.tfstate file (17,697 bytes) and state list: 7 resources + 1 data source." width="900"><br><sub><b>Screenshot 14.10.</b> The local <code>terraform.tfstate</code> file (17,697 bytes) and <code>state list</code>: 7 resources + 1 data source.</sub></p>

<p align="center"><img src="docs/screenshots/s14-11-backend-s3-edit.jpg" alt="The backend local block replaced by backend s3 (key standalone/terraform.tfstate, use_lockfile = true)." width="900"><br><sub><b>Screenshot 14.11.</b> The <code>backend "local"</code> block replaced by <code>backend "s3"</code> (key <code>standalone/terraform.tfstate</code>, <code>use_lockfile = true</code>).</sub></p>

<p align="center"><img src="docs/screenshots/s14-12-migrate-state.jpg" alt="terraform init -migrate-state: Terraform asks to copy the state to the new s3 backend. I answered yes." width="900"><br><sub><b>Screenshot 14.12.</b> <code>terraform init -migrate-state</code>: Terraform asks to copy the state to the new <code>s3</code> backend. I answered <code>yes</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s14-13-s3-folders.jpg" alt="The state bucket now has two folders: envs/ and standalone/." width="900"><br><sub><b>Screenshot 14.13.</b> The state bucket now has two folders: <code>envs/</code> and <code>standalone/</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s14-14-standalone-state-s3.jpg" alt="standalone/terraform.tfstate (17.3 KB) is in the bucket." width="900"><br><sub><b>Screenshot 14.14.</b> <code>standalone/terraform.tfstate</code> (17.3 KB) is in the bucket.</sub></p>

<p align="center"><img src="docs/screenshots/s14-15-plan-after-migration.jpg" alt="plan after the migration: No changes. The old local state file is still on disk." width="900"><br><sub><b>Screenshot 14.15.</b> <code>plan</code> after the migration: <b>No changes</b>. The old local state file is still on disk.</sub></p>

**Destroy and push**

<p align="center"><img src="docs/screenshots/s14-16-plan-destroy.jpg" alt="terraform plan -destroy: 7 to destroy." width="900"><br><sub><b>Screenshot 14.16.</b> <code>terraform plan -destroy</code>: 7 to destroy.</sub></p>

<p align="center"><img src="docs/screenshots/s14-17-destroy-7.jpg" alt="terraform destroy: 7 destroyed." width="900"><br><sub><b>Screenshot 14.17.</b> <code>terraform destroy</code>: <b>7 destroyed</b>.</sub></p>

<p align="center"><img src="docs/screenshots/s14-18-after-destroy.jpg" alt="After the destroy: empty state, server terminated, jb-standalone-vpc count 0." width="900"><br><sub><b>Screenshot 14.18.</b> After the destroy: empty state, server terminated, <code>jb-standalone-vpc</code> count 0.</sub></p>

<p align="center"><img src="docs/screenshots/s14-19-standalone-commit.jpg" alt="Commit 72720cb with the 4 standalone files. The secret check says No match." width="900"><br><sub><b>Screenshot 14.19.</b> Commit <code>72720cb</code> with the 4 standalone files. The secret check says <code>No match</code>.</sub></p>

<p align="center"><img src="docs/screenshots/s14-20-readme-commit.jpg" alt="The earlier README update (commit 31cc2df). The secret check says No match." width="900"><br><sub><b>Screenshot 14.20.</b> The earlier README update (commit <code>31cc2df</code>). The secret check says <code>No match</code>.</sub></p>

| Point | `standalone` | `envs/dev` |
|---|---|---|
| Code | one folder | modules + a root module |
| State | local, then S3 | S3 |
| Servers | 1 EC2 | Auto Scaling Group |
| Server subnet | public | private |
| Load balancer and NAT | no | yes |

Notes: [docs/step-14](docs/step-14-standalone.md)

---

<p align="center"><img src="docs/diagrams/sec-errors.svg" alt="7. Errors and troubleshooting" width="100%"></p>

## 7. Errors and troubleshooting

Everything that went wrong, what caused it, and how I fixed it. These are real problems from my own runs.

### 7.1 Summary table

| # | Step | Problem | Cause | Fix |
|---|---|---|---|---|
| 1 | 3 | State bucket name rejected | capital letters in the name | use lowercase: `jb-tfstate-aps1-d14j2` |
| 2 | 5 | `terraform validate`: `Module not installed` | a module was switched on but not yet installed in the folder | run `terraform init` again |
| 3 | 5 | Plan blocked by required variable `app_secret_arn` | the variable has no default, even when the security module is off | temporary value in `terraform.tfvars`, real secret ARN before applying the security module |
| 4 | 8 | New servers judged unhealthy and replaced | grace period of 60 s was too short for the start-up script | raised to **120 s** in `modules/compute/main.tf` |
| 5 | 7 | ALB returned **503** | no app servers registered yet (expected before Step 8) | deploy the compute module |
| 6 | 9 | `apply` timed out: `want exactly 2 healthy instance(s) ... have 1` | the CPU alarm of the scaling policy had lowered the desired count from 2 to 1 | checked the activity history, set min and desired to 2 with the AWS CLI for testing |
| 7 | 10 | Partial apply after the lock test | I typed `yes` to `apply -var="app_port=8081"` | read the plan, applied the normal code (0 add, 3 change, 0 destroy) |
| 8 | 10 | Console showed 168 state versions, CLI showed 57 | not confirmed | used the CLI count (57) in my notes, because I can show the exact command |
| 9 | 13 | Elastic IP count was 4, then 0 | ALB uses service-managed Elastic IPs (see below) | investigated, did not guess |
| 10 | 14 | Old local `terraform.tfstate` stayed after migration | `init -migrate-state` copies the state, it does not delete the local file | folder uses S3; file is ignored by Git; do not assume it is removed |
| 11 | Git | `git commit` said nothing to commit | I ran `git commit` without `git add` first | `git add <file>`, then commit |
| 12 | Git | `git push` asked for a password after a VS Code update | not recorded | restarted VS Code with `code .`, used a GitHub token |
| 13 | Git | A notes file was saved in the wrong folder | the terminal was in the reference-code folder | copied the file into my project, restored the other folder with `git checkout -- README.md` |

### Step 9: Apply timed out waiting for 2 healthy servers

- **Error:** `waiting for Auto Scaling Group (jb-app-dev-asg) capacity satisfied: timeout while waiting for state to become 'ok' (last state: 'want exactly 2 healthy instance(s) in Auto Scaling Group, have 1', timeout: 10m0s)`
- **First sign:** `terraform plan` showed `desired_capacity = 1 -> 2` (0 to add, 1 to change).
- **What I checked (without applying again):**

```bash
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names jb-app-dev-asg --region ap-south-1
aws autoscaling describe-scaling-activities --auto-scaling-group-name jb-app-dev-asg --region ap-south-1 --max-items 6
```

- **Found:** the group had desired 1, min 1, max 4 and one healthy server. The activity history (times are UTC, India is UTC + 5:30) showed that the **low CPU alarm** of the target tracking policy had reduced the count from 2 to 1.
- **Not confirmed:** why the apply did not bring the count back to 2. I did not see a new launch between the scale-in and my CLI command.
- **Temporary fix** (manual, outside Terraform, so it is a drift I noted):

```bash
aws autoscaling update-auto-scaling-group --auto-scaling-group-name jb-app-dev-asg \
  --min-size 2 --desired-capacity 2 --region ap-south-1
```

- **Lesson:** read the scaling activity history before guessing. Auto Scaling can change the desired count after Terraform creates the group, so the code and the real count can differ.

### Step 10: Partial apply after the lock test

- **Mistake:** I typed `yes` to a test apply with `app_port=8081`.
- **Symptom:** a normal `terraform plan` (without `-var`) showed `0 to add, 3 to change, 0 to destroy`: the app security group, the launch template and the Auto Scaling Group.
- **Comparison of AWS and the code** (read-only checks):

| Item | Code | AWS | Match |
|---|---|---|---|
| App security group port | 8080 | **8081** | no |
| Target group port | 8080 | 8080 | yes |
| Desired servers | 2 | 1 | no |
| Min / Max | 1 / 4 | 1 / 4 | yes |

- **Cause:** the `-var` value was only for that command, but the completed changes stayed. The security group now allowed only 8081 from the load balancer while the target group still used 8080. **Likely** reason for the partial change (not confirmed, I did not capture the error): the target group could not be replaced because the listener was still using it.
- **Fix:** read the plan summary, then `terraform apply` with the normal code. Result: 0 added, 3 changed, 0 destroyed (the Auto Scaling Group update took 27 s).
- **Checks:** `plan` says No changes, the security group is on 8080, target health is checked, `/health` returns 200 OK.
- **Why the healthy count went from 2 to 1 afterwards:** the activity history showed servers failing the ELB health check while the ports did not match, then the low CPU alarm lowering the count from 2 to 1 (normal auto scaling).
- **Lessons:**
  - Locking stops a second run. It does not stop a wrong change that I approve.
  - Terraform does **not** roll back completed changes. After a partial apply, run `plan` and compare with AWS before doing anything else.
  - Do not use `force-unlock` unless I am sure no other run is active.
  - Use a harmless change for a lock test.

### Step 13: Elastic IP count went from 4 to 0

I expected 1 Elastic IP (for the NAT gateway). The count was 4 before the destroy and 0 after. AWS documentation says an Application Load Balancer uses [service-managed Elastic IPs](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html), one per enabled Availability Zone. My load balancer used 3 zones, so most likely 3 addresses belonged to the load balancer and 1 to the NAT gateway. I did not check the owner of each address before the destroy, so this is based on the documentation and my setup, not on direct proof.

### Step 14: Local state file after migration

After `terraform init -migrate-state`, my old local `terraform.tfstate` stayed on disk with the same size. The folder was configured for S3 and `plan` showed No changes. Git ignores the old file. Do not assume migration removes the local copy.

---

<p align="center"><img src="docs/diagrams/sec-security.svg" alt="8. Security" width="100%"></p>

## 8. Security

- No access keys or passwords are in the code or the notes.
- The code takes only the secret **ARN**. `terraform.tfvars` is git-ignored and never committed.
- State files and `.terraform/` are git-ignored. State can contain sensitive data, so I never opened or shared it.
- The state bucket has versioning, default encryption and public access blocked.
- Dev servers are in private subnets with no public IP. Port 8080 is open only to the load balancer security group.
- The IAM role of the servers can read only one secret and write only to its own log path.
- Standalone has no SSH rule. Its port 80 is open to the internet for the practice page only.
- `.terraform.lock.hcl` is committed to record provider versions.
- Before each push I scanned the notes: `grep -nE 'AKIA|ASIA|[0-9]{12}|arn:aws|@gmail'` (no output = clean). I never used `git add .`.
- In the screenshots the account ID, user ID, email and public IP addresses are hidden.

---

<p align="center"><img src="docs/diagrams/sec-cleanup.svg" alt="9. Clean up" width="100%"></p>

## 9. Clean up

I destroyed the practice resources at the end of each session:

| What | How | Result |
|---|---|---|
| Dev environment (30 resources) | `terraform destroy` in `envs/dev` | 30 destroyed, state empty |
| Import demo bucket | `terraform destroy` in `envs/import-demo` | 1 destroyed |
| Standalone (7 resources) | `terraform destroy` in `standalone` | 7 destroyed |

Kept on purpose: the state bucket, the lock table, the secret in Secrets Manager and the IAM user. They are not part of the dev state. If you build this yourself, remove them at the end too (empty the versioned bucket before deleting it).

---

<p align="center"><img src="docs/diagrams/sec-reproduce.svg" alt="10. How to reproduce this project" width="100%"></p>

## 10. How to reproduce this project

**You need:** an AWS account, Terraform 1.10 or newer, AWS CLI, Git. The commands are in the steps above. In short:

```bash
# 0. credentials
aws configure                       # region ap-south-1
aws sts get-caller-identity

# 1. state bucket (once). Bucket names are global: use your own lowercase name.
cd modules/backend-bootstrap
terraform init
terraform apply -var="state_bucket_name=<your-unique-bucket-name>"

# 2. put YOUR bucket name in every backend block:
#    envs/dev/backend.tf, envs/import-demo/backend.tf, standalone/main.tf

# 3. create a secret in Secrets Manager, then keep only its ARN in a git-ignored file
cd ../../envs/dev
echo 'app_secret_arn = "<your-secret-arn>"' > terraform.tfvars

# 4. dev environment
terraform init
terraform validate
terraform plan
terraform apply
curl -i "http://$(terraform output -raw alb_dns_name)/health"      # wait a few minutes for the servers
terraform plan -destroy
terraform destroy

# 5. standalone (single folder)
cd ../../standalone
terraform init && terraform apply
curl -i --max-time 10 "$(terraform output -raw web_url)"            # wait 2 to 3 minutes after apply
terraform destroy
```

Tips: build **one module at a time** like I did (Steps 5 to 8) so each plan is small and easy to read. Always run `terraform plan` first and read the summary before you type `yes`.

---

<p align="center"><sub>Built and tested by Jhansi Bukke · Terraform · AWS · Hyderabad, India</sub></p>
