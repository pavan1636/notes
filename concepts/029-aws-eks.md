# CONCEPT 029 — What is EKS?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
EKS (Elastic Kubernetes Service) is AWS's managed Kubernetes service.
AWS runs the control plane (API server, scheduler, etcd) for you.
You only manage the worker nodes that run your application containers.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a managed office building:
  EKS Control Plane = The building management company
    (they handle electricity, plumbing, security systems)
  Worker Nodes = The office floors you rent
    (you furnish them and run your business inside)
  You don't need to manage the building infrastructure —
  just focus on running your applications on the floors.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. AWS manages the control plane — you manage worker nodes
  2. Worker nodes are just EC2 instances running Kubernetes agent (kubelet)
  3. Managed Node Groups handle scaling, updates, and replacement automatically

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  In TrackSphere we provision:

  1. EKS Cluster (tracksphere-eks):
     Cluster role: tracksphere-eks-cluster-role
     VPC config: Deployed across both public subnets
     Endpoint: Public access enabled (kubectl from laptop)

  2. Managed Node Group (tracksphere-node-group):
     Node role: tracksphere-eks-nodes-role
     Instance type: t3.small (2 vCPUs, 2 GiB memory)
     Scaling: min=1, desired=2, max=3

     Why t3.small instead of t3.micro?
     t3.micro has only 1 GiB RAM. Kubernetes system pods alone
     need ~500MB, leaving almost nothing for our app.
     This causes Out Of Memory (OOM) crashes.
     t3.small costs only ~$0.02/hour (5 cents for a 2-hour demo).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ┌──────────────────────────────────────────┐
  │  AWS EKS CLUSTER (tracksphere-eks)       │
  │                                          │
  │  CONTROL PLANE (managed by AWS)          │
  │  ├── API Server                          │
  │  ├── Scheduler                           │
  │  └── etcd (cluster state)                │
  │                                          │
  │  WORKER NODES (managed by you)           │
  │  ┌──────────┐  ┌──────────┐              │
  │  │ t3.small │  │ t3.small │              │
  │  │ Node 1   │  │ Node 2   │              │
  │  │ eu-west  │  │ eu-west  │              │
  │  │   -1a    │  │   -1b    │              │
  │  └──────────┘  └──────────┘              │
  └──────────────────────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location:   tracksphere/terraform/modules/eks/main.tf
  Cluster name:    tracksphere-eks
  Instance type:   t3.small
  Node scaling:    min 1, desired 2, max 3
  Public endpoint: Yes (for kubectl access)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"I provisioned an EKS cluster using Terraform with a managed node
group of t3.small instances scaling between 1 and 3 nodes. I chose
t3.small over t3.micro because Kubernetes system pods need ~500MB
of RAM, and t3.micro's 1 GiB was causing OOM kills. The cluster is
deployed across two availability zones for high availability, with
the public API endpoint enabled for kubectl access."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Using t3.micro instances for EKS worker nodes
✅ 1 GiB RAM is not enough. System pods + your app = OOM crashes.
   Minimum recommended is t3.small (2 GiB).

❌ Setting desired nodes to 0 and forgetting
✅ No nodes = no pods running = application completely down.
   Always keep at least 1 desired node.

❌ Disabling public endpoint without a VPN
✅ If public access is off and you have no VPN, you cannot
   run kubectl to manage your cluster at all.
