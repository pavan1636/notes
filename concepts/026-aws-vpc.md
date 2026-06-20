# CONCEPT 026 — What is a VPC?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
A VPC (Virtual Private Cloud) is your own isolated private network
inside AWS. It is the foundation that all other services (EKS, RDS,
etc.) are deployed into. Nothing in AWS works without a VPC.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a gated housing estate:
  VPC = The entire estate, with walls around it
  Subnets = Individual plots of land within the estate
  Internet Gateway = The front gate connecting to the public road
  Route Table = The GPS directions telling traffic how to get
    from any plot to the gate and back

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. A VPC has a CIDR block (IP range) — ours is 10.0.0.0/16 (65,536 IPs)
  2. Subnets split the VPC into smaller segments across availability zones
  3. An Internet Gateway is required for any resource to reach the internet

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. VPC created with CIDR 10.0.0.0/16

  2. Two public subnets in different availability zones:
     Subnet 1: 10.0.1.0/24 in eu-west-1a (256 IPs)
     Subnet 2: 10.0.2.0/24 in eu-west-1b (256 IPs)
     Both have map_public_ip_on_launch = true

  3. Internet Gateway attached to the VPC

  4. Route Table with default route: 0.0.0.0/0 → Internet Gateway

  5. Subnets tagged for Kubernetes:
     kubernetes.io/cluster/tracksphere-eks = "shared"
     kubernetes.io/role/elb = "1"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ┌─────────────────────────────────────────────────┐
  │  VPC: 10.0.0.0/16 (tracksphere-vpc)             │
  │                                                  │
  │  ┌─────────────────┐  ┌─────────────────┐       │
  │  │ Public Subnet 1 │  │ Public Subnet 2 │       │
  │  │ 10.0.1.0/24     │  │ 10.0.2.0/24     │       │
  │  │ eu-west-1a      │  │ eu-west-1b      │       │
  │  │ (EKS Nodes)     │  │ (EKS Nodes)     │       │
  │  └────────┬────────┘  └────────┬────────┘       │
  │           │                    │                  │
  │           └────────┬───────────┘                  │
  │                    │                              │
  │             Route Table                           │
  │          0.0.0.0/0 → IGW                          │
  │                    │                              │
  │           Internet Gateway                        │
  └────────────────────┼──────────────────────────────┘
                       │
                   Internet

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location:  tracksphere/terraform/modules/vpc/main.tf
  VPC CIDR:       10.0.0.0/16
  Subnets:        10.0.1.0/24 (eu-west-1a), 10.0.2.0/24 (eu-west-1b)
  Resources:      aws_vpc, aws_internet_gateway, aws_subnet,
                  aws_route_table, aws_route_table_association

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"I provisioned a custom VPC with a /16 CIDR block and created two
public subnets across eu-west-1a and eu-west-1b for high availability.
I attached an Internet Gateway with a route table routing 0.0.0.0/0
to the IGW. All subnets are tagged with Kubernetes discovery labels
so that EKS and its load balancers can auto-discover available
network segments."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Putting all resources in a single availability zone
✅ If that AZ goes down, your entire application goes down.
   Always use at least 2 AZs for high availability.

❌ Forgetting the Internet Gateway
✅ Without it, nothing inside the VPC can reach the internet
   — no package installs, no Docker pulls, no user traffic.

❌ Missing Kubernetes tags on subnets
✅ EKS requires kubernetes.io/cluster/<name> tags to discover
   subnets for placing nodes and provisioning load balancers.
