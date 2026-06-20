# CONCEPT 032 — What is CloudFront?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CloudFront is AWS's CDN (Content Delivery Network). It caches and
serves your static files (HTML, CSS, JS) from edge locations around
the world, so users get fast load times regardless of location.
In our project: Serves the React frontend to users globally.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a pizza chain:
  Without CDN = Every pizza order goes to the single HQ kitchen
    in Dublin. A customer in Tokyo waits 30 minutes for delivery.
  With CDN = The chain opens satellite kitchens worldwide.
    The Tokyo customer gets pizza from a local kitchen in 5 minutes.
  CloudFront = The network of satellite kitchens (edge locations)
  S3 = The central HQ kitchen (origin server)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. CloudFront caches files at 400+ edge locations worldwide
  2. OAC (Origin Access Control) securely signs requests to private S3
  3. redirect-to-https auto-upgrades all HTTP requests to HTTPS

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  In TrackSphere we configure:

  1. Origin Access Control (tracksphere-oac):
     Uses SigV4 signing to authenticate CloudFront → S3 requests
     signing_behavior = "always"

  2. CloudFront Distribution:
     default_root_object = "index.html"
     viewer_protocol_policy = "redirect-to-https"
     Cache: default_ttl = 3600 (1 hour), max_ttl = 86400 (24 hours)

  3. S3 Bucket Policy:
     Grants s3:GetObject to cloudfront.amazonaws.com
     Condition: Only this specific CloudFront distribution ARN

  Flow:
    User → CloudFront Edge → (cache miss?) → S3 Bucket → Edge → User
    User → CloudFront Edge → (cache hit!) → Edge → User (instant!)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Users Worldwide
  ┌──────┐ ┌──────┐ ┌──────┐
  │Dublin│ │Tokyo │ │NYC   │
  └──┬───┘ └──┬───┘ └──┬───┘
     │        │        │
     ▼        ▼        ▼
  ┌─────────────────────────────┐
  │  CloudFront CDN (400+ edges)│
  │  HTTPS only                 │
  │  Cache: 1h default, 24h max│
  └─────────────┬───────────────┘
                │  OAC (SigV4 signed)
                ▼
  ┌─────────────────────────────┐
  │  S3 Bucket (private)        │
  │  tracksphere-frontend-assets│
  │  index.html, JS, CSS        │
  └─────────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location:    tracksphere/terraform/modules/cloudfront/main.tf
  OAC name:         tracksphere-oac
  Root object:      index.html
  Protocol:         HTTPS only (redirect-to-https)
  Certificate:      CloudFront default SSL cert
  Bucket policy:    Allows cloudfront.amazonaws.com to s3:GetObject

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"I set up a CloudFront distribution using Origin Access Control with
SigV4 signing to securely serve assets from a private S3 bucket. All
HTTP traffic is auto-redirected to HTTPS. The S3 bucket policy only
allows the specific CloudFront distribution ARN to read objects.
This ensures the bucket stays fully private while assets are served
globally with low latency through CloudFront's 400+ edge locations."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Making the S3 bucket public instead of using OAC
✅ OAC signs every request with SigV4, keeping the bucket fully
   private. Public buckets are the #1 cloud security breach.

❌ Not setting a default_root_object
✅ Without it, visiting the base URL returns an XML error
   instead of your React application.

❌ Caching API responses (dynamic data) at the CDN edge
✅ Only cache static assets (HTML, JS, CSS, images).
   API responses contain user-specific data that must stay fresh.
