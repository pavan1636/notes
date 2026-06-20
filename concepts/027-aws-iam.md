# CONCEPT 027 — What is IAM?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IAM (Identity and Access Management) controls WHO can do WHAT
in your AWS account. It creates roles and policies that give
services the exact permissions they need — nothing more.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a hotel key card system:
  IAM Role = A key card with specific room access
  IAM Policy = The rules programmed into the card
    (Room 401 = yes, Pool = yes, Kitchen = no)
  Trust Policy = WHO is allowed to pick up the card
    (Only front desk staff, not random guests)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Roles define IDENTITY — a role says "I am the EKS cluster"
  2. Policies define PERMISSIONS — a policy says "I can manage EC2 instances"
  3. Trust policies define WHO CAN ASSUME the role (which AWS service)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  In TrackSphere we create two roles:

  1. EKS Cluster Role (tracksphere-eks-cluster-role):
     Trust: eks.amazonaws.com (EKS service can assume this role)
     Policy: AmazonEKSClusterPolicy (manage the control plane)

  2. EKS Nodes Role (tracksphere-eks-nodes-role):
     Trust: ec2.amazonaws.com (EC2 instances can assume this role)
     Policies:
       AmazonEKSWorkerNodePolicy   → Connect nodes to the cluster
       AmazonEKS_CNI_Policy        → Assign IPs to pods inside VPC
       AmazonEC2ContainerRegistryReadOnly → Pull Docker images from ECR

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  EKS Cluster Role                    EKS Nodes Role
  ┌──────────────────┐                ┌──────────────────┐
  │ Trust:           │                │ Trust:           │
  │  eks.amazonaws   │                │  ec2.amazonaws   │
  │                  │                │                  │
  │ Policy:          │                │ Policies:        │
  │  EKSClusterPolicy│                │  WorkerNodePolicy│
  └──────────────────┘                │  CNI_Policy      │
         │                            │  ECR ReadOnly    │
         ▼                            └──────────────────┘
  EKS Control Plane                          │
  (API Server, Scheduler)                    ▼
                                      EC2 Worker Nodes
                                      (run your pods)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location:  tracksphere/terraform/modules/iam/main.tf
  Cluster role:   tracksphere-eks-cluster-role
  Nodes role:     tracksphere-eks-nodes-role
  4 policy attachments total

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"I created least-privilege IAM roles for EKS using Terraform.
The cluster role trusts eks.amazonaws.com and has EKSClusterPolicy.
The node role trusts ec2.amazonaws.com with WorkerNodePolicy,
CNI_Policy for pod networking, and ECR ReadOnly so nodes can
pull container images. This follows the principle of least
privilege — each service gets only the permissions it needs."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Giving roles AdministratorAccess policy
✅ This is wildcard access to everything. Always use the
   minimum required policies (principle of least privilege).

❌ Forgetting the trust policy (assume_role_policy)
✅ Without a trust policy, no service can assume the role,
   and EKS will fail to start with access denied errors.

❌ Missing the ECR ReadOnly policy on node roles
✅ Without it, worker nodes cannot pull Docker images from ECR,
   and all pod deployments will fail with ImagePullBackOff.
