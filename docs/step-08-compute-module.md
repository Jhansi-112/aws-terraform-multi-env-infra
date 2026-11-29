# Step 08: Compute Module (Launch Template and ASG)

Project: Advanced Terraform infrastructure on AWS
Region: ap-south-1 (Mumbai)
Practical replay on: 29-11-2026

## 1. Objective
Create app servers behind the load balancer, managed by
an Auto Scaling Group with CPU based scaling.

## 2. Key terms
| Term | Meaning |
|---|---|
| AMI | Image used to start an EC2 instance |
| Launch template | Blueprint for EC2 instances |
| ASG | Auto Scaling Group; manages the instances |
| User data | Script that runs at the first server start |
| systemd | Linux service manager |
| Target tracking | Scaling to keep a metric near a target |
| Warm-up | Time before a new instance's metrics count |
| Grace period | Start-up time allowed for health checks |

## 3. Resources added (3)
| Resource | Name |
|---|---|
| Launch template | jb-app-dev-lt- (prefix) |
| Auto Scaling Group | jb-app-dev-asg |
| Scaling policy | jb-app-dev-cpu-target-tracking |

EC2 instances are created by the ASG, so they are not
separate resources in Terraform state.

## 4. Configuration in the code
| Setting | Value |
|---|---|
| AMI | Latest match for Amazon Linux 2023 x86_64 |
| Instance type | t3.micro |
| Desired / minimum / maximum | 2 / 1 / 4 |
| Subnets | Private subnets |
| Health check type | ELB |
| Grace period | 120 seconds |
| CPU target | 60 percent |

The launch template also attaches the instance profile
and the app security group. The ASG is connected to the
load balancer target group.

## 5. Start-up script (user data)
File: modules/compute/templates/user_data.sh.tpl
- Creates a health file and a home page in /opt/app
- Creates a systemd service named app.service
- Runs a Python web server on port 8080

## 6. Changes made to the reference code (original setup)
| Change | Reason |
|---|---|
| Use the public Amazon Linux 2023 AMI | The code expected a custom Packer image that I did not have |
| New user data web server | The ALB needs a response on /health |
| Added the app_port variable | One port value for the app |
| Removed ami_name_filter | No longer used |

## 7. Replay method
After Step 07, I restored the latest committed files.

```bash
cd envs/dev
git restore main.tf outputs.tf
terraform init
terraform validate
terraform plan
terraform apply
terraform state list | wc -l
```

## 8. Results
| Check | Result |
|---|---|
| apply | 3 added, 0 changed, 0 destroyed |
| Outputs | alb_dns_name and asg_name |
| state list | 33 entries (30 resources + 3 data sources) |
| Instances | 2 running, t3.micro |
| Availability Zones | ap-south-1b and ap-south-1c |
| Public IP | None |
| EC2 status checks | 3/3 passed on both |
| ASG status | At desired capacity, 2 instances |
| ASG health checks | EC2 and ELB, grace period 120 |
| Scaling policy | Enabled, CPU 60, warm-up 300 seconds |
| Scale in | Enabled |

EC2 status checks do not prove that the app works. The
app is tested through the load balancer in Step 09.

## 9. Problem faced in the original setup
| Item | Details |
|---|---|
| Problem | Servers were judged unhealthy and replaced |
| Cause | 60 second grace period was too short |
| Fix | Increased the grace period to 120 seconds |

The replay used the fixed code with 120 seconds.

## 10. Interview questions
**Launch template vs Auto Scaling Group?**
The template says how to create a server. The ASG
decides how many run and where.

**Why use private subnets for app servers?**
They get no public IP. App traffic is allowed only from
the ALB security group.

**How do private servers reach the internet?**
Outbound traffic goes through the NAT gateway.

**Grace period vs warm-up?**
The grace period delays health based replacement of a
new server. Warm-up delays counting its metrics for
the scaling policy.

**Can the server count change by itself?**
Yes. The policy can scale between 1 and 4 based on
average CPU.

**What would you improve?**
Bake the app into an image with Packer so new servers
need less setup at start-up. Use more than one NAT
gateway for better availability.
