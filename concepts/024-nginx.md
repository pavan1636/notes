# CONCEPT 024 — What is Nginx?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Nginx is a high-performance web server, reverse proxy, and load balancer.
It serves static files rapidly and routes network traffic efficiently.
In our project: Serves the production React frontend.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a restaurant hostess and dessert counter:
  Dessert Counter (Static Files) = If a customer orders pre-sliced
    cake (HTML/CSS/JS), the hostess serves it directly from the
    counter. She doesn't ask the chef to bake from scratch.
  Hostess (Reverse Proxy) = If a customer orders a hot steak
    (API call), the hostess routes that request to the chef
    in the kitchen. The customer never talks directly to the chef.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Nginx is extremely lightweight — serves thousands of connections with minimal CPU
  2. try_files directive prevents 404 errors on SPA client-side routes
  3. Nginx replaces Node.js in production for serving React static files

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Config file (nginx.conf) directs server behavior.
     In TrackSphere we listen on port 80, set document root
     to /usr/share/nginx/html, and use:
       try_files $uri $uri/ /index.html;

  2. Client Requests:
     Requesting /assets/index.js → Nginx reads the file and returns it
     Requesting /sleep → Nginx checks if file /sleep exists.
       It doesn't, so falls back to /index.html,
       letting React Router render the Sleep page.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

                    Live User Web Request
                            │
                            ▼
                   ┌────────────────┐
                   │  Nginx Server  │
                   │   (Port 80)    │
                   └─┬────────────┬─┘
                     │            │
  Static files       │            │ API requests (/api)
  (/assets)          ▼            ▼
         [ React index.html ]   [ Node Express API ]
         (Served instantly)     (Forwarded to Port 5000)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: tracksphere/frontend/nginx.conf
  Dockerfile:    tracksphere/frontend/Dockerfile (Stage 2: nginx:alpine)
  Port:          80 (inside container), mapped to 5173 via docker-compose
  Serves:        React production bundle (/usr/share/nginx/html)
  User:          Runs as non-root nginx user

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"In production, we use Nginx instead of Node.js to serve our
compiled React assets. Nginx is extremely lightweight and handles
high volumes of concurrent static traffic with low latency. We
configured SPA routing fallbacks using try_files to prevent 404
errors on deep routes, and hardened the container to run under
an unprivileged nginx user on port 80."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Missing try_files configuration for SPA routes
✅ Without it, refreshing on /sleep returns a 404 because
   Nginx looks for a file called "sleep" that doesn't exist.

❌ Running Nginx as root user inside the container
✅ This creates security vulnerabilities. Always drop
   privileges by specifying USER nginx in the Dockerfile.

❌ Caching dynamic API responses inside Nginx
✅ This serves stale user data. Only cache static assets.
