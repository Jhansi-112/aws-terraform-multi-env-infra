# Step 11 - Terraform Drift Demo (resource deleted by hand)

Date: 30-11-2026
Environment: dev (ap-south-1)

## 1. Objective
- Make a manual change in AWS, outside Terraform.
- Check the effect on the app.
- Use Terraform to detect the change and restore the resource.

## 2. Key terms (simple English)
| Term | Meaning |
|---|---|
| Drift | Real AWS resources no longer match Terraform because of a change outside Terraform |
| Listener | Receives requests on a load balancer port and forwards them |
| Target group | The group of servers that receive traffic from the load balancer |
| Refresh | Terraform reads the real resources from AWS during plan |
| Plan | Shows what Terraform wants to change. It does not change resources |
| Apply | Makes the approved changes |

## 3. Step 10 problem and Step 11 demo
| Step 10 | Step 11 |
|---|---|
| Partial apply of my own Terraform command | Manual delete in the AWS console |

## 4. Check the starting point
```bash
cd envs/dev
terraform plan
curl -i http://$(terraform output -raw alb_dns_name)/health
```
| Check | Result before the demo |
|---|---|
| Plan | 0 to add, 1 to change, 0 to destroy (only desired_capacity 1 to 2) |
| App | 200 OK, ok |

The desired_capacity difference was there before the demo. Auto scaling had reduced the count to 1 earlier. Checking first helped me separate it from the drift.

## 5. Manual change in the AWS console
EC2, Load Balancers, jb-app-dev-alb, Listeners and rules, HTTP:80, delete listener.

- AWS showed: Successfully deleted listener.
- The load balancer stayed Active.
- I deleted only the listener.

## 6. Effect on the app
```bash
curl -i --max-time 10 http://$(terraform output -raw alb_dns_name)/health
```
Error:
curl: (7) Failed to connect ... port 80 ... Could not connect to server

The load balancer had no listener on port 80, so the app did not work through its URL. This was expected in the demo.

## 7. Detect the drift
```bash
terraform plan
```
Plan: 1 to add, 1 to change, 0 to destroy.

| Item in the plan | Meaning |
|---|---|
| module.alb.aws_lb_listener.http will be created | The drift: Terraform found the listener was missing |
| desired_capacity 1 to 2 | The difference seen before the demo |

## 8. Restore
```bash
terraform apply
```
I checked the summary before typing yes.

| Item | Result |
|---|---|
| Apply | 1 added, 1 changed, 0 destroyed |
| Listener | Created |
| Auto Scaling Group update | Completed in 25 seconds |

## 9. Recovery checks
```bash
terraform plan
TG=$(aws elbv2 describe-target-groups --region ap-south-1 --names jb-app-dev-tg --query "TargetGroups[0].TargetGroupArn" --output text)
aws elbv2 describe-target-health --region ap-south-1 --target-group-arn "$TG" --query "TargetHealthDescriptions[].TargetHealth.State" --output text
curl -i --max-time 10 http://$(terraform output -raw alb_dns_name)/health
```
| Check | Result |
|---|---|
| AWS console | HTTP:80 forwards to jb-app-dev-tg |
| Plan | No changes |
| Target health | healthy healthy |
| /health through the ALB | 200 OK, ok |

No code was changed in this step.

## 10. What I learned
- Check plan before a test, so old differences are not mixed with new ones.
- A load balancer can be Active while the app is not reachable.
- Terraform plan can find a managed resource that was deleted by hand.
- Terraform acts when I run it. In this project it did not repair the listener by itself.
- Read every item in the plan before apply.
- Normal infrastructure changes should go through code and review.

## 11. Interview questions and answers
Q: What is Terraform drift?
A: It is when real resources no longer match Terraform because they were changed outside Terraform.

Q: How did you test it?
A: In my practice project I deleted the ALB HTTP:80 listener in the AWS console. The app could not be reached on port 80.

Q: How did you detect it?
A: I ran terraform plan. It showed that the listener will be created.

Q: How did you fix it?
A: I reviewed the plan and ran terraform apply. Then I checked the console, plan, target health and the /health page.

Q: Does Terraform fix drift automatically?
A: No, not in my setup. I had to run plan and apply.

Q: What if the manual change was correct and should stay?
A: I would first agree on it, then update the Terraform code to match and check the plan. Otherwise a later apply can undo it.

Q: Your plan had two changes. Were both caused by the manual delete?
A: No. The server count difference was already there. Only the missing listener came from my manual delete.
