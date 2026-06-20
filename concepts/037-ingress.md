# CONCEPT 037 — What is Ingress?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Ingress is a Kubernetes resource that manages external HTTP/HTTPS
access to services inside the cluster. It provides URL routing,
TLS termination, and load balancing — acting as the front door
to your application.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a hotel reception desk:
  Ingress = The reception desk at the main entrance
  Ingress Rules = "If you want the gym, go to floor 2.
    If you want the restaurant, go to floor 3."
  TLS = The security guard checking IDs at the door (HTTPS)
  Without reception (Ingress), guests would need to know
  exact room numbers (pod IPs) — impossible for outsiders.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Ingress operates at Layer 7 (HTTP) — it can route by URL path
  2. You need an Ingress Controller (like ALB or Nginx) to make Ingress work
  3. Ingress replaces multiple LoadBalancer Services (saves cost)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  On AWS EKS, the AWS ALB Ingress Controller provisions an
  Application Load Balancer that routes traffic by path:

  Path-based routing:
    /api/*  → tracksphere-backend:5000    (API requests)
    /*      → tracksphere-frontend:80     (React app)

  TLS Termination:
    HTTPS is handled at the ALB level. Traffic inside the cluster
    travels as plain HTTP (pods don't need SSL certificates).

  Cost benefit:
    Without Ingress: 2 services × 1 LoadBalancer each = 2 ALBs ($$$)
    With Ingress:    1 single ALB handles all routing = 1 ALB ($)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Users (Internet)
         │
         │  HTTPS
         ▼
  ┌──────────────────────────────┐
  │  AWS ALB (Ingress Controller)│
  │  TLS termination here        │
  └──────┬──────────────┬────────┘
         │              │
    /api/* path         /* path
         │              │
         ▼              ▼
  ┌──────────────┐ ┌──────────────┐
  │  Backend     │ │  Frontend    │
  │  Service     │ │  Service     │
  │  :5000       │ │  :80         │
  └──────────────┘ └──────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Controller:     AWS ALB Ingress Controller (deployed on EKS)
  Routing:        /api → backend:5000, / → frontend:80
  TLS:            Handled at ALB level (AWS Certificate Manager)
  Single ALB:     Handles both frontend and backend traffic

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"Ingress provides Layer 7 HTTP routing into the cluster. On EKS,
we use the AWS ALB Ingress Controller which provisions a single
Application Load Balancer. It routes /api traffic to the backend
service on port 5000 and all other traffic to the frontend on
port 80. TLS is terminated at the ALB using AWS Certificate
Manager, so pods don't need individual SSL certificates. This
saves cost by using one ALB instead of separate LoadBalancers."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Creating Ingress without an Ingress Controller installed
✅ The Ingress resource is just a config file. Without a controller
   (ALB, Nginx), nothing actually processes the routing rules.

❌ Using one LoadBalancer Service per microservice
✅ Each LoadBalancer provisions a separate cloud LB (~$20/month).
   Use one Ingress with path rules instead.

❌ Terminating TLS at the pod level
✅ This adds complexity (cert management per pod) and overhead.
   Terminate TLS at the ALB and let internal traffic be plain HTTP.
