# Step 04: Network Module Region Configuration

Project: Advanced Terraform infrastructure on AWS
Region: ap-south-1 (Mumbai)
Setup verified again on: 29-11-2026

## 1. Objective
Review the network module and configure its Availability
Zones for the Mumbai region. This step creates nothing in AWS.

## 2. Key terms
| Term | Meaning |
|---|---|
| VPC | Private virtual network in AWS |
| Availability Zone (AZ) | Separate location within a region |
| CIDR block | IP address range |
| Public subnet | Has a route to an internet gateway |
| Private subnet | No direct route to an internet gateway |
| NAT gateway | Outbound connections for private subnets |
| Module | Reusable Terraform configuration |

## 3. Module files
| File | Purpose |
|---|---|
| main.tf | Resource definitions |
| variables.tf | Input values |
| outputs.tf | Values shared with the calling module |

## 4. Work done (original setup)
1. Reviewed the three module files.
2. Found that resource name tags use name_prefix.
3. Changed the AZ defaults to ap-south-1a, 1b and 1c.
4. Checked the change (1 file, 1 line replaced).
5. Committed and pushed the change.

Code change commit: c6870a2

| Setting | Old | New |
|---|---|---|
| azs | us-east-1a/b/c | ap-south-1a/b/c |

## 5. Network design
| Item | Value |
|---|---|
| VPC CIDR | 10.0.0.0/16 |
| Public subnets | 10.0.0.0/24, 10.0.1.0/24, 10.0.2.0/24 |
| Private subnets | 10.0.10.0/24, 10.0.11.0/24, 10.0.12.0/24 |
| NAT gateway | 1 (in the first public subnet) |

## 6. Resources the module defines
10 resource blocks. With count, they make 18 resources.

| Resource | Number |
|---|---|
| VPC | 1 |
| Internet gateway | 1 |
| Public subnets | 3 |
| Private subnets | 3 |
| Elastic IP | 1 |
| NAT gateway | 1 |
| Route tables | 2 |
| Route table associations | 6 |
| Total | 18 |

## 7. Module outputs
- vpc_id
- public_subnet_ids
- private_subnet_ids

Other modules use these values as inputs.

## 8. Verification commands
These commands only read.

```bash
ls modules/network
cat modules/network/variables.tf
grep -n 'name_prefix' modules/network/main.tf
grep -n '^resource' modules/network/main.tf
cat modules/network/outputs.tf
git --no-pager show --stat --patch c6870a2
git status
```

| Check | Result on 29-11-2026 |
|---|---|
| Module files | All 3 present |
| AZs | ap-south-1a, 1b, 1c |
| Name tags using name_prefix | 8 |
| Resource blocks | 10 |
| Outputs | 3 |
| AZ change commit | 1 file, 1 insertion, 1 deletion |
| Git status before adding notes | Clean |

## 9. Interview questions
**What does count do?**
It creates several instances from one block. I use
count.index to pick the AZ and CIDR for each subnet.

**Why use a name_prefix variable?**
I can reuse the module with different names. With
jb-app-dev, the VPC name tag is jb-app-dev-vpc.

**Why only one NAT gateway?**
To reduce cost in a practice setup. If its AZ fails,
private subnets can lose outbound internet access. For
production I would plan for an AZ failure.

**How do modules share values?**
A module exposes outputs, and the root module passes
them to other modules as inputs.
