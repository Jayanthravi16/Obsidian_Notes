---

## tags: [docker, devops, containers, interview-prep] created: 2026-09-17

# 🐳 Docker — Complete Notes

> Learning path: Basics → Architecture → Images & Containers → Dockerfile → Networking → Volumes → Compose → Best Practices → Interview Q&A

---

## 1. What is Docker & Why It Exists

**Docker** is a platform for building, shipping, and running applications inside **containers** — lightweight, isolated environments that package an app with everything it needs to run (code, runtime, libraries, system tools, settings).

### The problem it solves

- "It works on my machine" — different OS/library versions across dev, test, prod cause bugs.
- VMs solve isolation but are heavy (each VM has its own full OS kernel, GBs in size, slow to boot).
- Docker gives **VM-like isolation** with **near-zero overhead**, because containers share the host's kernel.

### Containers vs Virtual Machines

|Aspect|Container|Virtual Machine|
|---|---|---|
|OS|Shares host kernel|Full guest OS each|
|Size|MBs|GBs|
|Boot time|Milliseconds/seconds|Minutes|
|Isolation|Process-level (namespaces/cgroups)|Hardware-level (hypervisor)|
|Performance|Near-native|Overhead from virtualization|
|Portability|Very high|Moderate|

> **Interview one-liner:** "Containers virtualize the OS (share the host kernel); VMs virtualize the hardware (each runs its own OS)."

---

## 2. Docker Architecture

Docker uses a **client-server architecture**:

```
┌─────────────┐        REST API / socket           ┌──────────────────┐
│ Docker CLI  │ ───────────────────────────────►   │  Docker Daemon    │
│  (client)   │                                    │  (dockerd)        │
└─────────────┘                                    │  - manages images │
                                                   │  - manages ctrs   │
                                                   │  - manages nets   │
                                                   │  - manages vols   │
                                                   └────────┬──────────┘
                                                            │
                                                   ┌────────▼──────────┐
                                                   │  containerd        │
                                                   │  (runtime mgr)      │
                                                   └────────┬──────────┘
                                                            │
                                                   ┌────────▼──────────┐
                                                   │  runc (OCI runtime) │
                                                   │  creates containers  │
                                                   └────────────────────┘
```

### Key components

- **Docker Client** — the `docker` CLI you type commands into.
- **Docker Daemon (`dockerd`)** — background service that does the actual work (builds images, runs containers).
- **containerd** — manages the container lifecycle (start/stop/pause), sits between dockerd and runc.
- **runc** — low-level OCI-compliant runtime that actually creates the container process using Linux kernel features.
- **Docker Registry** — stores images (Docker Hub is the default public registry; you can run private ones like Harbor, ECR, GCR, ACR).
- **Docker Objects**: Images, Containers, Networks, Volumes.

### Linux kernel features that make containers possible

- **Namespaces** — isolation (PID, NET, MNT, UTS, IPC, USER) — each container thinks it has its own process tree, network stack, filesystem, hostname.
- **cgroups (control groups)** — resource limiting (CPU, memory, disk I/O per container).
- **UnionFS (OverlayFS)** — layered filesystem that makes images lightweight (layers are cached & shared).

> **Interview Q:** _"How does Docker achieve isolation without a hypervisor?"_ **A:** Via Linux namespaces (isolation) and cgroups (resource limits), using the host's kernel directly instead of virtualizing hardware.

---

## 3. Images vs Containers

- **Image** = a read-only **template/blueprint** (like a class). Built from a Dockerfile, made of stacked read-only layers.
- **Container** = a **running instance** of an image (like an object). Adds a thin writable layer on top of the image's layers.

```
Image Layers (read-only, cached & reused):
 ┌─────────────────────────┐
 │ Layer 4: COPY app code  │
 ├─────────────────────────┤
 │ Layer 3: RUN npm install│
 ├─────────────────────────┤
 │ Layer 2: RUN apt update │
 ├─────────────────────────┤
 │ Layer 1: FROM node:18   │  (base layer)
 └─────────────────────────┘

Container = Image layers + thin writable layer on top
```

- Layers are **cached**: if a layer hasn't changed, Docker reuses it on rebuild → faster builds.
- Multiple containers can share the same underlying image layers (space efficient).

---

## 4. Installation Check (Ubuntu)

Since you already have Docker + Docker GUI (probably Docker Desktop) installed, verify:

```bash
docker --version
docker compose version
docker info          # detailed daemon info
docker run hello-world   # sanity test — pulls & runs a test image
```

