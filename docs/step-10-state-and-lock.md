# Step 10 - Terraform State, State Locking and Troubleshooting

Date: 30-11-2026
Environment: dev (ap-south-1)

## 1. Objective
- Check where Terraform keeps the state file.
- Compare the state with the real AWS resource.
- Check S3 versioning.
- Test state locking with two terminals.
- Record the problem that happened during the test and how I fixed it.

## 2. Key terms (simple English)
| Term | Meaning |
|---|---|
| State file | Terraform's record of the resources it manages |
| Remote backend | State is stored in S3, not on my laptop |
| State lock | Stops two Terraform runs from using the same state at the same time |
| .tflock | Lock file created in S3 while the lock is held |
| S3 versioning | S3 keeps old versions of the state file |
| Plan | Shows what Terraform wants to change. It does not change resources |
| Apply | Makes the changes |
| -var | Gives a variable value for that one command only. It does not edit the code |
| Partial apply | Some changes are completed, but the full change is not |
| Connection draining | A target being removed gets no new requests while old requests finish |
| Target tracking | Auto scaling adds or removes servers to follow a target value |

## 3. Backend setup (envs/dev/backend.tf)
| Setting | Value |
|---|---|
| Bucket | jb-tfstate-aps1-d14j2 |
| State key | envs/dev/terraform.tfstate |
| Region | ap-south-1 |
| Encryption | encrypt = true |
| Locking | use_lockfile = true (S3 lock file, Terraform 1.10 or later) |

## 4. Build the dev environment
```bash
cd envs/dev
terraform init
terraform apply
terraform plan
```
- apply result: 30 resources added.
- plan right after apply: No changes.

## 5. State checks
```bash
terraform state list | wc -l
terraform state show module.network.aws_vpc.main
aws ec2 describe-vpcs --region ap-south-1 --filters Name=tag:Name,Values=jb-app-dev-vpc --query "Vpcs[].{VpcId:VpcId,CIDR:CidrBlock}" --output table
aws s3api list-object-versions --bucket jb-tfstate-aps1-d14j2 --prefix envs/dev/terraform.tfstate --query "length(Versions[?Key=='envs/dev/terraform.tfstate'])" --no-cli-pager
```
| Check | Result |
|---|---|
| Items in state list | 33 (30 resources and 3 data sources) |
| VPC CIDR in state and AWS | 10.0.0.0/16 in both |
| VPC ID in state and AWS | Matched |
| State file in S3 | envs/dev/terraform.tfstate |
| Saved state versions | 57 (can include earlier practice sessions) |

I did not open, download or delete the state file. State can hold sensitive data.

## 6. State lock test
Terminal 1:
```bash
terraform apply -var="app_port=8081"
```
It showed the plan and waited at "Enter a value:". The lock is held while it waits.

Terminal 2:
```bash
terraform plan
```
Error in Terminal 2:
- Error acquiring the state lock
- Reason shown: PreconditionFailed
- Lock Info showed Operation: OperationTypeApply and Terraform version 1.16.5

| Check | Result |
|---|---|
| While Terminal 1 was waiting | terraform.tfstate.tflock was present in S3 |
| Second Terraform run | Blocked by the lock |
| After typing no in Terminal 1 | Apply cancelled |
| S3 after cancel | .tflock was gone, terraform.tfstate remained |

This lock error was expected. I did not use force-unlock.

## 7. My mistake
During the lock test, in one run of the 8081 apply in Terminal 1, I typed yes by mistake. The lock test must be ended with no.

I did not save the output or error of that run. In a later 8081 run I typed no, and its plan showed:
Plan: 1 to add, 2 to change, 1 to destroy.

## 8. The unexpected result
After the lock was released, a normal terraform plan (without -var) showed:
Plan: 0 to add, 3 to change, 0 to destroy.

I expected the code and AWS to match, apart from a possible server count change. I did not run apply until I understood all three changes.

## 9. Troubleshooting
All checks in this section only read information.

### 9.1 Which resources will change?
```bash
terraform plan -no-color | grep -E '^  # |^Plan:|^No changes'
```
Result: app security group, launch template and Auto Scaling Group.

### 9.2 Compare AWS with the code
```bash
aws ec2 describe-security-groups --region ap-south-1 --filters Name=group-name,Values=jb-app-dev-app-sg --query "SecurityGroups[].IpPermissions[].{From:FromPort,To:ToPort}" --output table
aws elbv2 describe-target-groups --region ap-south-1 --names jb-app-dev-tg --query "TargetGroups[].Port"
aws autoscaling describe-auto-scaling-groups --region ap-south-1 --auto-scaling-group-names jb-app-dev-asg --query "AutoScalingGroups[0].{Desired:DesiredCapacity,Min:MinSize,Max:MaxSize}" --output table
```
| Item | Code | AWS | Match |
|---|---|---|---|
| App security group port | 8080 | 8081 | No |
| Target group port | 8080 | 8080 | Yes |
| Desired servers | 2 | 1 | No |
| Min / Max | 1 / 4 | 1 / 4 | Yes |

