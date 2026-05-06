# Fixes & Improvements

## 1. Network Configuration Issue
* **What was wrong:** `service-b` was configured in `docker-compose.yml` to connect to `http://localhost:5000`.
* **Why it is a problem:** In Docker Compose, `localhost` resolves to the container itself (i.e., the `service-b` container). It will never reach `service-a`.
* **How you fixed it:** Changed `SERVICE_A_URL` to `http://service-a:5000`, utilizing Docker Compose's built-in DNS service discovery.
* **What could go wrong if left unfixed:** `service-b` would continuously fail to reach `service-a`, resulting in broken functionality and application timeouts.

## 2. Hardcoded Secrets (Security)
* **What was wrong:** Secrets like `DB_PASSWORD` and `SECRET_KEY` were hardcoded in `.env` file and `service-a/app.py` had a fallback hardcoded value.
* **Why it is a problem:** Committing secrets to version control is a major security vulnerability that could lead to data breaches and unauthorized access.
* **How you fixed it:**
  - Moved secrets to `.env` file with placeholder values
  - Created `.env.example` with template values
  - Removed hardcoded fallback in `app.py` and made SECRET_KEY required
* **What could go wrong if left unfixed:** Anyone with access to the source code could extract the secrets and compromise databases or external services.

## 3. Container Root User (Security)
* **What was wrong:** `service-a` Dockerfile was running as root user.
* **Why it is a problem:** Running containers as root means that if a process breaks out of the container, it has root access to the host machine.
* **How you fixed it:**
  - Added an `appgroup` and `appuser` to the Python image and set it to run as that user.
  - Utilized the built-in `node` user in the Node.js image.
* **What could go wrong if left unfixed:** Critical container escape vulnerabilities could lead to full host machine compromise.

## 4. Docker Compose reliability
* **What was wrong:** `docker-compose.yml` lacked restart policies and a container healthcheck for service-a.
* **Why it is a problem:** Without restart behavior, containers may remain stopped after transient failures. Without healthchecks, service discovery may succeed before the app is actually ready.
* **How you fixed it:** Added `restart: unless-stopped` to both services and a healthcheck for `service-a` against `/health`.
* **What could go wrong if left unfixed:** The application could become unavailable after a temporary failure or start incorrectly under orchestration scenarios.

## 5. Local run documentation
* **What was wrong:** The repository README did not include explicit local run instructions for the two-service setup.
* **Why it is a problem:** Developers may struggle to get the system running, especially when Docker is unavailable or missing.
* **How you fixed it:** Added a "Running locally" section to `README.md` with both Docker Compose and manual Python/Node instructions.
* **What could go wrong if left unfixed:** New developers could spend extra time troubleshooting environment issues instead of focusing on the application.

---

## Self-Initiated Improvements

### Improvement A: Production WSGI Server (Gunicorn)
* **What was wrong:** `service-a` was running using the Flask development server.
* **Why it is a problem:** The built-in Flask server is not designed for production—it's single-threaded, slow, and not secure.
* **How you fixed it:** Changed the Dockerfile `CMD` to use `gunicorn --bind 0.0.0.0:5000 app:app`.

### Improvement B: Kubernetes Liveness and Readiness Probes
* **What was wrong:** The deployment lacked health probes, meaning Kubernetes couldn't know if the application was actually healthy or just running.
* **Why it is a problem:** If the app deadlocks but the process stays alive, Kubernetes won't restart it.
* **How you fixed it:** Added `livenessProbe` and `readinessProbe` pointing to the `/health` endpoint.

### Improvement C: Optimized Dockerfiles (Caching & Size)
* **What was wrong:** Dockerfiles copied all files before installing dependencies, negating Docker's layer cache on code changes. They also used large base images.
* **How you fixed it:**
  - Moved dependency installation to run *before* copying the application source code.
  - Changed base images to `python:3.11-slim` and `node:18-alpine` to reduce image size and attack surface.
  - Added `.dockerignore` files to prevent copying unnecessary files.

### Improvement D: Added root `.gitignore` and `.dockerignore`
* **Why:** Keep the repository clean and improve Docker build performance by preventing accidental inclusion of local files, build artifacts, and environment files.
