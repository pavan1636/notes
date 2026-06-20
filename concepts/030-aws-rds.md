# CONCEPT 030 — What is RDS?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
RDS (Relational Database Service) is AWS's managed database service.
AWS handles backups, patching, scaling, and replication for you.
You just connect to it and run SQL queries.
In our project: PostgreSQL 15.4

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of renting vs owning a house:
  Self-managed DB = You own the house. You fix the plumbing,
    mow the lawn, replace the roof, and handle the alarm system.
  RDS = You rent a fully-managed apartment. The landlord handles
    plumbing (backups), the lawn (patching), the roof (scaling),
    and the alarm (monitoring). You just live in it.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. RDS is NOT inside the EKS cluster — it lives in the VPC as a separate service
  2. publicly_accessible = false hides it from the internet completely
  3. Only the EKS nodes security group can reach port 5432

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  In TrackSphere we provision:

  1. DB Subnet Group:
     Groups subnets 10.0.1.0/24 and 10.0.2.0/24 so RDS knows
     which availability zones to use

  2. RDS Instance (tracksphere-db):
     Engine:            PostgreSQL 15.4
     Instance class:    db.t3.micro (Free Tier eligible)
     Storage:           20 GB (autoscale up to 100 GB)
     Public access:     false (hidden from internet)
     Security group:    tracksphere-rds-sg (port 5432 from EKS only)
     skip_final_snapshot: true (allows clean terraform destroy)

  3. Connection:
     Backend pods connect using the RDS endpoint hostname
     stored in values.yaml as env.dbHost

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ┌──────────────────────────────────────────┐
  │  VPC (10.0.0.0/16)                       │
  │                                          │
  │  EKS Nodes                               │
  │  ┌──────────┐  ┌──────────┐              │
  │  │ Backend  │  │ Backend  │              │
  │  │ Pod 1    │  │ Pod 2    │              │
  │  └────┬─────┘  └────┬─────┘              │
  │       │              │                    │
  │       └──────┬───────┘                    │
  │              │ Port 5432 (SG-to-SG)       │
  │              ▼                            │
  │  ┌──────────────────────┐                 │
  │  │  RDS PostgreSQL      │                 │
  │  │  tracksphere-db      │                 │
  │  │  db.t3.micro         │                 │
  │  │  publicly_accessible │                 │
  │  │  = false             │                 │
  │  └──────────────────────┘                 │
  └──────────────────────────────────────────┘
  ❌ Internet CANNOT reach the database

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location:    tracksphere/terraform/modules/rds/main.tf
  Instance ID:      tracksphere-db
  Engine:           PostgreSQL 15.4
  Instance class:   db.t3.micro (Free Tier)
  Storage:          20 GB, autoscale to 100 GB
  Password:         var.db_password (sensitive = true, prompted on apply)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"I provisioned an RDS PostgreSQL 15.4 instance using Terraform with
db.t3.micro for Free Tier eligibility. The database is NOT publicly
accessible — it sits inside the VPC and only accepts connections on
port 5432 from the EKS nodes security group. The password is managed
as a sensitive Terraform variable, prompted at apply time so it
never gets committed to Git."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Setting publicly_accessible = true
✅ This exposes your database to the entire internet.
   Always keep it false and connect only via internal VPC traffic.

❌ Hardcoding the database password in Terraform files
✅ Use sensitive variables that are prompted at apply time
   or injected via environment variables. Never commit passwords.

❌ Forgetting skip_final_snapshot = true for dev/demo environments
✅ Without this, terraform destroy will fail because AWS requires
   a final snapshot name. For production, keep snapshots ON.
