# Step 06: Security Module (IAM and Security Groups)

Project: Advanced Terraform infrastructure on AWS
Region: ap-south-1 (Mumbai)
Practical replay on: 29-11-2026

## 1. Objective
Add an IAM role for the app servers and security groups
for the load balancer and the app.

## 2. Key terms
| Term | Meaning |
|---|---|
| IAM role | AWS identity that gives temporary credentials |
| IAM policy | List of allowed or denied actions |
| Instance profile | Passes an IAM role to an EC2 instance |
| Least privilege | Give only the access that is needed |
| Security group | Stateful virtual firewall |
| Ingress | Incoming traffic |
| Egress | Outgoing traffic |
| ARN | Unique name of an AWS resource |
| Data source | Reads or builds data for Terraform to use |

## 3. Resources added (6)
| Resource | Name |
|---|---|
| IAM role | jb-app-dev-ec2-role |
| IAM policy | jb-app-dev-ec2-least-priv |
| Policy attachment | Connects the policy to the role |
| Instance profile | jb-app-dev-ec2-profile |
| Security group | jb-app-dev-alb-sg |
| Security group | jb-app-dev-app-sg |

## 4. Policy permissions
| Permission | Scope |
|---|---|
| Session Manager messaging | All resources (*) |
| Write CloudWatch log streams and events | Log groups under /jb-app-dev/ |
| Read secret value | Only the one app secret |

The role can be assumed by the EC2 service.
No access keys are written in the module.

## 5. Security group rules
| Group | Inbound | Source |
|---|---|---|
| jb-app-dev-alb-sg | TCP 80 and 443 | 0.0.0.0/0 |
| jb-app-dev-app-sg | TCP 8080 | ALB security group only |

Both groups allow all outbound traffic.
Port 443 is open in the group, but HTTPS is not set up.
The ALB module has only an HTTP listener on port 80.

## 6. Secret handling
- Secret name in Secrets Manager: jb/dev/app-secret
- The code receives only the secret ARN, not its value
- The ARN is in terraform.tfvars, which Git ignores

## 7. Replay method
I loaded the old versions of two files from Git history.
These temporary changes were not committed.

```bash
cd envs/dev
git show 951ea42:envs/dev/main.tf > main.tf
git show 951ea42:envs/dev/outputs.tf > outputs.tf
```

In this version, network and security are on.
alb, compute and the outputs are commented out.

## 8. Workflow
```bash
terraform init
terraform validate
terraform plan
terraform apply
terraform state list
```

## 9. Results
| Check | Result |
|---|---|
| apply | 24 added (18 network + 6 security) |
| state list | 26 entries (24 resources + 2 data sources) |
| Secret ARN check | MATCH |
| IAM role | Policy attached |
| ALB security group | 80 and 443 from 0.0.0.0/0 |
| App security group | Only 8080, from the ALB group |

The 18 network resources were created again because
they were destroyed after Step 05.

## 10. Problem faced earlier
| Problem | Fix |
|---|---|
| A temporary secret ARN value was used while security was off | Put the real ARN in terraform.tfvars before applying security |

## 11. Interview questions
**Why use an IAM role instead of access keys on EC2?**
A role gives temporary credentials that AWS rotates, so
no long-term keys need to be stored on the server.

**How did you apply least privilege?**
Log access is limited to this project's log path and
secret access to one secret. The Session Manager
messaging statement uses all resources (*).

**How is the app port protected?**
Port 8080 accepts traffic only from the ALB security
group. There is no inbound rule from the internet.

**What does stateful mean for a security group?**
Reply traffic for an allowed connection is allowed
automatically.

**What would you improve?**
Add HTTPS with a certificate and a listener on 443, and
limit outbound traffic to what the app needs.
