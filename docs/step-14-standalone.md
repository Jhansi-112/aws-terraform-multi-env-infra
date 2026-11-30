# Step 14 - Standalone Terraform Practice and State Migration

Date: 30-11-2026
Region: ap-south-1 (Mumbai)

## 1. Objective
- Build one web server with a single-folder Terraform setup (no modules).
- Start with local state, then move it to S3.
- Test, destroy and verify the cleanup.

## 2. Key terms
| Term | Meaning |
|---|---|
| standalone | All Terraform code in one folder, without modules |
| Local state | State file on my laptop |
| Remote state | State file in S3 |
| State migration | Moving state records to a new backend |
| AMI | Image used to start a server |
| user_data | Script that runs at the first server start |

## 3. Resources (7)
VPC, public subnet, internet gateway, route table, route table
association, security group and EC2 server (t3.micro).
One data source looks up the server image.

## 4. Setup and changes
I copied main.tf, variables.tf, outputs.tf and the lock file
from the reference code into the standalone folder.

| Change | Reason |
|---|---|
| Removed the SSH rule and ssh_cidr | SSH was open to any IPv4 address by default and was not needed |
| Image filter: Amazon Linux 2 to Amazon Linux 2023 | Amazon Linux 2 is past its end of support date |
| Name prefix: jb-standalone | My own naming |

## 5. Deploy
    cd standalone
    terraform init
    terraform validate
    terraform plan
    terraform apply

| Check | Result |
|---|---|
| init | Local backend, AWS provider 5.100.0 |
| Lock file | Updated by init |
| validate | Configuration is valid |
| plan | 7 to add, 0 to change, 0 to destroy |
| Plan filter | t3.micro, ports 80 and 0 only, no port 22 |
| apply | 7 added |

Port 80 is the incoming rule. Port 0 with protocol -1 is the
outgoing rule for all traffic.

## 6. Test
    curl -i --max-time 10 "$(terraform output -raw web_url)"
    ls -l terraform.tfstate && terraform state list

| Check | Result |
|---|---|
| Web response | 200 OK, Apache on Amazon Linux |
| Page | Hello from Terraform standalone demo |
| State entries | 8 (7 resources and 1 data source) |
| Local state file | 17697 bytes |

## 7. State migration (local to S3)
First I listed the bucket. standalone/terraform.tfstate was
not listed.

    aws s3 ls s3://jb-tfstate-aps1-d14j2/ --recursive

I replaced backend "local" in main.tf with:

    backend "s3" {
      bucket       = "jb-tfstate-aps1-d14j2"
      key          = "standalone/terraform.tfstate"
      region       = "ap-south-1"
      use_lockfile = true
      encrypt      = true
    }

Then:

    terraform init -migrate-state
    aws s3 ls s3://jb-tfstate-aps1-d14j2/standalone/
    terraform plan

| Check | Result |
|---|---|
| Question from Terraform | Copy existing state to the new s3 backend (I typed yes) |
| State file in S3 | Present, 17697 bytes |
| Plan after migration | No changes |
| Old local state file | Still present, 17697 bytes |

Note: I expected the local file might become empty. It did
not. Terraform was configured to use S3. The old file is
ignored by Git and must not be shared.

## 8. Cleanup
    terraform plan -destroy
    terraform destroy
    terraform state list

I also checked the server state and VPC count with the AWS CLI.

| Check | Result |
|---|---|
| Destroy preview | 0 to add, 0 to change, 7 to destroy |
| destroy | 7 destroyed |
| State list | Empty |
| Server | Terminated |
| VPC jb-standalone-vpc count | 0 |

The state bucket is not managed by this folder, so destroy
did not remove it.

## 9. Git check before push
    git status --short -uall
    git check-ignore -v standalone/terraform.tfstate standalone/.terraform

Only 4 standalone files were new. The state file and the
.terraform folder were ignored.

## 10. standalone and envs/dev
| Point | standalone | envs/dev |
|---|---|---|
| Code | One folder | Modules and a root module |
| State | Local, then S3 | S3 |
| Servers | 1 EC2 | Auto Scaling Group |
| Server subnet | Public | Private |
| Load balancer and NAT | No | Yes |

## 11. What I learned
- One folder is easy to read for a small setup. Modules help
  with reuse.
- Check code for open ports and old images before apply.
- Each configuration needs its own state key.
- After migration, run plan and expect no changes.
- Check local state files after migration. Do not assume they
  are removed.

## 12. Interview questions and answers
Q: What is the difference between your two setups?
A: standalone keeps the code in one folder. My main setup uses
modules, a dev folder and remote state.

Q: How did you move state to S3?
A: I changed the backend block, ran terraform init
-migrate-state, checked the file in S3 and ran plan. It showed
no changes.

Q: Did migration create new resources?
A: No. It moved the state records.

Q: Why use a different state key?
A: So this setup does not use the same state file as dev or
import-demo.

Q: What did you change for security?
A: I removed the SSH rule because the web test did not need it.
Port 80 stayed open for the practice page.