### 9.3 Read the exact changes
```bash
terraform plan -no-color | grep -E '^  # |^ +[~+-] |->|^Plan:'
terraform plan -no-color | grep -E '^  # |desired_capacity|user_data|latest_version|^Plan:' | cut -c1-100
```
| Resource | Change in the plan |
|---|---|
| App security group | Port 8081 back to 8080 (source stays the ALB security group) |
| Launch template | user_data changes and a new version is created |
| Auto Scaling Group | desired_capacity 1 to 2 |

## 10. Root cause
- Confirmed: I typed yes to an 8081 apply. Afterwards AWS had the app security group on 8081, the launch template had changed, and the target group was still on 8080. So the 8081 change was only partly applied.
- Likely, not confirmed: the target group could not be replaced because the listener was still using it. I did not capture that error.
- Terraform does not automatically undo changes that were already completed.
- The -var value was only for that command. The code still said 8080, so the normal plan wanted to change AWS back.
- This was not a manual change in the AWS console. It came from my own Terraform apply.

Effect: the target group used 8080, but the app security group allowed only 8081 from the ALB. This blocks the ALB from reaching the app on 8080. I did not test the app while the ports did not match.

## 11. Fix
I ran the normal code without -var:
```bash
terraform apply
```
I checked the summary before typing yes:
Plan: 0 to add, 3 to change, 0 to destroy.

Result: 0 added, 3 changed, 0 destroyed. The Auto Scaling Group update took 27 seconds. No timeout this time.

## 12. Recovery checks
```bash
terraform plan
TG=$(aws elbv2 describe-target-groups --region ap-south-1 --names jb-app-dev-tg --query "TargetGroups[0].TargetGroupArn" --output text)
aws elbv2 describe-target-health --region ap-south-1 --target-group-arn "$TG" --query "TargetHealthDescriptions[].TargetHealth.State" --output text
curl -i http://$(terraform output -raw alb_dns_name)/health
```
| Check | Result |
|---|---|
| Plan right after the fix | No changes |
| App security group port | 8080 |
| Target health, first check | 1 healthy, 1 initial, 2 draining |
| Target health, next check | 2 healthy, 1 draining |
| /health through the ALB | 200 OK, ok |
| Target health, later check | 1 healthy, 2 draining |
| Final target health | 1 healthy |

"No changes" only means Terraform found nothing to change. It does not prove the app is healthy, so I also checked target health and /health.

## 13. Why did healthy servers go from 2 to 1?
```bash
aws autoscaling describe-scaling-activities --region ap-south-1 --auto-scaling-group-name jb-app-dev-asg --max-items 6 --query "Activities[].[StartTime,Cause]" --output text --no-cli-pager
```
AWS CLI times were in UTC. India time is UTC + 5:30.

| India time | Activity |
|---|---|
| 12:48:36 PM | A server failed the ELB health check, then a replacement was launched |
| 12:49:29 PM | Desired capacity changed from 1 to 2 (user request, matches my fix apply) |
| 12:52:43 PM | Another server failed the ELB health check and was replaced |
| 12:55:00 PM | AlarmLow (low CPU) triggered target tracking: desired 2 to 1 |

- The first health check failure happened while the ports did not match, so the mismatch was the likely cause. The activity history does not mention the port.
- The history does not show why the 12:52:43 server was unhealthy.
- The change from 2 to 1 was normal auto scaling.
- Final: desired 1, min 1, max 4. The AWS console showed "At desired capacity".
- The code still says desired 2, so a later plan may show 1 to 2. This can happen because target tracking changes the desired count.

## 14. What I learned
- Locking blocks a second Terraform run on the same state. It does not stop a wrong change that I approve.
- Read the plan summary before typing yes.
- Typing no cancels only the current run. It does not undo earlier changes.
- After a failed or partial apply, run plan and compare with AWS before doing anything else.
- Do not use force-unlock unless I am sure no other Terraform run is active.
- My lock test used a real change, so one wrong yes affected resources. Next time I would use a harmless change in a practice environment.

## 15. Possible improvements (not tested)
- Review target group replacement settings (create_before_destroy with name_prefix) so a port change can replace it safely.
- Decide whether Terraform should ignore desired_capacity changes made by auto scaling.

## 16. Interview questions and answers
Q: What is Terraform state locking?
A: It stops two runs from using the same state at the same time. I used the S3 lock file with use_lockfile = true.

Q: How did you test it?
A: I kept apply waiting in one terminal and ran plan in another. The second run failed with "Error acquiring the state lock".

Q: What is a partial apply? Have you seen one?
A: Yes, in my practice project. I approved a test port change by mistake. Some resources changed to 8081 but the target group stayed on 8080.

Q: How did you troubleshoot it?
A: I did not apply immediately. I listed the changing resources, compared AWS ports and server counts with the code, and read the plan differences.

Q: How did you fix it?
A: I confirmed the plan was 0 to add, 3 to change, 0 to destroy, then applied the normal code. I checked plan, ports, target health, /health and scaling activity.

Q: Does Terraform roll back a failed apply?
A: No, not automatically. Completed changes stay. I fix the cause and run plan and apply again.

Q: Why did the server count become 1 after the fix?
A: The low CPU alarm triggered the target tracking policy. The scaling activity history showed it.
