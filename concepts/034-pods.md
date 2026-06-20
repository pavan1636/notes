# CONCEPT 034 — What is a Pod?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
A Pod is the smallest deployable unit in Kubernetes. It wraps one
or more containers that share the same network and storage.
In practice, we run one container per pod.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a shipping container on a cargo ship:
  Container (Docker) = The box with your goods inside
  Pod (K8s) = The shipping cradle that holds the box
    It provides the mounting frame, shared power supply,
    and labelling that the ship (cluster) needs to manage it.
  You never put a box on the ship without a cradle.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. A Pod is ephemeral — it can be killed and replaced at any time
  2. Containers in the same pod share localhost (network) and volumes
  3. You never create pods directly — Deployments manage them

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  In TrackSphere, a backend pod contains:

  1. One container:
     Image: 123456789012.dkr.ecr.eu-west-1.amazonaws.com/tracksphere-backend
     Port: 5000

  2. Security Context:
     runAsNonRoot: true (container cannot run as root user)
     runAsUser: 1000 (runs as user ID 1000 = node)

  3. Environment Variables:
     DB_HOST, DB_NAME, DB_USER from values.yaml
     DB_PASSWORD from Kubernetes Secret (tracksphere-db-secret)

  4. Resource Limits:
     CPU: 100m request, 200m limit
     Memory: 128Mi request, 256Mi limit

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ┌────────────────────────────────────┐
  │  POD (tracksphere-backend-xyz)     │
  │                                    │
  │  ┌──────────────────────────────┐  │
  │  │  CONTAINER                   │  │
  │  │  Image: tracksphere-backend  │  │
  │  │  Port: 5000                  │  │
  │  │  User: 1000 (non-root)      │  │
  │  │  CPU: 100m-200m             │  │
  │  │  Memory: 128Mi-256Mi        │  │
  │  └──────────────────────────────┘  │
  │                                    │
  │  Env: DB_HOST, DB_NAME             │
  │  Secret: DB_PASSWORD               │
  └────────────────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: k8s/tracksphere-backend/templates/deployment.yaml
  Image source:  AWS ECR (eu-west-1)
  Security:      runAsNonRoot, runAsUser 1000
  Secret:        tracksphere-db-secret (DB_PASSWORD)
  Resources:     CPU 100m-200m, Memory 128Mi-256Mi

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"A Pod is the smallest deployable unit in Kubernetes. Our backend
pods run a single container with the TrackSphere API image from
ECR. Each pod runs as non-root user ID 1000 with resource limits
of 200m CPU and 256Mi memory. Sensitive values like DB_PASSWORD
come from Kubernetes Secrets, not hardcoded in the deployment.
Pods are ephemeral — they can be killed and replaced any time,
which is why we use Deployments to manage them."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Hardcoding secrets in pod spec (DB_PASSWORD: "mypassword")
✅ Use Kubernetes Secrets with secretKeyRef to inject sensitive
   values. Hardcoded secrets get committed to Git.

❌ Not setting resource limits
✅ A pod without limits can consume all node resources and
   crash every other pod on that node (OOM kill cascade).

❌ Creating pods directly instead of using Deployments
✅ Bare pods don't get restarted if they crash or a node fails.
   Deployments ensure the desired replica count is maintained.
