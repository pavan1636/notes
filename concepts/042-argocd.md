# CONCEPT 042 — What is ArgoCD?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ArgoCD is a GitOps continuous delivery tool for Kubernetes. It watches
a Git repository and automatically syncs the cluster state to match
what's defined in the repo. If someone changes something manually
in the cluster, ArgoCD reverts it back.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a thermostat:
  ArgoCD = A smart thermostat for your cluster
  Git Repo = You set the desired temperature (21°C)
  Cluster = The actual room temperature
  ArgoCD constantly checks: "Is the room 21°C?"
    If someone opens a window (manual change), ArgoCD
    automatically adjusts to bring it back to 21°C.
  selfHeal = The auto-adjust feature
  prune = Remove furniture that's not in the blueprint

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. GitOps = Git is the single source of truth for cluster state
  2. selfHeal: true = ArgoCD reverts any manual changes to match Git
  3. prune: true = ArgoCD deletes resources removed from Git

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Our ArgoCD config: argocd/application.yaml

  Two Application resources:

  1. tracksphere-backend:
     source:
       repoURL: github.com/pavan1636/tracksphere.git
       path: k8s/tracksphere-backend
     destination:
       server: https://kubernetes.default.svc
       namespace: default
     syncPolicy:
       automated:
         prune: true      ← Delete removed resources
         selfHeal: true   ← Revert manual changes
       syncOptions:
         - CreateNamespace=true

  2. tracksphere-frontend:
     Same config, path: k8s/tracksphere-frontend

  Flow:
    1. Developer pushes new Helm values to GitHub
    2. ArgoCD detects the change (polls or webhook)
    3. ArgoCD compares Git state vs cluster state
    4. ArgoCD applies the diff (new image tag, new replicas, etc.)
    5. Cluster converges to desired state automatically

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  GitHub Repo (Source of Truth)
  ┌─────────────────────────────┐
  │  k8s/tracksphere-backend/   │
  │  k8s/tracksphere-frontend/  │
  └──────────────┬──────────────┘
                 │ watches
                 ▼
  ┌──────────────────────────────┐
  │  ArgoCD                      │
  │                              │
  │  "Is Git = Cluster?"         │
  │  ├── YES → ✅ In Sync       │
  │  └── NO  → 🔄 Auto-Sync    │
  │                              │
  │  selfHeal: revert manual     │
  │  prune: delete removed       │
  └──────────────┬───────────────┘
                 │ applies
                 ▼
  ┌──────────────────────────────┐
  │  EKS Cluster                 │
  │  Backend Pods + Frontend Pods│
  └──────────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location:  tracksphere/argocd/application.yaml
  Applications:   tracksphere-backend, tracksphere-frontend
  Repo:           github.com/pavan1636/tracksphere.git
  Paths:          k8s/tracksphere-backend, k8s/tracksphere-frontend
  Sync:           Automated, prune, selfHeal, CreateNamespace

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"ArgoCD implements GitOps — Git is the single source of truth for
cluster state. We defined two Application resources pointing to our
Helm charts in GitHub. ArgoCD watches the repo and auto-syncs any
changes to EKS. With selfHeal enabled, any manual kubectl changes
are automatically reverted. With prune enabled, resources deleted
from Git are removed from the cluster. This eliminates config drift
and makes deployments auditable through Git history."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Making manual kubectl changes with selfHeal enabled
✅ ArgoCD will immediately revert your manual changes.
   All changes must go through Git for GitOps to work.

❌ Disabling prune (leaving orphaned resources)
✅ Without prune, deleting a resource from Git leaves it
   running in the cluster forever — wasting resources.

❌ Pointing ArgoCD at the wrong chart path
✅ If the path in application.yaml doesn't match the actual
   Helm chart directory, ArgoCD finds nothing to sync.
