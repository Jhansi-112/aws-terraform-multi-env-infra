# Step 09: Application Verification and Troubleshooting

Project: Advanced Terraform infrastructure on AWS
Region: ap-south-1 (Mumbai)
Practical replay on: 29-11-2026

## 1. Objective
Test the app through the load balancer and check that the
Auto Scaling Group (ASG) replaces a terminated server.

## 2. Key terms
| Term | Meaning |
|---|---|
| Target health | ALB view of whether a target can serve |
| Load balancing | Sharing requests between targets |
| Self-healing | Replacing a failed server automatically |
| Connection draining | Time for open requests to finish |
| Desired capacity | Number of instances the ASG aims for |
| Scale in | Removing instances |
| Drift | Real settings differ from the Terraform code |

## 3. Traffic flow
User -> ALB port 80 -> healthy target port 8080
App servers are in private subnets.

## 4. Problem faced

### 4.1 First sign
terraform plan at about 8:22 PM (IST):
```text
~ desired_capacity = 1 -> 2
Plan: 0 to add, 1 to change, 0 to destroy.
```
AWS had a desired count of 1. My code says 2.

### 4.2 Error from terraform apply
I applied the change. It kept running for 10 minutes:
```text
Error: waiting for Auto Scaling Group (jb-app-dev-asg)
capacity satisfied: timeout while waiting for state to
become 'ok' (last state: 'want exactly 2 healthy
instance(s) in Auto Scaling Group, have 1',
timeout: 10m0s)
```
Meaning: Terraform stopped waiting. It wanted 2 healthy
instances and found 1.

## 5. Troubleshooting steps
I did not apply again. I checked the reason first.

### Check 1: ASG capacity and instance health
```bash
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names jb-app-dev-asg \
  --region ap-south-1
```
Result: desired 1, minimum 1, maximum 4.
One instance was InService and Healthy.

### Check 2: Scaling activity history
```bash
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name jb-app-dev-asg \
  --region ap-south-1 --max-items 6
```
The output opened in a pager (':' at the bottom).
I pressed q to return to the prompt.

AWS times were in UTC. IST is UTC + 5:30.

| Time (IST) | Activity |
|---|---|
| About 6:22 PM | ASG created with 2 instances |
| About 6:36 PM | Low CPU alarm: desired 2 to 1 |

The alarm name contained AlarmLow. It triggered the
policy jb-app-dev-cpu-target-tracking.

## 6. Cause
| Item | Status |
|---|---|
| Why the count first dropped from 2 to 1 | Confirmed: low CPU alarm of the target tracking policy |
| Why apply did not result in 2 | Not confirmed |

I saw no new launch activity between the 6:36 PM
scale-in and my CLI command at about 9:42 PM.

## 7. Workaround
I set the minimum and desired count to 2, so that the
policy could not scale below 2 during testing.
```bash
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name jb-app-dev-asg \
  --min-size 2 --desired-capacity 2 \
  --region ap-south-1
```
I ran it twice. Both runs set the same values.

This is a temporary manual change outside Terraform.
The code still has minimum 1. I did not change the code.
The activity history showed a new instance launched
after this command.

## 8. Verification

### 8.1 Target health
```bash
TG=$(aws elbv2 describe-target-groups --names jb-app-dev-tg \
  --region ap-south-1 \
  --query "TargetGroups[0].TargetGroupArn" --output text)

aws elbv2 describe-target-health --target-group-arn "$TG" \
  --region ap-south-1 --output table \
  --query "TargetHealthDescriptions[].{Instance:Target.Id,Health:TargetHealth.State,Reason:TargetHealth.Reason}"
```
Result: 2 healthy targets.

### 8.2 Health page and load balancing (in envs/dev)
```bash
curl -i "http://$(terraform output -raw alb_dns_name)/health"

for i in 1 2 3 4 5 6; do
  curl -s "http://$(terraform output -raw alb_dns_name)"
done
```
Results: 200 OK with body ok. Two different servers
replied, 3 requests each.

### 8.3 Browser
The app page opened with the http:// address.

## 9. Self-healing test
1. I terminated one app instance in the EC2 console.
2. The ASG took it out of service after an EC2 health
   check found it terminated or stopped.
3. The ASG launched a replacement.
4. The old target went through connection draining.
5. Later, 2 targets were healthy.
6. Six new requests got replies from 2 servers.

Availability during the replacement is not recorded.

## 10. Results
| Check | Result |
|---|---|
| Targets after workaround | 2 healthy |
| /health | 200 OK |
| Load balancing | 2 servers replied |
| Browser | App page opened |
| Replacement instance | Launched |
| Targets after recovery | 2 healthy |
| App after recovery | 2 servers replied |

## 11. HTTP and HTTPS
The ALB security group allows ports 80 and 443, but the
code has only an HTTP listener on port 80. HTTPS needs a
domain that I control, a certificate and a 443 listener.

## 12. Lessons learned
- Read scaling activity history before guessing.
- Check capacity, instance health and target health.
- Auto Scaling can change desired capacity after
  Terraform creates the group.
- Manual changes must be tracked, because they differ
  from the code.

Possible improvement (not tested): use ignore_changes
for desired_capacity, so Terraform does not reset the
count chosen by Auto Scaling. To always keep two
servers, set the minimum to 2 in the code.

## 13. Interview questions
**Tell me about a problem you troubleshot.**
terraform apply timed out because it wanted 2 healthy
instances and found 1. I checked the ASG capacity and
its activity history. The history showed that a low CPU
alarm had earlier reduced the count from 2 to 1. For
testing, I set the minimum to 2 and got 2 healthy
targets. I could not confirm why that apply failed to
reach 2.

**How did you prove load balancing?**
Requests to one ALB address got replies from two
different servers.

**What happens if an app server is terminated?**
In my test the ASG launched a replacement, and later
both targets were healthy.

**EC2 status check vs target health check?**
EC2 status checks test the instance and the system under
it. The target health check tests the app response on
the configured port and path.
