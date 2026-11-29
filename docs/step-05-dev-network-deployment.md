# Step 05: Dev Environment and Network Deployment

Project: Advanced Terraform infrastructure on AWS
Region: ap-south-1 (Mumbai)
Practical replay on: 29-11-2026

## 1. Objective
Connect the dev environment to the S3 remote backend,
deploy only the network module, verify it and destroy it.

## 2. Key terms
| Term | Meaning |
|---|---|
| Root module | Folder where I run Terraform (envs/dev) |
| Child module | Module called by the root module |
| Remote state | State stored in S3 |
| State locking | Stops two runs writing state together |
| plan | Preview of proposed changes |
| apply | Makes the approved changes |
| destroy | Removes resources managed in this state |

## 3. Backend configuration (envs/dev/backend.tf)
- Bucket: jb-tfstate-aps1-d14j2
- Key: envs/dev/terraform.tfstate
- use_lockfile = true, encrypt = true
- Terraform 1.10 or newer

## 4. Original setup
Configured the backend, name_prefix jb-app-dev and the
region. Switched off security, alb, compute and the outputs
with block comments. Used a git-ignored terraform.tfvars.

## 5. Replay method
I loaded the old versions of two files from Git history.
These temporary changes were not committed.

```bash
cd envs/dev
git show 808f43a:envs/dev/main.tf > main.tf
git show 808f43a:envs/dev/outputs.tf > outputs.tf
```

app_secret_arn is a required variable. A temporary value
is enough while the security module is off. The command
below creates the file only if it is missing.

```bash
[ -f terraform.tfvars ] || echo 'app_secret_arn = "temporary-value"' > terraform.tfvars
```

## 6. Workflow
```bash
terraform init
terraform state list
terraform validate
terraform plan
terraform apply
terraform state list
terraform plan
terraform destroy
terraform state list
cd ../..
git restore envs/dev/main.tf envs/dev/outputs.tf
git status
```

## 7. Resources (18)
| Resource | Number |
|---|---|
| VPC | 1 |
| Internet gateway | 1 |
| Public subnets | 3 |
| Private subnets | 3 |
| Elastic IP | 1 |
| NAT gateway | 1 |
| Route tables | 2 |
| Route table associations | 6 |

## 8. Results
| Check | Result |
|---|---|
| State before deployment | Empty |
| validate | Configuration is valid |
| First plan | 18 to add |
| apply | 18 added |
| state list | 18 resources |
| Second plan | No changes |
| State object in S3 | Present |
| destroy | 18 destroyed |
| State after destroy | Empty |
| NAT gateways not deleted (region) | None |
| Elastic IPs (region) | None |
| VPC jb-app-dev-vpc | None |
| Git status after restore | Clean |

## 9. Cost control
The NAT gateway is charged while it exists. I destroyed
the network after practice. The state bucket remains.

## 10. Problem faced earlier
| Problem | Fix |
|---|---|
| Required app_secret_arn blocked plan while security was off | Used a temporary value, then the real ARN before applying security |

## 11. Interview questions
**Where do you run Terraform in a module setup?**
In the root module, here envs/dev. It calls the child
modules and passes values to them.

**Why check the plan before apply?**
To see what will be added, changed or destroyed.

**Why run plan again after apply?**
To confirm no further changes are needed.

**What does destroy remove?**
The resources managed in that state. The backend bucket
is managed separately, so it remained.

**Why is terraform.tfvars not committed here?**
It holds my local values, including a secret ARN. The
secret value itself stays in AWS Secrets Manager.
