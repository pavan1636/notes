# 🌐 Nginx Web Server
# Phase 2: Production Dockerfiles

================================================================================
# 1. WHAT IS IT?
================================================================================
Nginx is a high-performance web server, reverse proxy, and load balancer designed to serve static files rapidly and route network traffic efficiently.

================================================================================
# 2. SIMPLE ANALOGY
================================================================================
Think of a restaurant's hostess and dessert counter:
* **Dessert Counter (Static Files)**: If a customer orders a pre-sliced cake (HTML/CSS/JS), the hostess serves it directly from the counter. She doesn't need to ask the kitchen chef (Node.js backend) to bake it from scratch.
* **Hostess (Reverse Proxy)**: If a customer orders a hot steak (API call), the hostess routes that request to the chef in the kitchen. The customer doesn't talk directly to the chef.

================================================================================
# 3. WHY WE USE IT
================================================================================
* **Speed & Efficiency**: Highly optimized to serve static frontend files (React production bundle) with minimal CPU and memory overhead.
* **SPA Routing Fallback**: Single Page Applications (SPAs) use client-side routing. If a user refreshes `/sleep` directly, a standard server returns 404. Nginx resolves this by routing all sub-paths back to `index.html`.
* **Security & SSL Termination**: Acts as a gateway (reverse proxy) shielding backend app ports and handling TLS/SSL encryption.

================================================================================
# 4. HOW IT WORKS
================================================================================
1. **Config File (`nginx.conf`)**: Directs server behavior. In TrackSphere, we listen on port 80, set the document root to `/usr/share/nginx/html`, and use the `try_files` directive:
   ```nginx
   try_files $uri $uri/ /index.html;
   ```
2. **Client Requests**:
   * Requesting `/assets/index.js` -> Nginx reads from root folder and returns it.
   * Requesting `/sleep` -> Nginx checks if file `/sleep` exists. It doesn't, so it falls back to `/index.html`, letting React Router take over and render the Sleep page.

================================================================================
# 5. DIAGRAM
================================================================================
```
                        Live User Web Request
                                │
                                ▼
                       ┌────────────────┐
                       │  Nginx Server  │
                       │   (Port 80)    │
                       └─┬────────────┬─┘
                         │            │
  Static files (/assets) │            │ API requests (/api)
                         ▼            ▼
             [ React index.html ]   [ Node Express API ]
             (Served instantly)     (Forwarded to Port 5000)
```

================================================================================
# 6. INTERVIEW ANSWER
================================================================================
> *"In our production frontend container, we utilized Nginx instead of a Node.js runtime to serve our compiled React assets. Nginx is extremely lightweight and handles high volumes of concurrent static traffic with low latency. We configured standard SPA routing fallbacks using try_files to prevent 404 errors on deep routes, and hardened the container to execute under an unprivileged nginx user namespace on port 80."*

================================================================================
# 7. COMMON MISTAKES
================================================================================
* **Missing `try_files` configuration**: Forgetting to configure SPA route fallbacks, leading to 404 errors when users refresh their browser on any dashboard tab other than the root.
* **Running as root user**: Running Nginx on standard port 80 as a root process without dropping privileges or adjusting write permissions for logs/pid files, creating security vulnerabilities.
* **Caching dynamic API headers**: Incorrectly caching backend API response packages inside Nginx, serving stale user metrics.
