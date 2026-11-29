# Step 01: Environment Setup and AWS CLI Authentication

Project: Advanced Terraform infrastructure on AWS
Region: ap-south-1 (Mumbai)
Setup verified again on: 29-11-2026

## 1. Objective
Prepare a Linux workstation (Ubuntu on WSL) to provision AWS
infrastructure with Terraform in a safe way.

## 2. Toolchain
| Tool | Purpose | Verified version |
|---|---|---|
| Terraform | Infrastructure as Code (IaC) | 1.16.5 |
| AWS CLI | Work with AWS from the terminal | 2.37.10 |
| Git | Version control | 2.53.0 |
| VS Code (WSL) | Code editor | - |

Terraform 1.10 or newer is needed because the project uses
S3 state locking (`use_lockfile`).

```bash
terraform version
aws --version
git --version
```

## 3. Git identity
Git records an author name and email in each commit.

```bash
git config --global user.name
git config --global user.email
```

## 4. IAM (Identity and Access Management)
- IAM user for Terraform: `terraform-jb-user`
- Console access: not enabled during setup
- Attached policy: `AdministratorAccess` (learning account only)
- Root user is not used for Terraform

In a company, follow least privilege: give only the
permissions that are needed.

## 5. Access key rotation
1. Checked "Last used" for the old key.
2. Deactivated and deleted the old key.
3. Created a new access key for CLI use.
4. Description tag value: `project6-terraform`
5. Configured the CLI with the new key.

Safer order when a key is in use (zero downtime):
create new, update tools, test, deactivate old, verify, delete old.

## 6. CLI authentication and identity check
```bash
aws configure                 # region: ap-south-1, output: json
aws sts get-caller-identity   # which identity is the CLI using?
aws configure get region
aws iam list-attached-user-policies --user-name terraform-jb-user
```
Result: the identity is `terraform-jb-user`.
STS means Security Token Service.

## 7. Cost governance
- AWS Budget: $5 monthly cost budget for alerts
- A budget alert does not stop AWS resources or spending
- Destroy practice resources after each session

## 8. Pre-flight checks (before the practical replay)
These commands are read-only.

```bash
# Remote state bucket versioning
aws s3api get-bucket-versioning --bucket jb-tfstate-aps1-d14j2

# DynamoDB tables
aws dynamodb list-tables --region ap-south-1

# Secrets Manager (names only)
aws secretsmanager list-secrets --region ap-south-1 \
  --query "SecretList[].Name"

# EC2 instances (pending or running)
aws ec2 describe-instances --region ap-south-1 \
  --filters Name=instance-state-name,Values=pending,running \
  --query "Reservations[].Instances[].InstanceId"

# NAT gateways not yet deleted
aws ec2 describe-nat-gateways --region ap-south-1 \
  --query "NatGateways[?State!='deleted'].NatGatewayId"

# Load balancers (ALB/NLB/GWLB)
aws elbv2 describe-load-balancers --region ap-south-1 \
  --query "LoadBalancers[].LoadBalancerName"

# Elastic IPs
aws ec2 describe-addresses --region ap-south-1 \
  --query "Addresses[].PublicIp"
```

| Check | Result on 29-11-2026 |
|---|---|
| State bucket `jb-tfstate-aps1-d14j2` | Versioning enabled |
| Lock table `jb-tf-state-lock` | Present |
| Secret `jb/dev/app-secret` | Present |
| EC2 instances (pending or running) | None |
| NAT gateways | None |
| Load balancers | None |
| Elastic IPs | None |

Note: the `dev` environment locks state with an S3 lock file
(`use_lockfile = true`), not with the DynamoDB table.

## 9. Local repository checks
```bash
git branch --show-current          # main
git status                         # working tree clean
ls -a modules/backend-bootstrap    # terraform.tfstate present
```
The bootstrap module uses local state. Keep its
`terraform.tfstate` safe and never commit it to Git.
These notes do not back up that file.

## 10. Security practices
- No access keys in code, notes or GitHub
- AWS CLI stores the keys locally in `~/.aws/credentials`
- `.gitignore` excludes state files and `.tfvars` files
- Account ID and user ID are hidden in screenshots

## 11. Interview questions
**Why not use the root user?**
Root has full control of the account. I use a separate IAM
identity, so its access can be limited or removed.

**How do you check which AWS identity Terraform may use?**
I run `aws sts get-caller-identity` with the same profile and
environment. Terraform provider settings can override these,
so I check them too.

**What would you improve for production?**
Use temporary credentials through IAM roles or IAM Identity
Center, and give least-privilege permissions.
