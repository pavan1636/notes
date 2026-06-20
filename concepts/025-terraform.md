# CONCEPT 025 — What is Terraform?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Terraform is an Infrastructure as Code (IaC) tool by HashiCorp.
It lets you define, provision, and manage cloud infrastructure using
code files (.tf) instead of clicking through a web console.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of building a house:
  Manual (Console) = You walk around shouting verbal orders —
    "build a wall here, add a door there." If something breaks,
    you rely on memory to rebuild it identically.
  IaC (Terraform) = You hand every worker the same architectural
    blueprint. Any contractor anywhere can read the blueprint
    and build the exact same house, every time.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Terraform is DECLARATIVE — you describe the desired state, not the steps
  2. terraform plan shows what will change BEFORE any resources are touched
  3. All .tf files live in Git — full audit trail of every infra change

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Provider declaration (providers.tf):
     Tells Terraform which cloud to target
       provider "aws" {
         region = var.aws_region    # eu-west-1
       }

  2. Modular structure (main.tf):
     Each AWS service is a reusable module
       module "vpc" { source = "./modules/vpc" }
       module "iam" { source = "./modules/iam" }
       module "eks" { source = "./modules/eks" ... }

  3. Variables (variables.tf):
     Parameterize values like project_name, db_password (sensitive = true)

  4. Workflow commands:
     terraform init    → Downloads hashicorp/aws ~> 5.0 provider
     terraform plan    → Dry-run: shows "7 resources to add"
     terraform apply   → Provisions real AWS resources
     terraform destroy → Tears everything down cleanly

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Developer Workstation              AWS Cloud (eu-west-1)
  ┌──────────────────┐         ┌──────────────────────────┐
  │  providers.tf    │         │  VPC ── Subnets ── IGW   │
  │  variables.tf    │  apply  │  IAM Roles & Policies    │
  │  main.tf ────────┼────────>│  Security Groups         │
  │  modules/        │         │  EKS Cluster + Nodes     │
  │    vpc/          │ destroy │  RDS PostgreSQL           │
  │    iam/          │<────────│  S3 Bucket               │
  │    eks/ rds/ ... │         │  CloudFront CDN          │
  └──────────────────┘         └──────────────────────────┘
       .tf files              terraform.tfstate (tracks reality)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location:  tracksphere/terraform/
  Provider:       hashicorp/aws ~> 5.0, region eu-west-1
  Modules:        vpc, iam, security_groups, eks, rds, s3, cloudfront
  Variables:      project_name (tracksphere), environment (production),
                  db_password (sensitive)
  State file:     terraform.tfstate (gitignored)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"In TrackSphere.fit, I used Terraform to codify our entire AWS
infrastructure across seven modules — VPC, IAM, Security Groups,
EKS, RDS, S3, and CloudFront. Every resource is defined declaratively
in .tf files stored in Git. I configured the AWS provider pinned to
version 5.x targeting eu-west-1, parameterized sensitive values like
database passwords, and used terraform plan before every apply to
preview changes safely."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Committing terraform.tfstate to Git
✅ The state file contains sensitive data like passwords in plaintext.
   Store it in an S3 remote backend, never in version control.

❌ Hardcoding values like region or passwords directly in .tf files
✅ Use variables (variables.tf) with sensitive = true for secrets.
   This makes configs reusable and secure.

❌ Skipping terraform plan and running apply directly
✅ This can accidentally destroy or replace critical resources
   like databases. Always review the plan first.
