# Step 02: Source Code Setup and Git Repository

Project: Advanced Terraform infrastructure on AWS
Setup verified again on: 29-11-2026

## 1. Objective
Create my own Git repository for the Terraform project and
publish the code to GitHub.

## 2. Work done (original setup)
1. Opened VS Code connected to Ubuntu (WSL).
2. Cloned the reference source code into a separate folder.
3. Created my project folder and initialized Git.
4. Copied only the required modules, the dev environment
   and the .gitignore file.
5. Made the initial commit.
6. Created a public GitHub repository and pushed the code.

## 3. Original setup commands (history only)
Do not run these again in the existing project folder.
`<reference-code-folder>` is a placeholder.

```bash
mkdir ~/projects/aws-terraform-multi-env-infra
cd ~/projects/aws-terraform-multi-env-infra
git init -b main

SRC=<reference-code-folder>
mkdir -p modules envs
cp -r $SRC/modules/{backend-bootstrap,network,security,alb,compute} modules/
cp -r $SRC/envs/dev envs/
rm -rf envs/dev/.terraform
cp $SRC/.gitignore .

git status
git add .
git commit -m "Add initial Terraform project structure"
git remote add origin https://github.com/Jhansi-112/aws-terraform-multi-env-infra.git
git push -u origin main
```

## 4. Repository structure
| Path | Purpose |
|---|---|
| modules/backend-bootstrap | Creates the remote state resources |
| modules/network | VPC, subnets, gateways, route tables |
| modules/security | IAM role and security groups |
| modules/alb | Application Load Balancer |
| modules/compute | Launch template and Auto Scaling Group |
| envs/dev | Root module for the dev environment |
| envs/import-demo | Added later for the import demo |
| docs | Project notes |

## 5. Verification commands
These commands only read.

```bash
ls modules
ls envs
git --no-pager show --stat 23c47ce
git remote -v
cat .gitignore
git ls-files | grep -E '\.terraform/|tfstate|tfvars'
git status
```

| Check | Result on 29-11-2026 |
|---|---|
| Modules | All 5 present |
| Environment folders | dev and import-demo |
| Initial commit 23c47ce | 20 files |
| Remote origin | My GitHub repository |
| Tracked state or tfvars files | None found |
| Branch | main, up to date, working tree clean |

The grep command gives no output when nothing matches.

## 6. Git terms
| Term | Meaning |
|---|---|
| Repository | Project files and their Git history |
| Commit | A saved snapshot of changes |
| Branch | A separate line of work |
| Remote (origin) | The linked repository, here on GitHub |
| Push | Send local commits to the remote |
| .gitignore | Rules for untracked files Git should ignore |

## 7. Security practices
- .gitignore excludes state files and tfvars files
- .gitignore does not remove files that Git already tracks
- Check git status before each commit
- The .terraform folder is not committed
- The .terraform.lock.hcl file is different: it records
  provider versions and should be committed

## 8. Interview questions
**Why should state files not be committed to Git?**
State can contain sensitive data. I keep environment state
in a remote S3 backend with restricted access.

**What is a Terraform module?**
A reusable group of Terraform configuration files.

**Why use a separate folder for each environment?**
Each environment can have its own configuration and its own
backend state key. This project deploys the dev environment.

**Did you write all the code from the beginning?**
I started from reference code, built my own repository, and
made changes and fixes for my AWS setup.
