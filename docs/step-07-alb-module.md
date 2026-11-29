# Step 07: Application Load Balancer Module

Project: Advanced Terraform infrastructure on AWS
Region: ap-south-1 (Mumbai)
Practical replay on: 29-11-2026

## 1. Objective
Add a public Application Load Balancer (ALB), a target
group and an HTTP listener.

## 2. Key terms
| Term | Meaning |
|---|---|
| ALB | Layer 7 load balancer for HTTP and HTTPS |
| Listener | Waits for requests on a port |
| Target group | Group of backends that receive requests |
| Health check | Tests if a target can receive traffic |
| Internet-facing | Load balancer reachable from the internet |
| Output value | Value Terraform shows from the configuration |

## 3. Resources added (3)
| Resource | Details |
|---|---|
| Load balancer | jb-app-dev-alb, 3 public subnets |
| Target group | jb-app-dev-tg, HTTP port 8080 |
| Listener | HTTP port 80, forwards to the target group |

## 4. Health check settings in the code
| Setting | Value |
|---|---|
| Path | /health |
| Success code | 200 |
| Interval | 15 seconds |
| Timeout | 5 seconds |
| Healthy threshold | 2 |
| Unhealthy threshold | 3 |

## 5. Traffic flow
User -> ALB port 80 -> target group -> app port 8080

App servers are added in Step 08.

## 6. Module connections
| ALB input | Comes from |
|---|---|
| vpc_id | network module output |
| public_subnet_ids | network module output |
| alb_sg_id | security module output |
| app_port | root variable (8080) |

## 7. Replay method
I loaded the old versions of two files from Git history.
These temporary changes were not committed.

```bash
cd envs/dev
git show f048853:envs/dev/main.tf > main.tf
git show f048853:envs/dev/outputs.tf > outputs.tf
```

In this version, alb and the alb_dns_name output are on.
compute and the asg_name output are commented out.

## 8. Workflow
```bash
terraform init
terraform validate
terraform plan
terraform apply
terraform state list
curl -i "http://$(terraform output -raw alb_dns_name)"
```

## 9. Results
| Check | Result |
|---|---|
| apply | 3 added, 0 changed, 0 destroyed |
| Output | alb_dns_name shown |
| state list | 29 entries (27 resources + 2 data sources) |
| curl test | 503 Service Temporarily Unavailable |

## 10. Why 503 was expected
The listener forwards to the target group, but compute
was not deployed. The target group had no app servers
to receive the request.

## 11. Interview questions
**Why is the ALB in public subnets?**
It is internet-facing, so users can reach it. The app
servers are designed to run in private subnets.

**What is the difference between a listener and a
target group?**
The listener receives requests on a port. The target
group holds the backends that get those requests.

**Why use health checks?**
So the ALB can send traffic to healthy targets.

**What does a 503 from an ALB tell you here?**
There was no registered target for the request. I would
check the targets in the target group.

**What would you improve?**
Add an HTTPS listener with a certificate and redirect
HTTP to HTTPS.
