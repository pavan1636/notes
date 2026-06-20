# CONCEPT 036 — What is a Kubernetes Service?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
A Service is a stable network endpoint that routes traffic to a set
of pods. Pods come and go (they are ephemeral), but a Service provides
a permanent DNS name and IP that never changes.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a company phone number:
  Pods = Individual employees who might change desks, go on leave,
    or be replaced. Their desk phones change constantly.
  Service = The company's main phone number that never changes.
    When you call it, the switchboard routes you to an available
    employee. You never need to know individual desk numbers.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 TYPES OF SERVICES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ClusterIP   = Internal only. Other pods can reach it, internet cannot.
                (This is what we use for backend → frontend)
  NodePort    = Opens a port on every node's IP. Basic external access.
  LoadBalancer= Provisions a cloud load balancer (ALB/NLB on AWS).
                Full external access with HA.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Our service.yaml:

  apiVersion: v1
  kind: Service
  metadata:
    name: tracksphere-backend
  spec:
    type: ClusterIP
    ports:
      - port: 5000
        targetPort: 5000
    selector:
      app: tracksphere-backend

  How selection works:
    1. Service has selector: app: tracksphere-backend
    2. Deployment pods have label: app: tracksphere-backend
    3. Service discovers ALL pods with that label
    4. Traffic to tracksphere-backend:5000 is load-balanced
       across all matching pods

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Other Pods / Ingress
         │
         │  tracksphere-backend:5000
         ▼
  ┌──────────────────────────────┐
  │  SERVICE (ClusterIP)         │
  │  Name: tracksphere-backend   │
  │  Port: 5000                  │
  │  Selector: app=tracksphere-  │
  │            backend           │
  └──────────┬───────────────────┘
             │  Load balances across
             ├──────────────┐
             ▼              ▼
  ┌──────────────┐ ┌──────────────┐
  │   Pod 1      │ │   Pod 2      │
  │   :5000      │ │   :5000      │
  └──────────────┘ └──────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: k8s/tracksphere-backend/templates/service.yaml
  Type:          ClusterIP (internal access only)
  Port:          5000
  Selector:      app: tracksphere-backend
  DNS name:      tracksphere-backend.default.svc.cluster.local

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"A Kubernetes Service provides a stable network endpoint for
ephemeral pods. We use a ClusterIP Service on port 5000 with a
label selector matching our backend pods. This gives internal DNS
resolution — other pods and the Ingress controller route traffic
to tracksphere-backend:5000, and K8s load-balances across all
healthy pod replicas automatically."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Mismatched labels between Service selector and Pod labels
✅ If selector says app: backend but pod label says app: api,
   the Service finds zero pods and all traffic fails.

❌ Using LoadBalancer type for internal-only services
✅ This provisions an expensive cloud load balancer for no reason.
   Use ClusterIP for internal and Ingress for external traffic.

❌ Hardcoding pod IPs instead of using Service DNS names
✅ Pod IPs change every time a pod restarts. The Service DNS
   name (tracksphere-backend:5000) is permanent.
