# AWS Terraform Multi-Environment Infrastructure

An AWS practice project built with Terraform: reusable modules, a dev environment, remote state in S3, and a simple single-folder setup (`standalone`).

- **Region:** ap-south-1 (Mumbai)
- **Tools used:** Terraform 1.16.5, AWS CLI 2.37.10, Git 2.53.0, VS Code with Ubuntu (WSL)
- **Detailed notes:** the `docs/` folder

I started from reference code, built my own repository, and made changes and fixes for my AWS setup. This is a learning project, not a production system. Practice resources are destroyed after use.

## Contents
1. [Architecture](#architecture)
2. [Project structure](#project-structure)
3. [Core theory](#core-theory)
4. [Before you run](#before-you-run)
5. [Steps 1 to 14](#steps-1-to-14)
6. [Troubleshooting](#troubleshooting)
7. [Security](#security)
8. [Limits and next improvements](#limits-and-next-improvements)

## Architecture

### Dev environment (30 resources)
```
User -> ALB (port 80, public subnets) -> Target group -> App servers (port 8080, private subnets)
App servers -> NAT gateway -> Internet gateway -> Internet
```
| Module | Resources | What it creates |
|---|---|---|
| network | 18 | VPC, 3 public and 3 private subnets, internet gateway, Elastic IP, NAT gateway, 2 route tables, 6 associations |
| security | 6 | IAM role, policy, policy attachment, instance profile, 2 security groups |
| alb | 3 | Application Load Balancer, target group, HTTP listener |
| compute | 3 | Launch template, Auto Scaling Group (min 1, desired 2, max 4), CPU target tracking at 60% |

### Standalone (7 resources)
```
Browser -> Internet -> Internet gateway -> EC2 web server (port 80, public subnet)
```
VPC, public subnet, internet gateway, route table, route table association, security group and one EC2 server.

## Project structure
```
modules/
  backend-bootstrap/   state bucket and lock table (run once)
  network/
  security/
  alb/
  compute/
envs/
  dev/                 root module that calls the 4 modules
  import-demo/         terraform import practice
standalone/            single-folder setup without modules
docs/                  step-by-step notes
```

| Configuration | State location |
|---|---|
| modules/backend-bootstrap | Local file (keep it safe, never commit it) |
| envs/dev | S3 key `envs/dev/terraform.tfstate` |
| envs/import-demo | S3 key `envs/import-demo/terraform.tfstate` |
| standalone | Local first, then moved to S3 key `standalone/terraform.tfstate` |

## Core theory
| Term | Simple meaning |
|---|---|
| Resource | Something Terraform creates and manages |
| Data source | Reads or builds information. It does not create AWS infrastructure |
| Module | Reusable group of Terraform files |
| Root module | The folder where I run Terraform |
| Variable / output | A value going in / a value shown or shared |
| State | Terraform's record of managed resources |
| Backend | Where the state is stored |
| State lock | Stops two runs using the same state at the same time |
| Drift | Real resources differ from Terraform because of an outside change |
| Import | Records an existing resource in state |

| Command | What it does |
|---|---|
| `terraform init` | Prepares the folder: backend, providers and modules |
| `terraform validate` | Checks that the configuration is valid |
| `terraform plan` | Shows proposed changes |
| `terraform apply` | Makes the approved changes |
| `terraform state list` | Lists what the state tracks |
| `terraform plan -destroy` | Previews a destroy |
| `terraform destroy` | Removes resources managed in this state |
| `terraform import` | Adds an existing resource to state |
| `terraform init -migrate-state` | Moves state to a new backend |

Terraform commands use the current folder and its state. AWS CLI list commands query the account and region, whatever the folder is.

## Before you run
- Terraform 1.10 or newer (needed for `use_lockfile`), AWS CLI, Git.
- AWS credentials set with `aws configure`. Check with `aws sts get-caller-identity`.
- These resources can cost money. The NAT gateway, load balancer, servers, disks and public IPv4 addresses are examples.
- S3 bucket names are global. Use your own bucket name, and change it in every `backend` block (`envs/dev`, `envs/import-demo`, `standalone/main.tf`).

### 1. Bootstrap (once)
```bash
cd modules/backend-bootstrap
terraform init
terraform plan -var="state_bucket_name=<your-unique-bucket-name>"
terraform apply -var="state_bucket_name=<your-unique-bucket-name>"
```

### 2. Dev environment
Create a secret in AWS Secrets Manager. Put only its ARN in `envs/dev/terraform.tfvars` (ignored by Git):
```hcl
app_secret_arn = "<your-secret-arn>"
```
```bash
cd envs/dev
terraform init
terraform validate
terraform plan
terraform apply
curl -i "http://$(terraform output -raw alb_dns_name)/health"
terraform plan -destroy
terraform destroy
```

### 3. Standalone
It needs the state bucket. To use local state only, remove the `backend "s3"` block before the first `init`.
```bash
cd standalone
terraform init
terraform validate
terraform plan
terraform apply
curl -i --max-time 10 "$(terraform output -raw web_url)"
terraform destroy
```
Wait 2 to 3 minutes after apply before testing the page.

## Steps 1 to 14

### Step 1: Tools and AWS access
**Theory:** Terraform needs an AWS identity. I used the IAM user `terraform-jb-user`, not the root user. It has `AdministratorAccess` because this is a learning account. In a company, use least privilege and temporary credentials.
```bash
terraform version
aws --version
git --version
aws configure
aws sts get-caller-identity
```
I rotated the access key and set a $5 monthly AWS Budget. A budget alert does not stop resources or spending. [Notes](docs/step-01-environment-setup-and-aws-access.md)

### Step 2: My own repository
**Theory:** Git saves versions of the code. `.gitignore` keeps untracked state files, `.tfvars` files and `.terraform/` out of Git.

I copied the 5 modules, the dev environment and `.gitignore` into my project, committed and pushed to GitHub.
```bash
git status
git remote -v
git ls-files | grep -E '\.terraform/|tfstate|tfvars'
```
No output from the last command means nothing matched. [Notes](docs/step-02-source-code-and-git-repository.md)

### Step 3: Remote state backend
**Theory:** the S3 bucket must exist before another configuration can use it, so a bootstrap folder creates it first.

5 resources: S3 bucket, versioning, default encryption, public access block and a DynamoDB table. Dev locks with the S3 lock file, not the DynamoDB table.
```bash
cd modules/backend-bootstrap
terraform init
terraform validate
terraform state list
terraform plan -var="state_bucket_name=jb-tfstate-aps1-d14j2"
```
Replay result: 5 resources, No changes. [Notes](docs/step-03-remote-state-backend.md)

### Step 4: Network module
**Theory:** a public subnet has a route to an internet gateway. A private subnet does not. A NAT gateway gives private subnets outbound access. `count` makes several resources from one block.

I changed the Availability Zones to ap-south-1a, 1b and 1c. VPC CIDR is 10.0.0.0/16. One NAT gateway is used to reduce cost. [Notes](docs/step-04-network-module-region.md)

### Step 5: Dev network deployment
**Theory:** `envs/dev` is the root module. It calls child modules and passes values to them.
```bash
cd envs/dev
terraform init
terraform validate
terraform plan
terraform apply
terraform state list
terraform plan
terraform destroy
```
Result: 18 added, then No changes, state object present in S3, 18 destroyed. In the replay I loaded older file versions from Git history to turn modules on one at a time. [Notes](docs/step-05-dev-network-deployment.md)

### Step 6: Security module
**Theory:** an IAM role gives a server temporary credentials, so no access keys are stored on it. A security group is a stateful firewall.

- The role can use Session Manager messaging (all resources), write logs under `/jb-app-dev/`, and read one secret.
- The ALB group allows 80 and 443 from the internet.
- The app group allows 8080 only from the ALB group.

Result: 24 added (18 network + 6 security). State: 26 entries (24 resources + 2 data sources). [Notes](docs/step-06-security-module.md)

### Step 7: Load balancer module
**Theory:** a listener receives requests on a port. A target group holds the servers that receive them. A health check decides if a target can receive traffic (`/health`, code 200).
```bash
curl -i "http://$(terraform output -raw alb_dns_name)"
```
Result: 3 added. State: 29 entries. The page returned **503**, which was expected because no app servers existed yet. [Notes](docs/step-07-alb-module.md)

### Step 8: Compute module
**Theory:** a launch template says how to create a server. An Auto Scaling Group decides how many run and where.

- Amazon Linux 2023, t3.micro, private subnets, no public IP.
- A start-up script runs a small Python web server on port 8080.
- Changes to the reference code: public AMI instead of a custom image I did not have, a new web server script, and an `app_port` variable.
- Health check grace period raised from 60 to 120 seconds.

Result: 3 added, 2 servers running. State: 33 entries (30 resources + 3 data sources). [Notes](docs/step-08-compute-module.md)

### Step 9: App verification and self-healing
**Theory:** EC2 status checks test the instance and the system under it. Target health checks test the app response.
```bash
curl -i "http://$(terraform output -raw alb_dns_name)/health"
for i in 1 2 3 4 5 6; do curl -s "http://$(terraform output -raw alb_dns_name)"; done
```
Result: 200 OK, replies from 2 servers. I terminated one server, and the Auto Scaling Group launched a replacement. [Notes](docs/step-09-app-verification.md)

### Step 10: State and locking
**Theory:** a lock stops two runs from using the same state together. With `use_lockfile = true`, S3 holds a `.tflock` file while the lock is held.

- Terminal 1: run `terraform apply -var="app_port=8081"` and wait at the approval question.
- Terminal 2: run `terraform plan`. It fails with `Error acquiring the state lock`.
- Terminal 1: type **no**.

The VPC ID and CIDR matched between state and AWS. I also hit a partial apply (see Troubleshooting). [Notes](docs/step-10-state-and-lock.md)

### Step 11: Drift
**Theory:** drift means real resources no longer match Terraform because of a change made outside it.

I deleted the ALB HTTP:80 listener in the AWS console. The app could not be reached. `terraform plan` showed the listener would be created, and `terraform apply` restored it. A server count change that existed before the demo was also in the plan. Afterwards: No changes and 200 OK. [Notes](docs/drift-demo.md)

### Step 12: Import
**Theory:** import records an existing resource in state without creating it again. The command does not write the code.
```bash
aws s3api create-bucket --bucket jb-import-demo-aps1-d14j2 --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1
cd envs/import-demo
terraform init
terraform plan
terraform import aws_s3_bucket.imported jb-import-demo-aps1-d14j2
terraform plan
terraform apply
terraform destroy
```
Run these commands from the project folder, with your own bucket name in the command and the code. In my practice, the first plan used a temporary resource block with only the bucket name (1 to add). After import it showed No changes. I then restored the committed code, added 2 tags with apply, verified them and destroyed the demo bucket. With the committed code, a plan right after import may show the tag change. [Notes](docs/step-12-terraform-import.md)

### Step 13: Destroy and cleanup
**Theory:** destroy manages only what is in that state. Preview it, then verify in AWS.
```bash
cd envs/dev
terraform state list | wc -l
terraform plan -destroy
terraform destroy
terraform state list
```
Result: 30 destroyed, state empty. No load balancer, target group, Auto Scaling Group, active NAT gateway or Elastic IP was listed. Two volumes remained in the account. I did not check what they belong to and did not delete them. [Notes](docs/step-13-destroy-and-cleanup.md)

### Step 14: Standalone and state migration
**Theory:** `standalone` keeps the code in one folder without modules. State migration moves Terraform's state records to a new backend. It does not create a new server.

Changes I made before apply:
| Change | Reason |
|---|---|
| Removed the SSH rule and `ssh_cidr` | SSH was open to any IPv4 address by default and was not needed |
| Amazon Linux 2 image filter changed to Amazon Linux 2023 | Amazon Linux 2 is past its end of support date |
| Name prefix `jb-standalone` | My own naming |
| Local backend changed to S3 (after apply) | State migration practice |

```bash
cd standalone
terraform init
terraform validate
terraform plan
terraform apply
curl -i --max-time 10 "$(terraform output -raw web_url)"
terraform state list
# change backend "local" to backend "s3" in main.tf
terraform init -migrate-state
terraform plan
terraform plan -destroy
terraform destroy
```
Result: 7 added, 200 OK, 8 state entries (7 resources + 1 data source), state copied to S3, No changes after migration, 7 destroyed. [Notes](docs/step-14-standalone.md)

| Point | standalone | envs/dev |
|---|---|---|
| Code | One folder | Modules and a root module |
| State | Local, then S3 | S3 |
| Servers | 1 EC2 | Auto Scaling Group |
| Server subnet | Public | Private |
| Load balancer and NAT | No | Yes |

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| State bucket name rejected | Capital letters in the name | Use lowercase |
| `Module not installed` after enabling a module (first run) | Module not yet installed in the folder | Run `terraform init` again |
| Plan blocked by required `app_secret_arn` while security was off | Required variable had no value | Temporary value, then the real ARN before applying security |
| New servers judged unhealthy and replaced (first run) | 60 second grace period was too short | Raised to 120 seconds |
| ALB returned 503 | No app servers registered yet (expected at Step 7) | Deploy compute |
| Git push asked for a password after a VS Code update (first run) | Not recorded | Restarted VS Code, then used a GitHub token |

### Apply timed out waiting for 2 healthy servers (Step 9)
- **Error:** `want exactly 2 healthy instance(s) in Auto Scaling Group, have 1`
- **Check:** ASG capacity, then scaling activity history (times are in UTC; India is UTC + 5:30).
```bash
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names jb-app-dev-asg --region ap-south-1
aws autoscaling describe-scaling-activities --auto-scaling-group-name jb-app-dev-asg --region ap-south-1 --max-items 6
```
- **Found:** a low CPU alarm had reduced the desired count from 2 to 1. Why the apply did not get back to 2 was **not confirmed**.
- **Workaround:** set minimum and desired to 2 with the AWS CLI for testing. This was a manual change outside Terraform.

### Partial apply after the lock test (Step 10)
- **Mistake:** I typed `yes` to a test apply with `app_port=8081`.
- **Symptom:** a normal plan showed 3 changes. The app security group allowed 8081, but the target group still used 8080.
- **Likely cause of the partial change (not confirmed):** the target group could not be replaced while the listener used it.
- **Fix:** I compared AWS with the code, read the plan, then applied the normal code (3 changed).
- **Checks:** No changes, security group on 8080, target health and `/health` 200 OK.
- **Lesson:** Terraform does not automatically undo completed changes. Read the plan before typing `yes`. Use a harmless change for lock tests.

### Elastic IP count went from 4 to 0 (Step 13)
I expected 1 Elastic IP. AWS documentation says an Application Load Balancer uses [service-managed Elastic IPs](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html), one per enabled Availability Zone. Most likely 3 were for the load balancer and 1 for the NAT gateway. I did not check the owner of each address.

### Local state file after migration (Step 14)
After `init -migrate-state`, my old local `terraform.tfstate` stayed with the same size. The folder was configured to use S3, and plan showed No changes. Git ignores the old file. Do not assume migration removes the local copy.

## Security
- No access keys or passwords are stored in the code.
- The code takes only the secret ARN. `terraform.tfvars` is not committed.
- State files and `.terraform/` are ignored by Git. State can contain sensitive data.
- The state bucket has versioning, default encryption and public access blocked.
- App servers in dev have no public IP. Port 8080 is open only to the ALB security group.
- Standalone has no SSH rule. Its port 80 is open to the internet for the practice page.
- Both setups use HTTP only. HTTPS is not set up. The dev ALB security group also allows 443, but there is no 443 listener.
- `.terraform.lock.hcl` is committed to record provider versions.

## Limits and next improvements
These are ideas. I have **not** built or tested them here.
- HTTPS with a certificate
- NAT gateway design that handles an Availability Zone failure
- Golden AMI with Packer
- A prod environment
- CI/CD with OIDC, without stored keys
- Least-privilege permissions for the Terraform identity
- A decision on how Terraform should treat Auto Scaling's desired count
