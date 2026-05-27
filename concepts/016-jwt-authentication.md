# JWT (JSON Web Token) Authentication

### 1. What is it?
JSON Web Token (JWT) is a compact, URL-safe means of representing claims to be transferred between two parties. In web security, it is used as a stateless token to authenticate users, allowing them to access protected API endpoints without the backend needing to query a session database on every single request.

---

### 2. Simple Analogy
Imagine buying a day ticket for a theme park.
- **Stateful (Session-based):** Every time you go to a ride, the operator looks up your name in a huge central paper logbook to see if you paid.
- **Stateless (JWT-based):** The ticket office gives you a wristband that has your entry level and expiration date printed on it, stamped with a special holographic security seal from the park. The ride operator just looks at the wristband, checks the holographic stamp (signature), and lets you on immediately without looking up any logs.

---

### 3. Why We Use It
In modern Cloud and DevOps environments, we frequently build **stateless microservices**. 
- **Scalability:** If the API service scales from 1 container to 10 container replicas, they do not need to share a database or cache (like Redis) just to check if user sessions are valid. Each replica can verify the JWT signature using the shared secret key.
- **Performance:** Bypasses database queries for session validation on every HTTP request, saving DB CPU cycles.
- **Decoupling:** Decouples the Auth server from the Data resource server.

---

### 4. How It Works
A JWT consists of three parts separated by dots (`.`):
1. **Header:** Contains the metadata (algorithm used, e.g. HS256, and token type).
2. **Payload:** Contains the statements or data about the user (e.g. `userId`, `username`, `expiresIn`).
3. **Signature:** Created by hashing the encoded Header, encoded Payload, and a secret key stored on the server.

```
xxxxxxxxx.yyyyyyyyy.zzzzzzzzz
 [Header]  [Payload] [Signature]
```

When a user logs in:
1. Client sends credentials (`POST /api/auth/login`).
2. Server verifies credentials, signs a JWT with `JWT_SECRET`, and returns it.
3. Client stores it in `localStorage` or cookies.
4. For all subsequent requests, the client appends the header: `Authorization: Bearer <TOKEN>`.
5. The Server verifies the signature. If it matches, the request is processed.

---

### 5. Architectural Diagram
```
  +---------+                       +------------+                       +----------+
  | Browser |                       | API Server |                       | Database |
  +---------+                       +------------+                       +----------+
       |                                  |                                    |
       | 1. POST /api/auth/login          |                                    |
       |--------------------------------->|                                    |
       |                                  | 2. Verify credentials              |
       |                                  |----------------------------------->|
       |                                  |                                    |
       |                                  | 3. Create & sign JWT (Token)       |
       |                                  |<-----------------------------------|
       | 4. Returns JWT Token             |                                    |
       |<---------------------------------|                                    |
       |                                  |                                    |
       | (Saves token to LocalStorage)    |                                    |
       |                                  |                                    |
       | 5. GET /api/metrics (with JWT)   |                                    |
       |--------------------------------->|                                    |
       |                                  | 6. Verifies JWT signature          |
       |                                  |    (No DB lookup for session!)     |
       |                                  |                                    |
       |                                  | 7. Fetches user metrics            |
       |                                  |----------------------------------->|
       |                                  |<-----------------------------------|
       | 8. Returns Health Vitals         |                                    |
       |<---------------------------------|                                    |
```

---

### 6. Interview Answer (for SRE/DevOps Roles in Ireland)
> **Question:** "What is JWT authentication and why is it preferred over sessions in modern cloud-native architectures?"
>
> **Answer:** "JWT is a stateless token standard used for authenticating API requests. Unlike traditional session authentication where the server stores session IDs in memory or a database (like Redis) and checks them on every request, JWTs store the session state directly in the token payload signed cryptographically by a server secret. In cloud-native and Kubernetes environments, this is preferred because it is completely stateless. It allows multiple replicas of an API service to verify incoming requests independently without sharing session state storage, reducing architectural complexity and database load."

---

### 7. Common Mistakes
- **Storing Sensitive Data in Payload:** The Header and Payload are only **Base64URL encoded**, not encrypted! Anyone can decode them. Never put passwords, API keys, or personal health details inside the payload.
- **Weak Secret Keys:** If your `JWT_SECRET` is simple (like `12345`), attackers can brute-force the signature offline, forge a token, and gain root access. Always use strong, dynamically injected environment variables.
- **No Expiration (Infinite Life):** If a JWT doesn't expire and gets leaked, the attacker has permanent access. Always set an expiration window (e.g. `24h`) and support revocation if necessary.
