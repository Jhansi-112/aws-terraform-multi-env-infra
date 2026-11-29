# Step 03: Bootstrap the Remote State Backend

Project: Advanced Terraform infrastructure on AWS
Region: ap-south-1 (Mumbai)
Setup verified again on: 29-11-2026

## 1. Objective
Create the AWS resources for Terraform remote state before
the dev environment uses them.

## 2. Key terms
| Term | Meaning |
|---|---|
| State file | Terraform's record of managed resources |
| Remote backend | State storage outside my laptop (S3) |
| State locking | Stops two runs writing state together |
| Bootstrap | One-time setup of the backend resources |

## 3. Work done (original setup)
1. Changed the default region to ap-south-1.
2. Changed the lock table name and tags to my names.
3. Ran init, validate and plan (5 to add).
4. Ran apply. 5 resources were created.
5. Verified in AWS, then committed and pushed the code.

Code change commit: 1aebae5

## 4. Resources
| Terraform resource | Purpose |
|---|---|
| aws_s3_bucket.tf_state | Bucket for state files |
| aws_s3_bucket_versioning.tf_state | Keeps old versions |
| aws_s3_bucket_server_side_encryption_configuration.tf_state | Default encryption (SSE-KMS) |
| aws_s3_bucket_public_access_block.tf_state | Blocks public access |
| aws_dynamodb_table.tf_lock | Lock table (older locking method) |

- Bucket: jb-tfstate-aps1-d14j2
- Table: jb-tf-state-lock (partition key LockID)

## 5. Original apply command (history)
The resources already exist. I did not run apply again.

```bash
terraform apply -var="state_bucket_name=jb-tfstate-aps1-d14j2"
```

## 6. Verification commands
Run from modules/backend-bootstrap.

```bash
git --no-pager show 1aebae5 -- main.tf variables.tf
terraform init       # prepare folder and providers
terraform validate   # check the configuration is valid
terraform state list # resources tracked in state
terraform plan -var="state_bucket_name=jb-tfstate-aps1-d14j2"
```

| Check | Result on 29-11-2026 |
|---|---|
| terraform init | Completed |
| terraform validate | Configuration is valid |
| terraform state list | 5 resources |
| terraform plan | No changes |
| S3 bucket (console) | Present in ap-south-1 |
| Bucket versioning (CLI) | Enabled |
| DynamoDB table (console) | Active, key LockID |

## 7. State design
| Configuration | State location |
|---|---|
| backend-bootstrap | Local terraform.tfstate file |
| envs/dev | S3: envs/dev/terraform.tfstate |

- The dev environment locks state with an S3 lock file
  (use_lockfile = true).
- It does not use the DynamoDB table.
- DynamoDB-based locking in the S3 backend is deprecated.
- Keep the local bootstrap state safe. Never commit it.

## 8. Problem faced earlier
| Problem | Fix |
|---|---|
| Bucket name with capital letters was rejected | Used lowercase letters |

## 9. Interview questions
**Why is a bootstrap step needed?**
The S3 bucket must exist before another configuration can
use it as its backend.

**Why enable versioning on the state bucket?**
It helps me recover an older state version if the state is
damaged or changed by mistake.

**What does "No changes" in a plan mean?**
Terraform found no changes needed to make the managed
resources match the configuration.

**What if the local bootstrap state is lost?**
The AWS resources still exist, but Terraform loses its
record of them. I would restore a backup or import them.

**What would you improve?**
Enable prevent_destroy on the state bucket, store the
bootstrap state safely, and limit access to the bucket.
