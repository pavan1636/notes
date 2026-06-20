# CONCEPT 038 — What is Helm?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Helm is the package manager for Kubernetes. It bundles related YAML
manifests into reusable, versioned "charts" with configurable values,
enabling templated deployments, upgrades, and rollbacks.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of IKEA flat-pack furniture:
  Raw YAML = Raw timber planks. You cut and measure everything
    yourself. Change one measurement, re-cut every piece.
  Helm Chart = IKEA flat-pack kit. Pre-designed blueprints
    (templates) with a config sheet (values.yaml). Want a wider
    shelf? Change one value — the blueprint adjusts automatically.
  helm install = Assembly. helm upgrade = swap shelves.
  helm rollback = put the old shelf back.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. values.yaml centralises ALL configurable parameters
  2. Templates use {{ .Values.x }} to inject values at deploy time
  3. helm rollback reverts to a previous release in seconds

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Our chart structure at k8s/tracksphere-backend/:

    tracksphere-backend/
    ├── Chart.yaml           ← Chart metadata
    ├── values.yaml          ← Default configuration
    └── templates/
        ├── deployment.yaml  ← Templated Deployment
        └── service.yaml     ← Templated Service

  Chart.yaml — chart identity:
    apiVersion: v2
    name: tracksphere-backend
    version: 1.0.0

  values.yaml — configurable knobs:
    replicaCount: 2
    image:
      repository: "123456789012.dkr.ecr.eu-west-1.amazonaws.com/tracksphere-backend"
      tag: "latest"
    service:
      type: "ClusterIP"
      port: 5000
    resources:
      limits:   cpu: "200m", memory: "256Mi"
      requests: cpu: "100m", memory: "128Mi"

  Templates use Go templating:
    {{ .Values.replicaCount }} injects 2
    {{ .Values.image.repository }} injects the ECR URL
    {{- toYaml .Values.resources | nindent 12 }} renders resource limits

  Commands:
    helm install backend ./k8s/tracksphere-backend     ← Deploy
    helm upgrade backend ./k8s/tracksphere-backend     ← Update
    helm rollback backend 1                            ← Revert
    helm list                                          ← Show releases

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Developer           Helm Engine            Kubernetes
  ┌──────┐            ┌──────────┐           ┌──────────┐
  │ CLI  │  install   │  Chart   │  renders  │  API     │
  │      │ ──────────>│          │ ────────> │  Server  │
  └──────┘            │Chart.yaml│           └────┬─────┘
                      │values.yaml            │
                      │templates/ │            ▼
                      └──────────┘    ┌──────────────┐
                                      │  Deployment  │
                       values.yaml    │  Service     │
                       overrides:     │  (applied)   │
                       replicaCount=2 └──────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Backend chart:  k8s/tracksphere-backend/ (Chart.yaml, values.yaml, templates/)
  Frontend chart: k8s/tracksphere-frontend/
  Version:        1.0.0
  Deployed via:   ArgoCD (watches GitHub repo for chart changes)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"We package TrackSphere's Kubernetes manifests as Helm charts.
Chart.yaml defines chart version 1.0.0, and values.yaml centralises
all configurable parameters like replicaCount, ECR image, service
type, and resource limits. Templates use Go syntax like
{{ .Values.replicaCount }} and the toYaml helper for complex blocks.
This lets us deploy to different environments by overriding values
and roll back instantly if something breaks."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Hardcoding values in templates instead of using {{ .Values.x }}
✅ Putting replicas: 2 directly in the template defeats the
   purpose of Helm's configurability.

❌ Not versioning charts (forgetting to bump version in Chart.yaml)
✅ Without version bumps, you cannot track or rollback to
   specific chart versions. Always bump before release.

❌ Running helm upgrade without --dry-run first
✅ Use helm upgrade --dry-run or helm diff to preview changes
   before applying. Blind upgrades can break production.
