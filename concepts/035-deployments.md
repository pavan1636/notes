# CONCEPT 035 — What is a Deployment?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
A Deployment is a Kubernetes controller that manages a set of identical
pods. It ensures the desired number of replicas are always running
and handles rolling updates when you push new versions.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a restaurant manager:
  Deployment = The manager who ensures 2 waiters are always on shift
  Pod = Each individual waiter
  If a waiter calls in sick (pod crashes), the manager immediately
  calls in a replacement. If the restaurant gets busy, the manager
  can scale up to 3 waiters. If you update the uniform (new image),
  the manager swaps one waiter at a time (rolling update).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Deployments manage pods — you never create pods directly
  2. replicas: 2 means K8s ensures exactly 2 pods are always running
  3. Rolling updates replace pods one-by-one with zero downtime

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Our deployment.yaml template uses Helm values:

  spec:
    replicas: {{ .Values.replicaCount }}          ← 2 pods
    containers:
      - image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
        ports:
          - containerPort: 5000
        securityContext:
          runAsNonRoot: true
          runAsUser: 1000
        env:
          - name: DB_PASSWORD
            valueFrom:
              secretKeyRef:
                name: tracksphere-db-secret
                key: password
        resources:
          {{- toYaml .Values.resources | nindent 12 }}

  The toYaml helper renders values.yaml resource limits:
    limits:   cpu 200m, memory 256Mi
    requests: cpu 100m, memory 128Mi

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Deployment: tracksphere-backend
  replicas: 2
  ┌─────────────────────────────────────┐
  │                                     │
  │  ┌──────────────┐ ┌──────────────┐  │
  │  │   Pod 1      │ │   Pod 2      │  │
  │  │   Backend    │ │   Backend    │  │
  │  │   :5000      │ │   :5000      │  │
  │  │   User 1000  │ │   User 1000  │  │
  │  └──────────────┘ └──────────────┘  │
  │                                     │
  │  If Pod 1 crashes:                  │
  │  K8s auto-creates Pod 1 (new)       │
  └─────────────────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: k8s/tracksphere-backend/templates/deployment.yaml
  Values file:   k8s/tracksphere-backend/values.yaml
  Replicas:      2 (from values.yaml)
  Image:         ECR repo, tagged with git SHA
  Security:      runAsNonRoot, runAsUser 1000
  Resources:     CPU 100m-200m, Memory 128Mi-256Mi

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"A Deployment declares the desired state for our pods — how many
replicas, what image, resource limits, and security context. In
TrackSphere, we use a Helm-templated deployment with 2 replicas
of the backend container running as non-root user 1000. Database
passwords are injected from Kubernetes Secrets, and resource limits
are templated using toYaml from values.yaml. When we push a new
image tag, K8s performs a rolling update with zero downtime."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Using "latest" as the image tag
✅ K8s cannot detect changes if the tag never changes.
   Always use specific tags (git SHA or semver) for rollbacks.

❌ Forgetting resource requests (only setting limits)
✅ Without requests, the scheduler cannot make smart placement
   decisions. Always set both requests AND limits.

❌ Putting env values directly in deployment instead of values.yaml
✅ This defeats Helm's purpose. Values should be configurable
   per environment — dev/staging/prod use different settings.
