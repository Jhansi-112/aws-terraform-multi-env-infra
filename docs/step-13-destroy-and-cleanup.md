# Step 13: Destroy and Cleanup

## 1. Objective

Safely remove the dev environment after practice, and verify the cleanup to avoid extra cost.

## 2. Key terms

| Term | Simple meaning |
|---|---|
| terraform destroy | Removes the resources that Terraform manages in this state |
| Destroy preview | `terraform plan -destroy` shows what will be removed, without removing it |
| Data source | Reads information. It does not create a resource |
| Service-managed IP | A public IP that an AWS service creates and manages |
| CloudTrail | AWS record of account actions: what, when and who |

## 3. Checks before destroy

    cd envs/dev
    terraform state list | wc -l
    terraform plan -destroy

I also used AWS CLI commands to list servers, load balancers, NAT gateways and the Elastic IP count in ap-south-1.

| Check | Result |
|---|---|
| State entries | 33 (30 resources and 3 data sources) |
| Destroy preview | 0 to add, 0 to change, 30 to destroy |
| Dev server | Running |
| Other servers in the account | 2 stopped, not part of this project's dev state |
| Load balancer | Only jb-app-dev-alb |
| NAT gateway | 1 available |
| Elastic IP count | 4 |

## 4. Destroy

    terraform destroy

I checked the plan before typing yes.

Result: Destroy complete! Resources: 30 destroyed.

The Auto Scaling group took 6 minutes 7 seconds to delete. The output then showed other resources being removed, including subnets, security groups, the VPC and the IAM role. Terraform deletes resources in dependency order.

## 5. Verification with AWS CLI

| Check | Result |
|---|---|
| terraform state list | Empty |
| Dev servers | Terminated |
| Other 2 servers | Still stopped |
| Load balancers | None |
| Target groups | None |
| Auto Scaling groups | None |
| NAT gateways (pending, available, deleting) | None |
| Elastic IP count | 0 |

## 6. Verification in the AWS console

| Page | Result |
|---|---|
| Elastic IPs | No addresses in the Mumbai region |
| NAT gateways | jb-app-dev-nat shows Deleted |
| Volumes | 2 volumes remain (gp3, 8 GiB and 20 GiB) |

I did not check which servers the 2 volumes are attached to, and I did not delete them. Volumes can cost money.

I did not do a billing check in this step.

## 7. Question I investigated: Elastic IP count went from 4 to 0

I first expected the dev setup to use only 1 Elastic IP (for the NAT gateway).

- The count was 4 before destroy and 0 after destroy.
- CloudTrail, when I checked it, showed one ReleaseAddress event for that day. It was by my Terraform IAM user, at the time of the destroy.
- AWS documentation says an Application Load Balancer uses service-managed Elastic IPs, one per enabled Availability Zone. They appear in describe-addresses and are released when no longer in use.
- My load balancer used 3 Availability Zones.

Conclusion: most likely 3 addresses belonged to the load balancer and 1 to the NAT gateway. I did not check the owner of each address before destroy, so this is based on AWS documentation and my setup.

Reference: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html

## 8. What the dev destroy did not remove

These are not in the dev state, so this destroy did not manage them:

- Terraform state bucket
- Lock table from the backend setup (not used by dev)
- Application secret in Secrets Manager
- IAM user and access key used by Terraform
- Other servers and storage in the account

I did not re-check all of these in this step. Some of them can cost money, so I will review them in the final project cleanup.

## 9. What I learned

- Preview a destroy and check the folder before typing yes.
- terraform destroy only manages what is in that state.
- AWS CLI list commands can also show resources that Terraform does not manage. The current folder does not change their result.
- After destroy, verify in AWS and not only in the Terraform output.
- Do not delete unknown resources. First find out who uses them.
- An unexpected number should be investigated, not guessed.

## 10. Possible improvements (not tested)

- Before destroy, list each Elastic IP with its service-managed value to see the owner.
- Add the same tags to all project resources to make cost and cleanup checks easier.
- Set an AWS Budget alert.

## 11. Interview questions

**Q: How do you destroy an environment safely?**
A: In my practice project, I checked the folder and state, previewed the destroy, reviewed the number of resources, then confirmed. After that I verified with AWS CLI and the console.

**Q: Does terraform destroy delete everything in the AWS account?**
A: No. It destroys the resources managed in that configuration and state.

**Q: Why did state list show 33 entries but destroy remove 30 resources?**
A: 3 entries were data sources. They only read information.

**Q: Did you see anything unexpected during cleanup?**
A: Yes. The Elastic IP count went from 4 to 0. From AWS documentation, I concluded that 3 were most likely managed by the load balancer and 1 was for NAT.
