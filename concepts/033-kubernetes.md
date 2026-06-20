# CONCEPT 033 — What is Kubernetes?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Kubernetes (K8s) is a container orchestration platform. It manages
the deployment, scaling, and self-healing of containerized applications
across a cluster of machines — doing at scale what Docker Compose
does on a single laptop.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a fleet of delivery trucks:
  Docker Compose = You manage 3 trucks in a single parking lot.
    If one breaks down, you manually fix it.
  Kubernetes = You manage 100 trucks across 5 cities.
    A central dispatcher automatically reroutes deliveries if
    a truck breaks, sends a replacement, and scales up the fleet
    during peak holiday demand.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. K8s is DECLARATIVE — you describe "I want 2 replicas" and K8s ensures it
  2. K8s is SELF-HEALING — if a pod crashes, K8s automatically restarts it
  3. Docker Compose is for LOCAL dev. Kubernetes is for PRODUCTION at scale.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  The Kubernetes architecture has two layers:

  1. Control Plane (managed by AWS in EKS):
     API Server   → Receives kubectl commands
     Scheduler    → Decides which node runs which pod
     etcd         → Stores all cluster state

  2. Worker Nodes (your EC2 instances):
     kubelet      → Agent that manages pods on each node
     Pods         → Your actual running containers

  You deploy apps by applying YAML manifests:
    kubectl apply -f deployment.yaml
  K8s reads the desired state and makes reality match.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ┌──────────────────────────────────────┐
  │  EKS CLUSTER (tracksphere-eks)       │
  │                                      │
  │  CONTROL PLANE (AWS Managed)         │
  │  ├── API Server                      │
  │  ├── Scheduler                       │
  │  └── etcd                            │
  │                                      │
  │  WORKER NODE 1        WORKER NODE 2  │
  │  ┌──────────────┐  ┌──────────────┐  │
  │  │ Backend Pod  │  │ Backend Pod  │  │
  │  │ Frontend Pod │  │ Frontend Pod │  │
  │  └──────────────┘  └──────────────┘  │
  └──────────────────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Cluster:     tracksphere-eks (managed by Terraform)
  Nodes:       t3.small EC2 instances (2 desired, scales 1-3)
  Helm charts: k8s/tracksphere-backend/, k8s/tracksphere-frontend/
  Deployed via: ArgoCD (GitOps) from GitHub repo

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"Kubernetes is a container orchestration platform that manages
deployment, scaling, and self-healing of containerized apps.
In TrackSphere, we run our backend and frontend on EKS with
t3.small nodes. Docker Compose handled our local 3-container
setup, but Kubernetes handles production concerns like rolling
updates, replica scaling, health monitoring, and automatic
restart of crashed containers."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Using Docker Compose in production
✅ Compose runs on a single machine with no self-healing.
   Kubernetes handles multi-node, auto-scaling, zero-downtime.

❌ Not setting resource limits on pods
✅ Without limits, a single pod can consume all node memory
   and crash every other pod (noisy neighbour problem).

❌ Running containers as root inside pods
✅ Use securityContext: runAsNonRoot: true to prevent
   container-escape attacks from gaining host access.
