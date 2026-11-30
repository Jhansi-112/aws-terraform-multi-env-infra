# Step 12 - Terraform Import (existing S3 bucket)

Date: 30-11-2026
Region: ap-south-1

## 1. Objective
Bring an S3 bucket that was created outside Terraform under Terraform management, without creating it again.

## 2. Key terms (simple English)
| Term | Meaning |
|---|---|
| Import | Records an existing resource in Terraform state |
| Resource block | Code that describes a resource Terraform should manage |
| Resource address | Name of the resource in Terraform, for example aws_s3_bucket.imported |
| Import ID | Value that identifies the real resource. For an S3 bucket it is the bucket name |
| State | Terraform's record of the resources it manages |
| Tags | Name and value labels on AWS resources |

## 3. Drift (Step 11) and import (Step 12)
| Step 11 | Step 12 |
|---|---|
| Terraform already managed the listener | Terraform did not manage the bucket yet |
| I deleted it by hand | I created it outside Terraform and imported it |

## 4. Separate folder and state
- Folder: envs/import-demo
- State key: envs/import-demo/terraform.tfstate
- The dev environment has its own state, so this demo did not change it.

## 5. Starting point
```bash
cd envs/import-demo
terraform init
terraform state list
aws s3api head-bucket --bucket jb-import-demo-aps1-d14j2
```
- State list showed no resources.
- head-bucket showed 404 Not Found (expected before creation).

## 6. Create the bucket outside Terraform (AWS CLI)
```bash
aws s3api create-bucket --bucket jb-import-demo-aps1-d14j2 --region ap-south-1 --create-bucket-configuration LocationConstraint=ap-south-1
```
The bucket appeared in the S3 console. State list still showed no resources.

## 7. Write the resource block and plan
The code in GitHub already has the final tags. For practice, I temporarily used a block with only the bucket name.

```hcl
resource "aws_s3_bucket" "imported" {
  bucket = "jb-import-demo-aps1-d14j2"
}
```
terraform plan showed: 1 to add, 0 to change, 0 to destroy.

Reason: the code had the bucket, but the state did not record it. I did not run apply.

## 8. Import
```bash
terraform import aws_s3_bucket.imported jb-import-demo-aps1-d14j2
```
Result: Import successful!

The import command did not create a bucket and did not write or change my code.

## 9. Check state and plan
```bash
terraform state list
terraform plan
```
| Check | Before import | After import |
|---|---|---|
| State list | No resources | aws_s3_bucket.imported |
| Plan | 1 to add | No changes |

## 10. Change the imported bucket through code
```bash
git restore main.tf
git status
terraform apply
aws s3api get-bucket-tagging --bucket jb-import-demo-aps1-d14j2 --output table
terraform plan
```
- git restore removed my temporary edit. Git showed a clean working tree.
- Apply: 0 added, 1 changed, 0 destroyed.
- Tags: Name = jb-import-demo, Project = project6.
- Tags were confirmed with the AWS CLI and in the S3 console.
- Plan after apply: No changes.

## 11. Cleanup
```bash
pwd
terraform destroy
terraform state list
aws s3api head-bucket --bucket jb-import-demo-aps1-d14j2
```
- I checked the folder and the plan before typing yes, because the dev environment was still running.
- Destroy: 1 destroyed (only the demo bucket).
- State list showed no resources.
- head-bucket showed 404 Not Found.
- The S3 console showed that the bucket could not be found.

No code change was committed in this step.

## 12. What I learned
- A resource block alone does not connect an existing resource to Terraform.
- After import, always run plan and review every difference before apply.
- Import does not mean the code is correct. The plan helps check it.
- Check the folder before apply or destroy when more than one environment exists.
- In a real project, an imported resource may be in use. Do not destroy it just to clean up a test. To stop managing a resource without deleting it, remove it from state in a controlled way (terraform state rm, or a removed block in Terraform 1.7 or later).

## 13. Other options (not tested in this practice)
- Terraform 1.5 and later supports import blocks. The import can be reviewed in plan before apply.
- With an import block, terraform plan -generate-config-out can create starting code. The generated code needs review.
- Terraform 1.7 and later supports for_each in import blocks, which helps with many similar resources.
- A data block only reads information. It does not import a resource.

## 14. Interview questions and answers
Q: What is terraform import?
A: It records an existing resource in Terraform state so Terraform can manage it, without creating it again.

Q: What did you import?
A: In my practice project I created an S3 bucket with the AWS CLI and imported it into a separate state.

Q: Why did plan show 1 to add before import?
A: The resource was in my code but not in state.

Q: Does the import command write the code?
A: No. I wrote the resource block first.

Q: How did you check the import?
A: State list showed the bucket and plan showed No changes.

Q: How did you prove Terraform manages it?
A: I added two tags through code, applied 1 change, and checked the tags in AWS.

Q: How would you handle many existing resources?
A: I would list them first and import in small groups, using import blocks. I would review the plan for each group. I have practised only a single bucket import.