If you get a permission error like `permission denied while trying to connect to the Docker daemon socket`:

```bash
sudo usermod -aG docker $USER
newgrp docker           # or log out & back in
```

---

## 5. Core Docker CLI Commands (Detailed)

### 5.1 Image commands

```bash
docker pull <image>:<tag>          # download image from registry
docker images                      # list local images (alias: docker image ls)
docker rmi <image_id>              # remove an image
docker build -t myapp:1.0 .        # build image from Dockerfile in current dir
docker tag myapp:1.0 myapp:latest  # add another tag to an image
docker history <image>             # show layer history of an image
docker inspect <image>             # full metadata (JSON) of image
docker save -o myapp.tar myapp:1.0 # export image to tar file
docker load -i myapp.tar           # import image from tar file
```

### 5.2 Container lifecycle commands

```bash
docker run <image>                        # create + start a container
docker run -d <image>                     # run in detached mode (background)
docker run -it <image> bash               # interactive mode with terminal
docker run --name mycontainer <image>     # give it a custom name
docker run -p 8080:80 <image>             # port mapping: host:container
docker run -e KEY=value <image>           # set environment variable
docker run -v /host/path:/container/path <image>  # mount volume
docker run --rm <image>                   # auto-remove container when it stops

docker ps                                 # list running containers
docker ps -a                              # list ALL containers (incl. stopped)
docker start <container>                  # start a stopped container
docker stop <container>                   # gracefully stop (SIGTERM, then SIGKILL after timeout)
docker kill <container>                   # force stop immediately (SIGKILL)
docker restart <container>
docker rm <container>                     # remove a stopped container
docker rm -f <container>                  # force remove a running container

docker exec -it <container> bash          # open shell INSIDE a running container
docker logs <container>                   # view logs
docker logs -f <container>                # follow logs live (like tail -f)
docker top <container>                    # running processes inside container
docker stats                              # live resource usage (CPU/MEM) of all containers
docker inspect <container>                # full JSON metadata (IP, mounts, env, etc.)
docker cp <container>:/path /host/path    # copy files container → host (or reverse)
docker diff <container>                   # show filesystem changes vs image
```

### 5.3 Common combined example

```bash
docker run -d \
  --name my_nginx \
  -p 8080:80 \
  -v $(pwd)/html:/usr/share/nginx/html \
  -e ENV=production \
  --restart unless-stopped \
  nginx:latest
```

> Runs nginx in background, maps port 8080→80, mounts local `html` folder into container, sets env var, auto-restarts unless manually stopped.

### 5.4 Cleanup commands (very commonly used)

```bash
docker container prune     # remove all stopped containers
docker image prune         # remove dangling (untagged) images
docker image prune -a      # remove ALL unused images
docker volume prune        # remove unused volumes
docker network prune       # remove unused networks
docker system prune        # remove all unused: containers, networks, dangling images
docker system prune -a --volumes   # nuke everything unused (be careful!)
```

---

## 6. Dockerfile — Building Custom Images

A **Dockerfile** is a text file with instructions to build an image.

### 6.1 Example: Node.js app

```dockerfile
# Base image
FROM node:18-alpine

# Set working directory inside container
WORKDIR /app

# Copy dependency files first (better layer caching)
COPY package*.json ./

# Install dependencies
RUN npm install --production

# Copy rest of the app
COPY . .

# Document the port the app listens on
EXPOSE 3000

# Environment variable
ENV NODE_ENV=production

# Command to run when container starts
CMD ["node", "server.js"]
```

Build & run:

```bash
docker build -t my-node-app:1.0 .
docker run -d -p 3000:3000 my-node-app:1.0
```

### 6.2 Key Dockerfile instructions explained

