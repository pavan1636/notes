# CONCEPT 028 — What are Security Groups?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Security Groups are virtual firewalls that control inbound and outbound
network traffic for AWS resources. They define which ports, protocols,
and source IPs are allowed to connect.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a nightclub bouncer:
  Security Group = The bouncer at the door
  Ingress rules = "Who gets IN" (only people on the guest list)
  Egress rules = "Who can LEAVE" (everyone can leave freely)
  The bouncer checks the guest list (port + source) before
  letting anyone through the door.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Security Groups are STATEFUL — if traffic is allowed in, the response is auto-allowed out
  2. Default: ALL inbound blocked, ALL outbound allowed
  3. You can reference one SG from another (SG-to-SG rules)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  In TrackSphere we have 2 security groups:

  1. EKS Nodes SG (tracksphere-eks-nodes-sg):
     Ingress: Port 80 (HTTP) from 0.0.0.0/0
     Ingress: Port 443 (HTTPS) from 0.0.0.0/0
     Ingress: All traffic from itself (inter-node communication)
     Egress:  All traffic to 0.0.0.0/0

  2. RDS SG (tracksphere-rds-sg):
     Ingress: Port 5432 (PostgreSQL) from EKS Nodes SG ONLY
     Egress:  All traffic to 0.0.0.0/0

  Key point: The RDS SG references the EKS Nodes SG as its source.
  This means ONLY EKS worker nodes can talk to the database.
  No other resource — not even your laptop — can reach it.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Internet
     │
     │  Port 80, 443
     ▼
  ┌──────────────────────────┐
  │  EKS Nodes SG            │
  │  ✅ HTTP (80)            │
  │  ✅ HTTPS (443)          │
  │  ✅ Inter-node (self)    │
  │  ✅ All outbound         │
  └────────────┬─────────────┘
               │  Port 5432 ONLY
               ▼
  ┌──────────────────────────┐
  │  RDS SG                  │
  │  ✅ Port 5432 from EKS   │
  │  ❌ ALL other traffic    │
  └──────────────────────────┘
               │
          PostgreSQL DB
      (hidden from internet)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location:  tracksphere/terraform/modules/security_groups/main.tf
  EKS SG:         tracksphere-eks-nodes-sg
  RDS SG:         tracksphere-rds-sg
  VPC:            Referenced via module.vpc.vpc_id

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"I configured two security groups using Terraform. The EKS nodes
SG allows HTTP/HTTPS from the internet and inter-node communication.
The RDS SG restricts PostgreSQL traffic to port 5432 from the EKS
nodes SG only — using an SG-to-SG reference rather than IP ranges.
This ensures the database is completely hidden from the internet
and only accessible by our application pods."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Opening port 5432 to 0.0.0.0/0 (the entire internet)
✅ This exposes your database to the world. Always restrict
   database ports to specific security groups only.

❌ Using CIDR blocks instead of SG-to-SG references
✅ CIDR blocks are static and break when IPs change.
   SG references are dynamic and always stay correct.

❌ Forgetting inter-node self ingress
✅ Without it, Kubernetes nodes cannot communicate with each
   other, breaking cluster networking and pod scheduling.
