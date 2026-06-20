# CONCEPT 016 — What is JWT Authentication?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
JWT (JSON Web Token) is a stateless authentication token.
It lets users access protected API endpoints without the backend
needing to query a session database on every single request.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Imagine buying a day ticket for a theme park:
  Stateful (Session) = Every ride operator looks up your name
    in a huge central paper logbook to check if you paid
  Stateless (JWT) = The ticket office gives you a wristband
    with your entry level and expiry date printed on it,
    stamped with a holographic seal. The ride operator just
    checks the wristband — no logbook needed.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. JWT is STATELESS — the token carries its own data (no server-side session store)
  2. The token has 3 parts: Header . Payload . Signature
  3. The signature proves the token was not tampered with

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  A JWT has three parts separated by dots:
    Header    = Algorithm used (HS256) and token type
    Payload   = User data (userId, username, expiresIn)
    Signature = Hash of Header + Payload + secret key

    xxxxxxxxx.yyyyyyyyy.zzzzzzzzz
     [Header]  [Payload] [Signature]

  Login flow:
    1. Client sends credentials: POST /api/auth/login
    2. Server verifies password, signs a JWT with JWT_SECRET
    3. Server returns the token to the client
    4. Client stores token in localStorage
    5. Every future request includes: Authorization: Bearer <TOKEN>
    6. Server verifies the signature — if valid, request proceeds

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Browser                     API Server                  Database
     │                            │                           │
     │ 1. POST /api/auth/login    │                           │
     │───────────────────────────>│                           │
     │                            │ 2. Verify credentials     │
     │                            │──────────────────────────>│
     │                            │                           │
     │                            │ 3. Create & sign JWT      │
     │                            │<──────────────────────────│
     │ 4. Returns JWT Token       │                           │
     │<───────────────────────────│                           │
     │                            │                           │
     │ (Saves token to localStorage)                          │
     │                            │                           │
     │ 5. GET /api/metrics + JWT  │                           │
     │───────────────────────────>│                           │
     │                            │ 6. Verifies JWT signature │
     │                            │    (No DB lookup needed!) │
     │                            │                           │
     │                            │ 7. Fetches user metrics   │
     │                            │──────────────────────────>│
     │                            │<──────────────────────────│
     │ 8. Returns Health Data     │                           │
     │<───────────────────────────│                           │

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: tracksphere/backend/src/app.js
  Library:       jsonwebtoken (npm)
  Secret:        JWT_SECRET environment variable
  Expiry:        24 hours
  Middleware:    authenticateToken() checks every protected route
  Header:        Authorization: Bearer <token>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"JWT is a stateless token standard for authenticating API requests.
Unlike session-based auth where the server stores session IDs in
a database and checks them on every request, JWTs carry their own
data signed with a server secret. In Kubernetes environments this
is preferred because multiple API replicas can verify tokens
independently without sharing session state, reducing DB load
and architectural complexity."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Storing sensitive data in the JWT payload
✅ The payload is only Base64 encoded, NOT encrypted.
   Anyone can decode it. Never put passwords or API keys inside.

❌ Using a weak JWT_SECRET like "12345"
✅ Attackers can brute-force the signature and forge tokens.
   Always use strong, randomly generated secrets from env vars.

❌ Not setting an expiration on the token
✅ If a token never expires and gets leaked, the attacker has
   permanent access. Always set expiresIn (e.g. 24h).