|Instruction|Purpose|
|---|---|
|`FROM`|Base image to build on top of (must be first instruction)|
|`WORKDIR`|Sets working directory for subsequent instructions|
|`COPY`|Copy files from host into image|
|`ADD`|Like COPY, but also supports URL sources & auto-extracts tar files|
|`RUN`|Executes command at **build time**, creates a new layer|
|`CMD`|Default command executed at **container start** (can be overridden by `docker run` args)|
|`ENTRYPOINT`|Like CMD, but harder to override — defines the main executable|
|`EXPOSE`|Documents which port the container listens on (doesn't actually publish it)|
|`ENV`|Sets environment variable, available at build & runtime|
|`ARG`|Build-time only variable (not available at runtime)|
|`VOLUME`|Creates a mount point for persistent/shared data|
|`USER`|Sets the user to run subsequent commands/container as (security best practice)|
|`LABEL`|Adds metadata (key-value) to image|
|`HEALTHCHECK`|Defines command to check container health|

### 6.3 CMD vs ENTRYPOINT (classic interview question!)

```dockerfile
# CMD - fully overridable
CMD ["node", "server.js"]
# docker run myimage python app.py   → overrides CMD entirely, runs python app.py

# ENTRYPOINT - fixed executable, args can be appended
ENTRYPOINT ["node"]
CMD ["server.js"]
# docker run myimage app.js   → runs `node app.js` (CMD part overridden, ENTRYPOINT stays)
```

> **Best practice:** Use `ENTRYPOINT` for the fixed binary, `CMD` for default arguments. Together they act like: `ENTRYPOINT + CMD = full command`.

### 6.4 Multi-stage builds (important for interviews + real-world)

Reduces final image size by discarding build tools/dependencies not needed at runtime.

```dockerfile
# ---- Stage 1: Build ----
FROM golang:1.21 AS builder
WORKDIR /app
COPY . .
RUN go build -o myapp .

# ---- Stage 2: Run (minimal final image) ----
FROM alpine:latest
WORKDIR /app
COPY --from=builder /app/myapp .
CMD ["./myapp"]
```

> Final image only contains the compiled binary + alpine, not the entire Go toolchain (which can be 900MB+ vs a few MB final image).

### 6.5 .dockerignore

Just like `.gitignore`, prevents unnecessary files from being sent to the build context (speeds up builds, avoids leaking secrets):

```
node_modules
.git
.env
*.log
Dockerfile
README.md
```

---

## 7. Docker Networking

### Network types

|Type|Description|
|---|---|
|`bridge` (default)|Private internal network on host; containers can talk to each other via this bridge; used for standalone containers|
|`host`|Container shares host's network namespace directly (no isolation, max performance)|
|`none`|No networking at all|
|`overlay`|For multi-host communication (Docker Swarm)|
|`macvlan`|Assigns a MAC address to container, appears as physical device on network|

### Commands

```bash
docker network ls                              # list networks
docker network create mynetwork                # create custom bridge network
docker network create --driver bridge mynet    # explicit driver
docker network inspect mynetwork               # details
docker network connect mynetwork mycontainer   # attach running container to network
docker network disconnect mynetwork mycontainer
docker network rm mynetwork
```

### Why custom networks matter

On the **default bridge network**, containers can only reach each other by IP. On a **custom bridge network**, Docker provides automatic **DNS resolution by container name** — this is why in `docker-compose`, services can talk to each other using service names like `http://backend:5000`.

```bash
docker network create app-net
docker run -d --name db --network app-net postgres
docker run -d --name backend --network app-net myapp
# backend container can reach db via hostname "db"
```

---

## 8. Docker Volumes (Data Persistence)

Containers are **ephemeral** — when removed, their writable layer (and any data in it) is gone. Volumes solve this.

### Types of data persistence

|Type|Description|Use case|
|---|---|---|
|**Volumes**|Managed by Docker, stored in `/var/lib/docker/volumes/`|Best practice for persistent data (DBs etc.)|
|**Bind mounts**|Maps a specific host path into container|Local dev — live-reload code, config files|
|**tmpfs mounts**|Stored in host RAM only, never written to disk|Sensitive temp data|

### Commands

```bash
docker volume create mydata
docker volume ls
docker volume inspect mydata
docker volume rm mydata

# Using a named volume
docker run -d -v mydata:/var/lib/postgresql/data postgres

# Bind mount (host path : container path)
docker run -d -v $(pwd)/src:/app/src myapp

# Read-only mount
docker run -d -v mydata:/data:ro myapp
```

> **Interview tip:** _"Volumes vs Bind Mounts?"_ → Volumes are managed entirely by Docker (portable, easier backup, work cross-platform). Bind mounts point to an exact host filesystem path (host-dependent, great for local dev).

---

## 9. Docker Compose — Multi-Container Apps

`docker-compose.yml` defines multi-container applications declaratively.

### Example: Node app + Postgres + Redis

```yaml
version: "3.9"

services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgres://user:pass@db:5432/mydb
      - REDIS_URL=redis://cache:6379
    depends_on:
      - db
      - cache
    volumes:
      - ./src:/app/src
    networks:
      - app-net

  db:
    image: postgres:16
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=mydb
    volumes:
      - db-data:/var/lib/postgresql/data
    networks:
      - app-net

  cache:
    image: redis:alpine
    networks:
      - app-net

volumes:
  db-data:

networks:
  app-net:
    driver: bridge
```

### Compose commands

```bash
docker compose up               # create & start all services (foreground)
docker compose up -d            # detached mode
docker compose up --build       # rebuild images before starting
docker compose down             # stop & remove containers, networks
docker compose down -v          # also remove volumes
docker compose ps               # list running compose services
docker compose logs -f          # follow logs of all services
docker compose logs -f web      # logs of one service
docker compose exec web bash    # shell into a running service
docker compose restart web
docker compose build            # build/rebuild images without starting
docker compose config           # validate & view final resolved config
```

> **Interview tip:** Compose is for **single-host** multi-container orchestration. For multi-host/production-scale orchestration, you'd use **Kubernetes** or **Docker Swarm**.

---

## 10. Image Tagging & Registries

```bash
docker tag myapp:1.0 username/myapp:1.0     # tag for Docker Hub
docker login                                # authenticate
docker push username/myapp:1.0              # push to registry
docker pull username/myapp:1.0              # pull from registry

# Private registries follow same pattern:
docker tag myapp:1.0 myregistry.com/myapp:1.0
docker push myregistry.com/myapp:1.0
```

**Tagging convention best practice:** avoid `latest` in production — use semantic versions or git SHA (`myapp:v1.2.3`, `myapp:git-a1b2c3d`) so deployments are reproducible.

---

## 11. Best Practices (Also Common Interview Topic)

1. **Use small base images** — `alpine` or `slim` variants over full OS images.
2. **Multi-stage builds** to keep final images lean.
3. **Order Dockerfile instructions by change-frequency** — put things that change least (like `FROM`, dependency installs) first, so Docker's layer cache is maximally reused. Copy `package.json` before copying full source code.
4. **Don't run as root** — use `USER` instruction.
5. **Use `.dockerignore`** to avoid bloated build context & leaking secrets.
6. **One process per container** — keep containers focused (microservice philosophy), use Compose/K8s to orchestrate multiple.
7. **Use named volumes for persistent data**, not bind mounts, in production.
8. **Never hardcode secrets** in Dockerfile/image — use env vars, Docker secrets, or a secrets manager.
9. **Pin exact image versions**, avoid `latest` in production.
10. **Use health checks** (`HEALTHCHECK` instruction) so orchestrators know when a container is actually ready.
11. **Clean up unused layers/cache** regularly (`docker system prune`).
12. **Scan images for vulnerabilities** (`docker scout`, Trivy, Snyk).

---

## 12. Debugging & Troubleshooting Cheat Sheet

```bash
docker logs <container>                    # what happened
docker logs --tail 100 -f <container>      # last 100 lines, live
docker exec -it <container> sh             # get inside a running container
docker inspect <container>                 # full config/state dump
docker inspect --format='{{.State.Status}}' <container>
docker events                              # real-time stream of docker events
docker port <container>                    # see port mappings
docker top <container>                     # processes inside container
docker stats --no-stream                   # one-time resource snapshot

# Container exits immediately? Check logs first:
docker logs <container>

# Debug a container that keeps crashing — override entrypoint:
docker run -it --entrypoint sh <image>
```

---

## 13. Interview Q&A — Quick Fire Round

**Q1. What is the difference between an image and a container?**

> An image is a static, read-only template. A container is a running (or stopped) instance of that image with an added writable layer.

**Q2. What is a Docker layer, and why do layers matter?**

> Each Dockerfile instruction creates a new filesystem layer. Layers are cached and reused across builds/images, enabling faster builds and disk-space efficiency via shared layers.

**Q3. How do containers differ from VMs?**

> Containers share the host OS kernel (isolated via namespaces/cgroups) — lightweight & fast. VMs virtualize entire hardware with a hypervisor, each running a full guest OS — heavier & slower.

**Q4. What happens when you run `docker run`?**

> Docker checks if image exists locally → pulls from registry if not → creates a new container from the image (allocates filesystem, network namespace, etc.) → starts the container's main process defined by CMD/ENTRYPOINT.

**Q5. Difference between `CMD` and `ENTRYPOINT`?**

> CMD provides default command/args, fully overridable at `docker run`. ENTRYPOINT sets a fixed executable; any `docker run` args are appended to it rather than replacing it. Often used together.

**Q6. Difference between `COPY` and `ADD`?**

> COPY simply copies files/folders. ADD does that plus can fetch remote URLs and auto-extract compressed archives. Best practice: prefer COPY unless you need ADD's extra features.

**Q7. How does Docker achieve process isolation?**

> Linux kernel namespaces (PID, NET, MNT, UTS, IPC, USER) isolate what a container can see; cgroups limit/allocate resources (CPU, memory, I/O).

**Q8. What's the difference between a volume and a bind mount?**

> Volumes are fully managed by Docker (stored under Docker's control, portable). Bind mounts map an exact host directory/file path into the container (host-dependent, common for local dev).

**Q9. How do you reduce Docker image size?**

> Use minimal base images (alpine), multi-stage builds, combine RUN commands to reduce layers, remove build caches/temp files in the same RUN layer, use `.dockerignore`.

**Q10. What is the default network driver, and how do containers communicate?**

> `bridge` is default. On a custom user-defined bridge network, Docker provides automatic DNS so containers can reach each other by container/service name; on the default bridge, only by IP.

**Q11. What is Docker Compose used for?**

> Defining and running multi-container applications on a single host using a declarative YAML file — handles networking, volumes, environment, and startup order between services.

**Q12. What is the difference between `docker stop` and `docker kill`?**

> `stop` sends SIGTERM (graceful shutdown), waits a grace period (default 10s), then sends SIGKILL if not stopped. `kill` sends SIGKILL immediately (forceful, no cleanup).

**Q13. How do you persist a database's data across container restarts/recreation?**

> Mount a named volume to the DB's data directory, e.g. `-v pgdata:/var/lib/postgresql/data`, so data lives outside the container's writable layer.

**Q14. What is a "dangling image"?**

> An image layer with no tag, usually leftover from rebuilds (shows as `<none>` in `docker images`). Clean with `docker image prune`.

**Q15. Explain multi-stage builds and why they're useful.**

> Multiple `FROM` statements in one Dockerfile, each starting a new build stage. You build/compile in an early stage (with full toolchain) and `COPY --from=<stage>` only the needed artifacts into a minimal final stage — drastically reducing final image size and attack surface.

**Q16. What's the difference between Docker Swarm and Kubernetes?**

> Both orchestrate containers across multiple hosts. Swarm is simpler, built into Docker, easier setup but fewer features. Kubernetes is more powerful/complex, industry-standard for large-scale production orchestration (self-healing, auto-scaling, richer ecosystem).

**Q17. How does Docker handle image caching during build?**

> Docker builds layer by layer; if an instruction and its context haven't changed since the last build, it reuses the cached layer instead of re-executing it — as soon as one layer changes, all subsequent layers rebuild.

**Q18. What is the `EXPOSE` instruction actually doing? Does it publish the port?**

> No — `EXPOSE` is only documentation/metadata declaring which port the app inside listens on. Actual port publishing to the host happens via `-p`/`--publish` at `docker run` time (or `ports:` in Compose).

**Q19. Why shouldn't you run containers as root?**

> Security — if an attacker breaks out of the app process, root inside the container often maps to elevated privileges, increasing the blast radius. Use `USER` in the Dockerfile to run as a non-root user.

**Q20. What is a Docker registry vs a Docker repository?**

> A registry (e.g. Docker Hub, ECR) is a service that hosts repositories. A repository is a named collection of related images (differentiated by tags), e.g. `nginx` is a repository with tags `1.25`, `alpine`, `latest`.

---

## 14. Handy One-Page Cheat Sheet

```bash
# Images
docker build -t name:tag .
docker images
docker rmi <image>
docker pull <image>
docker push <image>

# Containers
docker run -d -p HOST:CONTAINER --name X image
docker ps -a
docker exec -it X bash
docker logs -f X
docker stop X && docker rm X

# Volumes & Networks
docker volume create X
docker network create X

# Compose
docker compose up -d
docker compose down -v
docker compose logs -f

# Cleanup
docker system prune -a --volumes
```

---

## 15. Suggested Practice Path

1. Run `hello-world`, then a real image like `nginx` with `-p`.
2. Write a Dockerfile for a small app you already have (Node/Python/Go) and build/run it.
3. Add a volume so data survives container removal.
4. Add a second service (e.g. a database) and connect them via a custom network — first manually, then via Compose.
5. Try a multi-stage build to shrink your image.
6. Push an image to Docker Hub.
7. Break things on purpose (kill a container mid-write, remove a volume) to understand persistence boundaries.