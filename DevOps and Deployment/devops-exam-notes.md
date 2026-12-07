---
tags: [devops, git, docker, cicd, github-actions, nginx, exam-prep]
created: 2026-09-28
aliases: [DevOps Notes, DevOps Exam]
---

# 🚀 DevOps Exam Notes (Units A, B, C)

> [!tip] How to use these notes
> Read each unit once, then revise using the **⚡ Quick Revision** and **📝 Exam Questions** boxes at the end of each unit. Tables and definitions are written so you can copy them straight into an answer.

## 📚 Table of Contents
- [[#UNIT A — Introduction to DevOps & Version Control]]
- [[#UNIT B — Containerization & Docker]]
- [[#UNIT C — CI/CD & Deployment]]
- [[#Final Cheat Sheet]]

---
---

# UNIT A — Introduction to DevOps & Version Control

## A1. Introduction to DevOps

### Definition
**DevOps** = **Dev**elopment + **Op**erations. It is a **culture, set of practices, and collection of tools** that brings software developers and IT operations teams together to **build, test, and release software faster, more reliably, and more frequently**.

> [!note] Exam-ready definition
> DevOps is a cultural and technical approach that unifies software development (Dev) and IT operations (Ops) through collaboration, automation, continuous feedback, and monitoring, so that software can be delivered rapidly and reliably.

### Background
- Term popularized around **2009** (Patrick Debois, "DevOpsDays" in Belgium; talk "10+ Deploys per Day" at Velocity conference by Flickr engineers).
- Emerged because of the gap between **developers** (want to ship features fast) and **operations** (want stability and uptime).

### Traditional model (before DevOps)
```
Developers ──► write code ──► "throw over the wall" ──► Operations ──► deploy/run
   (want change)                                          (want stability)
```
- Silos between teams, blame culture ("it works on my machine").
- Manual deployments, long release cycles (months).
- Late discovery of bugs, slow feedback.

---

## A2. Need for DevOps

| Problem in traditional IT | How DevOps solves it |
|---|---|
| Silos between Dev and Ops | Shared ownership, collaboration |
| Slow releases (months) | Automation → releases in hours/minutes |
| Manual, error-prone deployments | CI/CD pipelines, Infrastructure as Code |
| Bugs found late (in production) | Automated testing early ("shift left") |
| "Works on my machine" | Containers, consistent environments |
| Slow recovery from failures | Monitoring, rollback, quick fixes |
| Poor visibility | Continuous monitoring & feedback |

### Benefits of DevOps
1. **Faster time to market** — frequent, small releases.
2. **Higher quality** — automated testing catches bugs early.
3. **Improved collaboration** and communication.
4. **Reliability & stability** — small changes = lower risk, easier rollback.
5. **Scalability & efficiency** — automation reduces manual work.
6. **Security** — DevSecOps integrates security into pipeline.
7. **Customer satisfaction** — faster feedback loop.

### DORA Metrics (how DevOps performance is measured)
| Metric | Meaning |
|---|---|
| **Deployment Frequency** | How often you deploy to production |
| **Lead Time for Changes** | Time from code commit → running in production |
| **Change Failure Rate** | % of deployments causing failure |
| **Mean Time To Recovery (MTTR)** | How fast you restore service after failure |

---

## A3. DevOps Principles & Culture

### Core Principles
1. **Collaboration & communication** – break down silos.
2. **Automation** – automate build, test, deploy, infrastructure.
3. **Continuous Integration / Continuous Delivery** – integrate and release often.
4. **Continuous feedback & monitoring** – learn from production quickly.
5. **Infrastructure as Code (IaC)** – manage servers via code (Terraform, Ansible).
6. **Version control everything** – code, configs, infra.
7. **Shift-left** – test and secure as early as possible.
8. **Fail fast, recover fast** – small changes, quick rollback.
9. **Continuous improvement (Kaizen)**.

### CALMS Framework (very common exam answer)
| Letter | Meaning     | Explanation                                   |     |
| ------ | ----------- | --------------------------------------------- | --- |
| **C**  | Culture     | Shared responsibility, trust, no blame        |     |
| **A**  | Automation  | Automate repetitive tasks (build/test/deploy) |     |
| **L**  | Lean        | Small batches, eliminate waste, fast flow     |     |
| **M**  | Measurement | Metrics, monitoring, data-driven decisions    |     |
| **S**  | Sharing     | Share knowledge, tools, feedback across teams |     |

### The Three Ways (from *The Phoenix Project*)
1. **Flow** – speed up delivery from Dev → Ops → customer.
2. **Feedback** – fast feedback from production back to Dev.
3. **Continual learning & experimentation** – blameless culture, learn from failures.

### DevOps Culture
- "**You build it, you run it**" — developers share responsibility for production.
- **Blameless post-mortems** – focus on fixing the process, not blaming people.
- Cross-functional teams; trust and transparency.

---

## A4. DevOps Lifecycle

The lifecycle is often shown as an **infinity (∞) loop** — a continuous cycle with no end.

```mermaid
flowchart LR
    Plan --> Code --> Build --> Test --> Release --> Deploy --> Operate --> Monitor --> Plan
```

| Phase       | What happens                                 | Example Tools                             |
| ----------- | -------------------------------------------- | ----------------------------------------- |
| **Plan**    | Requirements, backlog, sprint planning       | Jira, Trello, Azure Boards                |
| **Code**    | Write code, version control, code review     | Git, GitHub, GitLab, VS Code              |
| **Build**   | Compile, package, create artifacts/images    | Maven, Gradle, npm, Docker                |
| **Test**    | Automated unit/integration/UI/security tests | JUnit, Selenium, pytest, SonarQube        |
| **Release** | Approve & prepare version for deployment     | Jenkins, GitHub Actions, GitLab CI        |
| **Deploy**  | Push to servers/cloud/containers             | Docker, Kubernetes, Ansible, Terraform    |
| **Operate** | Run and manage in production, configuration  | Linux, Kubernetes, Nginx                  |
| **Monitor** | Track performance, logs, errors, feedback    | Prometheus, Grafana, ELK, Nagios, Datadog |

> [!tip] Memory trick
> **P**eople **C**an **B**uild **T**hings **R**eally **D**eeply **O**ver **M**onths → Plan, Code, Build, Test, Release, Deploy, Operate, Monitor.

---

## A5. CI, Continuous Delivery, Continuous Deployment

### Continuous Integration (CI)
- Developers **merge code into a shared repository frequently** (multiple times a day).
- Each merge triggers an **automated build and automated tests**.
- Goal: detect integration bugs **early**.
- Tools: Jenkins, GitHub Actions, GitLab CI, CircleCI, Travis CI.

**CI flow:** `Commit → Push → Build → Unit Tests → Report (pass/fail)`

### Continuous Delivery (CD)
- Extension of CI: code is **automatically built, tested, and prepared for release** — always in a **deployable state**.
- Deployment to production requires a **manual approval** ("push a button").

### Continuous Deployment (CD)
- Goes one step further: **every change that passes all tests is automatically deployed to production** — **no human approval**.
- Requires very strong automated testing & monitoring.

### Comparison Table (⭐ high-probability exam question)

| Feature | Continuous Integration | Continuous Delivery | Continuous Deployment |
|---|---|---|---|
| Focus | Merge & test code often | Keep code always releasable | Auto-release to production |
| Automated build & test | ✅ | ✅ | ✅ |
| Auto-deploy to staging | ❌ (not necessarily) | ✅ | ✅ |
| Deploy to production | ❌ | **Manual approval** | **Fully automatic** |
| Human intervention | — | Yes (at release) | None |
| Risk/Requirement | Low | Medium | High (needs excellent tests) |

```mermaid
flowchart LR
    A[Code Commit] --> B[Build] --> C[Test] --> D[Staging]
    D -->|Manual approval| E[Production]:::delivery
    D -->|Automatic| F[Production]:::deployment
    classDef delivery fill:#fde68a
    classDef deployment fill:#a7f3d0
```
*(Yellow = Continuous Delivery, Green = Continuous Deployment)*

---

## A6. DevOps and Agile

### Agile
- A **software development methodology** based on **iterative, incremental** development in short cycles (**sprints**, 1–4 weeks). Frameworks: Scrum, Kanban, XP.
- Values (Agile Manifesto): individuals & interactions, working software, customer collaboration, responding to change.
- Focus: **development team + customer** collaboration.

### DevOps
- Extends agile principles **beyond development into operations** — i.e. how to *deliver and run* the software.

### Comparison

| Aspect        | Agile                                    | DevOps                                          |
| ------------- | ---------------------------------------- | ----------------------------------------------- |
| Focus         | Software **development** process         | **Development + Operations** (entire delivery)  |
| Goal          | Respond quickly to changing requirements | Deliver & operate software quickly and reliably |
| Teams         | Developers, testers, product owner       | Developers + Operations + QA + Security         |
| Cycle         | Sprints (1–4 weeks)                      | Continuous (multiple deploys/day)               |
| Feedback from | Customers                                | Customers **and** production monitoring         |
| Practices     | Scrum, Kanban, user stories              | CI/CD, IaC, monitoring, automation              |
| Documentation | Working software over docs               | Automation and code as documentation            |
| Tools         | Jira, Trello                             | Git, Jenkins, Docker, Kubernetes                |

> [!note] Relationship
> Agile and DevOps are **complementary**. Agile speeds up *development*; DevOps ensures that what Agile produces reaches users *quickly and safely*. Together: Agile builds the right thing; DevOps delivers it right.

### Waterfall vs Agile vs DevOps (quick view)
- **Waterfall**: sequential phases, long releases, changes are costly.
- **Agile**: iterative, short sprints, but ops handoff still slow.
- **DevOps**: continuous flow all the way to production and back.

---

## A7. Introduction to Version Control

**Version Control System (VCS)** = a system that **records changes to files over time** so you can recall specific versions later, collaborate, and revert mistakes.

### Why version control?
- Track **history** (who changed what, when, why).
- **Collaboration** — many developers, same codebase.
- **Branching** — work on features in isolation.
- **Backup & recovery** — revert to any earlier version.
- **Traceability** and audit.

### Types of VCS
| Type | Description | Example |
|---|---|---|
| **Local VCS** | Versions stored locally on one machine | RCS |
| **Centralized (CVCS)** | Single central server holds repository; clients check out files | SVN, CVS, Perforce |
| **Distributed (DVCS)** | **Every developer has a full copy** of the repo including history | **Git**, Mercurial |

### Centralized vs Distributed
| Aspect | Centralized | Distributed (Git) |
|---|---|---|
| Repository | One central server | Full copy on every machine |
| Offline work | Limited | Full (commit, branch, log offline) |
| Speed | Slower (network) | Fast (local operations) |
| Single point of failure | Yes (server) | No |
| Branching | Heavy | Lightweight & cheap |

---

## A8. Git

**Git** = a free, open-source **distributed version control system** created by **Linus Torvalds in 2005** (for Linux kernel development).

### Git vs GitHub (⭐ classic question)
| Git | GitHub |
|---|---|
| Version control **tool** (software) | **Cloud hosting platform** for Git repositories |
| Runs locally on your computer | Web-based service (owned by Microsoft) |
| Command line | Web UI + extra features (PRs, Issues, Actions) |
| Alternatives: Mercurial, SVN | Alternatives: GitLab, Bitbucket |

### Git's Three Areas / States (⭐ very important)

```
 Working Directory  ──git add──►  Staging Area (Index)  ──git commit──►  Local Repository  ──git push──►  Remote Repository
   (your files)                   (files ready to commit)                    (.git directory)                  (GitHub)
        ◄───────────────────────────────── git pull / git fetch ──────────────────────────────────────────────┘
```

File states: **Untracked → Modified → Staged → Committed**.

### Installation & first-time setup (Ubuntu)
```bash
sudo apt update
sudo apt install git -y
git --version

git config --global user.name  "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --list                     # view all configs
```

### Essential Git commands

#### Create / get a repository
```bash
git init                              # create new local repo (creates hidden .git folder)
git clone <url>                       # copy a remote repo to local machine
git clone https://github.com/user/repo.git
```

#### Check state
```bash
git status                            # what's modified/staged/untracked
git log                               # commit history
git log --oneline --graph --all       # compact visual history
git diff                              # unstaged changes
git diff --staged                     # staged changes
git show <commit-id>                  # details of one commit
```

#### Stage & commit
```bash
git add file.txt                      # stage one file
git add .                             # stage all changes
git commit -m "Add login feature"     # save snapshot with message
git commit -am "Fix bug"              # stage tracked files + commit
git commit --amend                    # edit the last commit
```

#### Remote operations
```bash
git remote add origin <url>           # link local repo to remote
git remote -v                         # list remotes
git push -u origin main               # push & set upstream
git push                              # push (after upstream set)
git pull                              # fetch + merge from remote
git fetch                             # download changes, do NOT merge
```

#### Undoing things
```bash
git restore file.txt                  # discard unstaged changes in file
git restore --staged file.txt         # unstage a file
git reset --soft HEAD~1               # undo last commit, keep changes staged
git reset --mixed HEAD~1              # undo commit, keep changes unstaged (default)
git reset --hard HEAD~1               # undo commit AND delete changes (dangerous!)
git revert <commit-id>                # create NEW commit that undoes a commit (safe for shared history)
```

> [!warning] reset vs revert
> **reset** rewrites history (moves the branch pointer back) — don't use on shared/pushed commits.
> **revert** adds a new commit that reverses changes — safe for shared branches.

#### Stash (temporarily shelve work)
```bash
git stash                             # save uncommitted changes, clean working dir
git stash list
git stash pop                         # re-apply latest stash and remove it
git stash apply                       # re-apply, keep stash
```

#### Tags (mark releases)
```bash
git tag v1.0
git tag -a v1.0 -m "Release 1.0"      # annotated tag
git push origin v1.0
```

### .gitignore
Tells Git which files to **not track** (secrets, build output, dependencies).
```
node_modules/
.env
*.log
dist/
__pycache__/
```

### How Git works internally (bonus for high marks)
- Git stores **snapshots**, not differences.
- Everything is stored as **objects** in `.git/objects`, identified by **SHA-1 hash**:
  - **blob** – file contents
  - **tree** – directory structure
  - **commit** – snapshot + author + message + parent pointer
  - **tag** – named pointer to a commit
- **HEAD** = pointer to the current branch/commit.
- **Branch** = just a lightweight movable pointer to a commit.

---

## A9. GitHub

**GitHub** is a web-based platform that hosts Git repositories in the cloud and adds collaboration features.

### Key GitHub features
| Feature | Purpose |
|---|---|
| **Repository** | Project storage |
| **Fork** | Personal copy of someone else's repo (on GitHub) |
| **Clone** | Download a repo to your local machine |
| **Pull Request (PR)** | Propose changes; enables review before merging |
| **Issues** | Track bugs, tasks, feature requests |
| **Actions** | CI/CD automation |
| **Projects** | Kanban boards |
| **Wiki / README** | Documentation |
| **Releases** | Package tagged versions |
| **Branch protection** | Require reviews/tests before merge |

### Connecting local Git with GitHub
```bash
# Option 1: HTTPS (uses Personal Access Token as password)
git remote add origin https://github.com/username/repo.git

# Option 2: SSH (recommended)
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub          # copy this into GitHub → Settings → SSH keys
ssh -T git@github.com              # test connection
git remote add origin git@github.com:username/repo.git
```

### First push workflow
```bash
mkdir myproject && cd myproject
git init
echo "# My Project" > README.md
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin git@github.com:username/myproject.git
git push -u origin main
```

---

## A10. Repositories, Commits, Branches, Merging

### Repository (repo)
A **project folder tracked by Git**, containing all files plus complete history (in hidden `.git` directory).
- **Local repo** – on your machine. **Remote repo** – on GitHub/GitLab (usually named `origin`).

### Commit
A **snapshot** of the project at a point in time, with:
- unique **SHA hash**, **author**, **timestamp**, **message**, **pointer to parent** commit.

> [!tip] Good commit messages
> - Short summary (≤50 chars), imperative mood: "Add login validation", not "added stuff".
> - Commit small, logical, atomic changes.
> - Conventional style: `feat: ...`, `fix: ...`, `docs: ...`, `refactor: ...`.

### Branches
A **branch** is an independent line of development — a movable pointer to a commit. Default branch: `main` (formerly `master`).

**Why branch?** Develop features/bug fixes in isolation without breaking `main`.

```bash
git branch                       # list branches
git branch feature-login         # create branch
git checkout feature-login       # switch (older)
git switch feature-login         # switch (modern)
git switch -c feature-login      # create + switch
git branch -d feature-login      # delete (merged)
git branch -D feature-login      # force delete
git push origin feature-login    # publish branch
```

```
main:      A───B───C───────────G  (merge commit)
                    \         /
feature:             D───E───F
```

### Merging
Combines changes from one branch into another.

```bash
git switch main
git merge feature-login
```

#### Types of merge
| Type | When | Result |
|---|---|---|
| **Fast-forward** | `main` has no new commits since branch was created | Pointer just moves forward; linear history, no merge commit |
| **Three-way (recursive)** | Both branches have diverged | Creates a **new merge commit** with two parents |
| **Squash merge** | `git merge --squash` | All branch commits combined into one commit |

#### Merge conflicts
Happen when **the same lines** in the same file are changed differently in both branches.

Git marks the file:
```
<<<<<<< HEAD
your current branch's version
=======
incoming branch's version
>>>>>>> feature-login
```
**Resolve:** edit file to keep desired code → remove markers → `git add file` → `git commit`.
Abort a merge: `git merge --abort`.

#### Merge vs Rebase
| Merge | Rebase |
|---|---|
| Preserves history, adds merge commit | Rewrites history, makes it linear |
| Safe for shared branches | **Never rebase shared/public branches** |
| `git merge feature` | `git rebase main` (from feature branch) |

---

## A11. Basic Collaboration

### Typical GitHub collaboration workflow (Feature Branch + Pull Request)
```
1. git clone <repo>                       # get project
2. git switch -c feature/login            # create feature branch
3. ...code changes...
4. git add . && git commit -m "feat: add login"
5. git push -u origin feature/login       # push branch
6. Open Pull Request on GitHub            # request review
7. Reviewers comment → you push fixes
8. CI checks pass ✅ + approval ✅
9. Merge PR into main                     # merge/squash/rebase
10. git switch main && git pull           # update local main
11. git branch -d feature/login           # cleanup
```

### Fork & Pull Request model (open source)
1. **Fork** the repo on GitHub → 2. **Clone** your fork → 3. Add original as `upstream`:
```bash
git remote add upstream https://github.com/original/repo.git
git fetch upstream
git merge upstream/main
```
4. Make changes on a branch → 5. Push to your fork → 6. Open PR to the original repo.

### Branching strategies
| Strategy | Description |
|---|---|
| **Git Flow** | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` — structured, for scheduled releases |
| **GitHub Flow** | `main` always deployable; short-lived feature branches + PRs — simple, good for CI/CD |
| **Trunk-based** | Everyone commits to `main`/trunk in small frequent changes; feature flags — best for CD |

### Collaboration best practices
- Pull frequently (`git pull`) to stay in sync.
- Small, focused PRs; meaningful descriptions.
- **Code review** before merge; **branch protection** (require approvals & passing checks).
- Never commit secrets (`.env`, keys).
- Use Issues to track work; link PRs (`Fixes #12`).

### `git fetch` vs `git pull`
- `git fetch` – downloads remote changes but **does not** modify your working files.
- `git pull` = `git fetch` + `git merge` (updates your current branch).

---

## ⚡ Unit A — Quick Revision
- DevOps = Dev + Ops; culture + automation + collaboration; **CALMS**.
- Lifecycle: **Plan → Code → Build → Test → Release → Deploy → Operate → Monitor**.
- **CI** = merge often + auto build/test. **Delivery** = always deployable, manual release. **Deployment** = auto release.
- Agile = development methodology; DevOps = dev + ops delivery. Complementary.
- Git = distributed VCS (local tool); GitHub = hosting platform.
- Git areas: Working dir → Staging → Local repo → Remote.
- Core cmds: `init clone add commit status log branch switch merge push pull fetch`.
- Merge types: fast-forward, three-way, squash. Conflicts resolved manually.
- `reset` rewrites history; `revert` creates new undo commit.

## 📝 Unit A — Likely Exam Questions
1. Define DevOps. Explain need and benefits of DevOps.
2. Explain the DevOps lifecycle with tools used at each phase.
3. Differentiate CI, Continuous Delivery, and Continuous Deployment.
4. Compare Agile and DevOps.
5. Explain CALMS / DevOps principles and culture.
6. What is version control? Compare centralized vs distributed.
7. Differentiate Git and GitHub. Explain Git's three areas.
8. Explain branching and merging. What is a merge conflict and how is it resolved?
9. Explain the GitHub collaboration workflow (fork, clone, PR).
10. Difference between `git fetch` and `git pull`; `git reset` and `git revert`; merge vs rebase.

---
---

# UNIT B — Containerization & Docker

## B1. Introduction to Containerization

### The problem
> "It works on my machine!" — apps behave differently across environments because of different OS, library versions, and configurations.

### Containerization
**Containerization** = packaging an application **along with all its dependencies** (code, runtime, libraries, config) into a single, lightweight, portable unit called a **container** that runs consistently anywhere.

### Benefits
- **Portability** — "build once, run anywhere".
- **Consistency** across dev/test/prod.
- **Lightweight & fast** — start in seconds (share host kernel).
- **Isolation** — each container has its own filesystem, network, processes.
- **Efficient resource use** — many containers per host.
- **Scalability** & microservices friendly.
- **Faster CI/CD**.

### How containers work (Linux kernel features)
| Feature | Role |
|---|---|
| **Namespaces** | Isolation — PID, NET, MNT, UTS, IPC, USER |
| **cgroups** (control groups) | Limit/allocate CPU, memory, I/O |
| **Union filesystem (OverlayFS)** | Layered images |

---

## B2. Containers vs Virtual Machines (⭐)

```
 Virtual Machines                          Containers
┌────────┬────────┬────────┐          ┌────────┬────────┬────────┐
│ App A  │ App B  │ App C  │          │ App A  │ App B  │ App C  │
│ Bins/  │ Bins/  │ Bins/  │          │ Bins/  │ Bins/  │ Bins/  │
│ Libs   │ Libs   │ Libs   │          │ Libs   │ Libs   │ Libs   │
│Guest OS│Guest OS│Guest OS│          └────────┴────────┴────────┘
├────────┴────────┴────────┤          ┌──────────────────────────┐
│       Hypervisor         │          │      Docker Engine       │
├──────────────────────────┤          ├──────────────────────────┤
│       Host OS            │          │        Host OS           │
├──────────────────────────┤          ├──────────────────────────┤
│       Hardware           │          │        Hardware          │
└──────────────────────────┘          └──────────────────────────┘
```

| Aspect | Virtual Machine | Container |
|---|---|---|
| Virtualization level | **Hardware** (hypervisor) | **OS level** (shares host kernel) |
| Guest OS | Full OS per VM | No guest OS — shares host kernel |
| Size | GBs | MBs |
| Startup time | Minutes | Seconds/milliseconds |
| Performance | Overhead | Near-native |
| Isolation | Strong (separate kernels) | Process-level (weaker; shared kernel) |
| Portability | Moderate | High |
| Resource usage | Heavy | Light |
| Examples | VMware, VirtualBox, KVM, Hyper-V | Docker, Podman, containerd |

> [!note] When to use which
> **VMs**: need different OS kernels, stronger isolation. **Containers**: microservices, fast scaling, CI/CD, consistent app packaging.

---

## B3. Docker Architecture (⭐)

**Docker** = open-source platform to build, ship, and run containers.

```
┌──────────────┐   REST API    ┌────────────────────────────┐        ┌────────────┐
│ Docker Client│ ────────────► │ Docker Host                │ ◄────► │  Registry  │
│  (docker CLI)│               │  ┌──────────────────────┐  │  pull/ │ (Docker Hub│
└──────────────┘               │  │ Docker Daemon (dockerd)│ │  push  │  GHCR, ECR)│
 docker build                  │  └─────────┬────────────┘  │        └────────────┘
 docker pull                   │   Images   │  Containers   │
 docker run                    │   Networks │  Volumes      │
                               └────────────────────────────┘
```

### Components
| Component | Description |
|---|---|
| **Docker Client** | CLI (`docker`) that sends commands to the daemon via REST API |
| **Docker Daemon (`dockerd`)** | Background service that builds, runs, manages images/containers/networks/volumes |
| **Docker Images** | Read-only templates used to create containers |
| **Docker Containers** | Runnable instances of images |
| **Docker Registry** | Storage for images (Docker Hub = default public registry) |
| **Docker Objects** | Images, containers, networks, volumes, plugins |
| **containerd / runc** | Low-level runtimes that actually create/run the containers |

### What happens on `docker run nginx`?
1. Client sends command to daemon.
2. Daemon checks local cache for image `nginx`.
3. If missing → **pulls** from registry (Docker Hub).
4. Daemon **creates** container (writable layer, network, etc.).
5. Daemon **starts** container process.

---

## B4. Docker Images and Containers

### Docker Image
- **Read-only template** with instructions for creating a container.
- Built from a **Dockerfile**; composed of **stacked layers**.
- Identified by `repository:tag` (e.g. `nginx:1.25`, `ubuntu:22.04`) and an image ID (SHA256).
- Default tag is `latest`.

### Docker Container
- **Running instance** of an image (Image : Container = Class : Object).
- Image layers (read-only) + a thin **writable container layer** on top.
- **Ephemeral** — data in writable layer is lost when container is removed.

### Layers & caching
```
┌───────────────────────────┐
│ Writable container layer  │  ← container (read/write)
├───────────────────────────┤
│ COPY app/ /app            │  ← image layers (read-only)
│ RUN npm install           │
│ FROM node:18-alpine       │
└───────────────────────────┘
```
- Each Dockerfile instruction = one layer.
- Layers are **cached**; unchanged layers are reused → fast rebuilds & shared storage.
- If one layer changes, all layers **after** it are rebuilt.

### Container lifecycle
```
create → start → running → pause/unpause → stop → (restart) → remove
```
States: `created`, `running`, `paused`, `exited`, `dead`.

---

## B5. Docker Commands (Detailed)

### Image commands
```bash
docker pull nginx:latest              # download image
docker images                         # list images  (= docker image ls)
docker build -t myapp:1.0 .           # build image from Dockerfile
docker tag myapp:1.0 user/myapp:1.0   # add tag/alias
docker push user/myapp:1.0            # upload to registry
docker rmi <image>                    # remove image
docker history <image>                # show layers
docker inspect <image>                # metadata (JSON)
docker search nginx                   # search Docker Hub
docker save -o app.tar myapp:1.0      # export image to tar
docker load -i app.tar                # import image from tar
```

### Container commands
```bash
docker run nginx                      # create + start
docker run -d nginx                   # detached (background)
docker run -it ubuntu bash            # interactive terminal
docker run --name web -d nginx        # custom name
docker run --rm alpine echo hi        # auto-remove after exit
docker run -d -p 8080:80 nginx        # port mapping
docker run -e MY_VAR=value alpine env # env variable
docker run -v mydata:/data alpine     # volume
docker run --restart unless-stopped -d nginx

docker ps                             # running containers
docker ps -a                          # all containers (incl. stopped)
docker start <name>                   # start stopped container
docker stop <name>                    # graceful stop (SIGTERM → SIGKILL)
docker restart <name>
docker kill <name>                    # immediate SIGKILL
docker pause <name> / docker unpause <name>
docker rm <name>                      # remove stopped container
docker rm -f <name>                   # force remove running container

docker exec -it <name> bash           # shell inside running container
docker logs <name>                    # show logs
docker logs -f <name>                 # follow logs
docker top <name>                     # processes inside
docker stats                          # live CPU/memory usage
docker inspect <name>                 # full details (IP, mounts, env)
docker cp file.txt <name>:/tmp/       # copy files host ⇄ container
docker commit <name> newimage:tag     # create image from container
```

### System/cleanup commands
```bash
docker info                           # system info
docker version
docker system df                      # disk usage
docker container prune                # remove stopped containers
docker image prune -a                 # remove unused images
docker volume prune
docker network prune
docker system prune -a --volumes      # remove everything unused
```

### `docker run` vs `docker start` vs `docker exec`
| Command        | Purpose                                                 |
| -------------- | ------------------------------------------------------- |
| `docker run`   | Creates a **new** container from an image and starts it |
| `docker start` | Starts an **existing stopped** container                |
| `docker exec`  | Runs a command **inside an already running** container  |

### `-d`, `-i`, `-t` flags
- `-d` detached (background); `-i` keep STDIN open; `-t` allocate pseudo-terminal; `-it` combo for interactive shell.

---

## B6. Dockerfiles

A **Dockerfile** is a plain text file (named exactly `Dockerfile`, no extension) containing **step-by-step instructions** to build an image automatically.

### Common instructions
| Instruction | Purpose |
|---|---|
| `FROM` | Base image (first instruction) |
| `WORKDIR` | Set working directory |
| `COPY` | Copy files from host → image |
| `ADD` | Like COPY + can fetch URLs and auto-extract tar |
| `RUN` | Execute command **at build time** (creates layer) |
| `CMD` | Default command **at container start** (overridable) |
| `ENTRYPOINT` | Fixed executable of container (args appended) |
| `ENV` | Set environment variable (build + runtime) |
| `ARG` | Build-time variable only |
| `EXPOSE` | Document the port the app listens on |
| `VOLUME` | Declare mount point for persistent data |
| `USER` | Run as non-root user |
| `LABEL` | Metadata |
| `HEALTHCHECK` | Command to check container health |

### Example 1: Node.js app
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 3000
ENV NODE_ENV=production
CMD ["node", "server.js"]
```

### Example 2: Python Flask app
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

### Example 3: Static site with Nginx
```dockerfile
FROM nginx:alpine
COPY ./html /usr/share/nginx/html
EXPOSE 80
```

### CMD vs ENTRYPOINT (⭐)
| CMD | ENTRYPOINT |
|---|---|
| Default command/args | Fixed executable |
| Entirely replaced by `docker run image <cmd>` | `docker run` args are **appended** |
| Only last CMD counts | Only last ENTRYPOINT counts |

```dockerfile
ENTRYPOINT ["ping"]
CMD ["localhost"]
# docker run img            → ping localhost
# docker run img google.com → ping google.com
```

### RUN vs CMD
- `RUN` executes **while building** the image; result saved in a layer.
- `CMD` executes **when container starts**; not stored as layer content.

### COPY vs ADD
Prefer `COPY` (simple, predictable). Use `ADD` only for auto-extracting local tar archives or remote URLs.

### Shell form vs Exec form
```dockerfile
CMD node server.js            # shell form (runs via /bin/sh -c)
CMD ["node", "server.js"]     # exec form (preferred — proper signal handling)
```

### Multi-stage build (smaller images)
```dockerfile
# Stage 1: build
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: runtime
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
```
Final image contains only build output, not Node/toolchain → much smaller.

### .dockerignore
Excludes files from build context (like .gitignore):
```
node_modules
.git
.env
*.log
Dockerfile
```

### Dockerfile best practices
1. Small base images (`alpine`, `slim`).
2. Put rarely-changing steps first (better cache usage) — copy dependency files before source code.
3. Combine related `RUN` commands with `&&` to reduce layers.
4. Use `.dockerignore`.
5. Run as **non-root** (`USER`).
6. One process per container.
7. Pin versions; avoid `latest` in production.
8. Never put secrets in the image.
9. Use multi-stage builds.

---

## B7. Building and Running Containers

### Full workflow example (Node app)
```bash
# 1. Project files: server.js, package.json, Dockerfile
# 2. Build image  (-t = tag, . = build context)
docker build -t my-node-app:1.0 .

# 3. Verify
docker images

# 4. Run container (detached, port mapped, named)
docker run -d --name webapp -p 3000:3000 my-node-app:1.0

# 5. Test
curl http://localhost:3000

# 6. Inspect
docker ps
docker logs -f webapp
docker exec -it webapp sh

# 7. Stop & clean
docker stop webapp
docker rm webapp
docker rmi my-node-app:1.0
```

### Build options
```bash
docker build -t name:tag .                 # default Dockerfile
docker build -f Dockerfile.dev -t app:dev .   # different Dockerfile
docker build --no-cache -t app .           # ignore cache
docker build --build-arg VERSION=2 -t app .   # pass ARG
```

---

## B8. Port Mapping

Containers have their own network namespace, so their ports are **not reachable from outside by default**. **Port mapping (publishing)** forwards a **host port → container port**.

```bash
docker run -d -p 8080:80 nginx
#             host:container
```
- Access at `http://localhost:8080` → routed to container's port 80.

### Variants
```bash
-p 8080:80                 # host 8080 → container 80
-p 127.0.0.1:8080:80       # bind only to localhost
-p 8080:80/udp             # UDP port
-p 3000-3005:3000-3005     # range
-p 80                      # random host port → container 80
-P                         # publish ALL EXPOSEd ports to random host ports
```
```bash
docker port <container>    # show mappings
```

> [!warning] EXPOSE ≠ publish
> `EXPOSE` in Dockerfile is just **documentation**. Actual publishing is done with `-p` (or `ports:` in Compose).

---

## B9. Environment Variables

Used to pass **configuration** (DB URLs, modes, API keys) into containers without changing the image.

### In `docker run`
```bash
docker run -e DB_HOST=localhost -e DB_PORT=5432 myapp
docker run -e DB_PASSWORD myapp                 # takes value from host env
docker run --env-file .env myapp                # load from file
```
`.env` file:
```
DB_HOST=db
DB_USER=admin
DB_PASS=secret
```

### In Dockerfile
```dockerfile
ENV APP_ENV=production        # available at build & runtime
ARG VERSION=1.0               # build-time only
```

### ENV vs ARG
| ENV | ARG |
|---|---|
| Available at build **and** runtime | Available only at **build** time |
| Persisted in image & container | Not in running container |
| Override with `-e` at run | Override with `--build-arg` at build |

### In Docker Compose
```yaml
services:
  app:
    image: myapp
    environment:
      - NODE_ENV=production
      - DB_HOST=db
    env_file:
      - .env
```

### View
```bash
docker exec myapp env
docker inspect myapp | grep -A10 Env
```

> [!warning] Secrets
> Don't hardcode passwords in Dockerfile/images. Use env vars at runtime, Docker/Swarm secrets, or a secrets manager. Add `.env` to `.gitignore`.

---

## B10. Docker Volumes

Container filesystems are **ephemeral**. **Volumes** provide **persistent storage** outside the container's lifecycle.

### Three types
| Type | Description | Command | Use case |
|---|---|---|---|
| **Named volume** | Managed by Docker in `/var/lib/docker/volumes/` | `-v mydata:/data` | Databases, persistent app data |
| **Bind mount** | Maps specific **host path** into container | `-v /host/path:/container/path` | Local dev, live code reload |
| **tmpfs mount** | In host **memory** only | `--tmpfs /tmp` | Temporary/sensitive data |

### Commands
```bash
docker volume create mydata
docker volume ls
docker volume inspect mydata
docker volume rm mydata
docker volume prune

# use named volume
docker run -d --name db -v pgdata:/var/lib/postgresql/data -e POSTGRES_PASSWORD=pass postgres

# bind mount (current dir → /app)
docker run -d -v $(pwd):/app node:18

# read-only mount
docker run -v mydata:/data:ro alpine
```

### Demo: proving persistence
```bash
docker run -it --name c1 -v myvol:/data alpine sh
/ # echo "hello" > /data/file.txt
/ # exit
docker rm c1                                   # container gone
docker run --rm -v myvol:/data alpine cat /data/file.txt   # prints "hello" ✅
```

### Volume vs Bind mount
| Volume | Bind mount |
|---|---|
| Managed by Docker | Managed by you (host path) |
| Portable, easier backup | Depends on host directory structure |
| Works on any host | Host-specific |
| Preferred for production | Preferred for development |

---

## B11. Docker Networks

Networking lets containers talk to **each other**, the **host**, and the **internet**.

### Network drivers
| Driver | Description |
|---|---|
| **bridge** (default) | Private internal network on the host; containers communicate via it. Default for standalone containers |
| **host** | Container shares host's network stack (no isolation, no port mapping needed) |
| **none** | No networking |
| **overlay** | Multi-host networking (Docker Swarm/K8s) |
| **macvlan** | Container gets its own MAC address on the physical network |

### Commands
```bash
docker network ls
docker network create mynet
docker network inspect mynet
docker network connect mynet container1
docker network disconnect mynet container1
docker network rm mynet

docker run -d --name c1 --network mynet nginx
docker run --network host nginx
```

### Default bridge vs user-defined bridge (⭐)
| Default `bridge` | User-defined bridge |
|---|---|
| Containers reach each other by **IP only** | **Automatic DNS** — reach by container name |
| Less isolation | Better isolation |
| Legacy `--link` needed | Attach/detach on the fly |

### Demo: containers talking by name
```bash
docker network create appnet
docker run -d --name web --network appnet nginx
docker run -it --rm --network appnet alpine sh
/ # ping web              # resolves by name ✅
/ # wget -qO- http://web
```

### Typical app pattern
```
[Browser] ──8080──► [web/backend container] ──appnet──► [db container]
                     (port published)                    (NOT published; internal only)
```
Only publish ports that need outside access; keep DB internal.

---

## B12. Docker Compose

**Docker Compose** = tool to **define and run multi-container applications** using a single YAML file (`docker-compose.yml` / `compose.yaml`). One command starts the whole stack.

### Why Compose?
Without it you'd type many long `docker run` commands (network, volumes, env, ports) for each container. Compose makes this **declarative, repeatable, version-controlled**.

### Example: Web app + Database + Redis
```yaml
services:
  web:
    build: .                       # build from local Dockerfile
    ports:
      - "3000:3000"
    environment:
      - DB_HOST=db
      - REDIS_HOST=cache
    depends_on:
      - db
      - cache
    networks:
      - appnet
    restart: unless-stopped

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: mydb
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - appnet

  cache:
    image: redis:alpine
    networks:
      - appnet

volumes:
  pgdata:

networks:
  appnet:
```
- Services can reach each other by **service name** (`db`, `cache`) — Compose creates a shared network automatically.

### Compose commands
```bash
docker compose up                # create & start all services
docker compose up -d             # detached
docker compose up --build        # rebuild images first
docker compose down              # stop & remove containers + networks
docker compose down -v           # also remove volumes
docker compose ps                # list services
docker compose logs -f [service]
docker compose exec web bash
docker compose build
docker compose pull              # pull latest images
docker compose stop / start / restart
docker compose config            # validate & show final config
```

### Key Compose keys
| Key | Meaning |
|---|---|
| `image` | Use prebuilt image |
| `build` | Build from Dockerfile |
| `ports` | Port mappings |
| `environment` / `env_file` | Env variables |
| `volumes` | Mounts |
| `networks` | Networks |
| `depends_on` | Startup order (doesn't wait for readiness!) |
| `restart` | Restart policy (`no`, `always`, `on-failure`, `unless-stopped`) |
| `command` / `entrypoint` | Override CMD/ENTRYPOINT |

> [!note] Compose vs Swarm/Kubernetes
> Compose is for **single-host** (dev/test/small deployments). For multi-host production orchestration use **Kubernetes** or **Docker Swarm**.

---

## B13. Container Registries

A **container registry** is a **storage & distribution service for Docker images**. A **repository** is a collection of related images (different tags) inside a registry.

```
Registry (Docker Hub)
 └── Repository: username/myapp
       ├── myapp:1.0
       ├── myapp:1.1
       └── myapp:latest
```

### Popular registries
| Registry | Notes |
|---|---|
| **Docker Hub** | Default public registry; free public repos |
| **GitHub Container Registry (GHCR)** | `ghcr.io`, integrated with GitHub Actions |
| **Amazon ECR** | AWS private registry |
| **Google Artifact/Container Registry** | GCP |
| **Azure Container Registry (ACR)** | Azure |
| **Harbor / self-hosted `registry:2`** | Private, on-prem |

### Image naming
```
[registry-host/][username-or-org/]repository[:tag]
docker.io/library/nginx:1.25        # (docker.io & library are defaults)
username/myapp:1.0                  # Docker Hub
ghcr.io/username/myapp:1.0          # GHCR
```

### Push / pull workflow
```bash
docker login                                   # authenticate (username + password/token)
docker build -t myapp:1.0 .
docker tag myapp:1.0 username/myapp:1.0        # must match registry naming
docker push username/myapp:1.0
docker pull username/myapp:1.0                 # from any machine
docker logout
```

### Run your own private registry
```bash
docker run -d -p 5000:5000 --name registry registry:2
docker tag myapp localhost:5000/myapp
docker push localhost:5000/myapp
```

> [!tip] Tagging strategy
> Avoid `latest` in production. Use semantic versions (`v1.2.3`) or git commit SHA for traceability.

> [!bug] Common push error
> `unauthorized: access token has insufficient scopes` → your Docker Hub **access token is read-only**. Generate a token with **Read & Write** permission and update it.

---

## ⚡ Unit B — Quick Revision
- Container = app + dependencies, shares host kernel; VM = full OS on hypervisor.
- Docker architecture: **Client → Daemon → (Images, Containers, Networks, Volumes) ↔ Registry**.
- Image = read-only template (layers); Container = running instance (+ writable layer).
- Dockerfile: `FROM, WORKDIR, COPY, RUN, ENV, EXPOSE, CMD/ENTRYPOINT`.
- Build: `docker build -t name:tag .` → Run: `docker run -d -p host:container --name x image`.
- Port mapping `-p HOST:CONTAINER`; EXPOSE is only documentation.
- Env vars: `-e`, `--env-file`, `ENV`, `ARG`.
- Volumes = persistence (named, bind, tmpfs). Networks: bridge (default), host, none, overlay.
- Compose = multi-container via YAML; `docker compose up -d`.
- Registry = image storage; `login → tag → push → pull`.

## 📝 Unit B — Likely Exam Questions
1. What is containerization? Compare containers and VMs.
2. Explain Docker architecture with a diagram.
3. Differentiate Docker image and container. Explain layers.
4. Explain Dockerfile instructions with an example; CMD vs ENTRYPOINT; RUN vs CMD; COPY vs ADD.
5. Write a Dockerfile for a sample app and list the commands to build and run it.
6. Explain port mapping and environment variables.
7. What are Docker volumes? Types and differences; why needed.
8. Explain Docker network drivers.
9. What is Docker Compose? Write a compose file for web + database.
10. What is a container registry? Explain push/pull workflow.

---
---

# UNIT C — CI/CD & Deployment

## C1. Introduction to CI/CD

**CI/CD** = **Continuous Integration / Continuous Delivery (or Deployment)** — the automation backbone of DevOps: a process that **automatically builds, tests, and delivers code changes** whenever developers push.

| Term | Meaning |
|---|---|
| **CI** | Developers merge code frequently; each push triggers automated build + tests |
| **CD (Delivery)** | Validated code automatically prepared/deployed to staging; production release is manual |
| **CD (Deployment)** | Every validated change automatically goes to production |

### Why CI/CD?
- **Catch bugs early** (fast feedback).
- **Eliminate manual, error-prone steps**.
- **Faster, more frequent releases**.
- **Consistent, repeatable** process.
- **Higher confidence**, easier rollback.
- Improves collaboration & code quality.

### Benefits vs. traditional
| Without CI/CD | With CI/CD |
|---|---|
| Manual builds/tests | Automated |
| Big-bang releases | Small frequent releases |
| Late bug discovery | Immediate feedback |
| "Integration hell" | Continuous integration |

---

## C2. CI/CD Pipeline

A **pipeline** is an **automated sequence of stages** that code passes through from commit to production.

```mermaid
flowchart LR
    A[Developer pushes code] --> B[Source / Trigger]
    B --> C[Build]
    C --> D[Automated Tests]
    D --> E[Package: Docker image]
    E --> F[Push to Registry]
    F --> G[Deploy to Staging]
    G --> H{Approval?}
    H -->|Yes| I[Deploy to Production]
    I --> J[Monitor]
```

### Pipeline stages
| Stage | Description |
|---|---|
| **1. Source** | Code commit/PR triggers pipeline |
| **2. Build** | Compile/install dependencies |
| **3. Test** | Unit, integration, lint, security scan |
| **4. Package** | Create artifact / Docker image |
| **5. Publish** | Push image/artifact to registry |
| **6. Deploy (staging)** | Release to test environment |
| **7. Acceptance/approval** | Manual or automatic gate |
| **8. Deploy (production)** | Release to users |
| **9. Monitor** | Logs, metrics, alerts, rollback |

### CI/CD tools
Jenkins, **GitHub Actions**, GitLab CI/CD, CircleCI, Travis CI, Azure DevOps, AWS CodePipeline, ArgoCD (GitOps).

### Key terms
- **Pipeline** – whole automated process. **Stage/Job** – group of tasks. **Step** – single task.
- **Artifact** – output of a build (jar, binary, Docker image). **Trigger** – event starting the pipeline.
- **Runner/Agent** – machine executing jobs. **Gate** – checkpoint that must pass.

---

## C3. Automated Build and Testing

### Automated build
Compile/package code automatically in a **clean, reproducible environment**.
| Language | Build tools |
|---|---|
| Java | Maven, Gradle |
| JavaScript | npm, yarn, webpack |
| Python | pip, poetry |
| Go/C# | go build, dotnet build |
| Any | **Docker build** |

### Types of automated tests
| Test type | Scope | Speed |
|---|---|---|
| **Unit tests** | Individual function/class | Very fast |
| **Integration tests** | Multiple components together (e.g. API + DB) | Medium |
| **End-to-end (E2E)/UI tests** | Whole app like a user | Slow |
| **Smoke tests** | Quick sanity check after deploy | Fast |
| **Regression tests** | Ensure old features still work | Varies |
| **Performance/load tests** | Speed & scalability | Slow |
| **Security tests (SAST/DAST)** | Vulnerabilities | Varies |
| **Static analysis / linting** | Code style/quality (ESLint, SonarQube) | Fast |

### Test pyramid
```
        /\        E2E / UI (few, slow)
       /  \
      /----\      Integration (some)
     /      \
    /--------\    Unit tests (many, fast)
```

### Testing tools
JUnit, pytest, Jest, Mocha, Selenium, Cypress, Postman/Newman, SonarQube, Trivy (container scanning).

### Why automate tests in the pipeline?
Fast feedback, consistency, blocks broken code from reaching main, enables frequent releases, and acts as a safety net for refactoring.

---

## C4. GitHub Actions (⭐ most practical)

**GitHub Actions** = GitHub's built-in **CI/CD and automation platform**. Workflows are defined in **YAML files** in `.github/workflows/` and run on GitHub-hosted (or self-hosted) runners.

### Core concepts
| Concept | Meaning |
|---|---|
| **Workflow** | Automated process defined in a YAML file (`.github/workflows/*.yml`) |
| **Event / Trigger** | What starts it: `push`, `pull_request`, `schedule` (cron), `workflow_dispatch` (manual), `release` |
| **Job** | A set of steps running on the same runner; jobs run **in parallel** by default |
| **Step** | Single task: a shell command (`run`) or a reusable **action** (`uses`) |
| **Action** | Reusable unit (e.g. `actions/checkout@v4`) from Marketplace |
| **Runner** | VM that executes jobs (`ubuntu-latest`, `windows-latest`, `macos-latest`, or self-hosted) |
| **Secrets** | Encrypted variables (`${{ secrets.NAME }}`) |
| **Artifacts** | Files produced by a job, shareable between jobs |

```
Event (push) ──► Workflow ──► Job(s) ──► Steps ──► Actions / commands   (on a Runner)
```

### Basic workflow syntax
```yaml
name: CI                          # workflow name

on:                               # triggers
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build:                          # job id
    runs-on: ubuntu-latest        # runner
    steps:
      - name: Checkout code       # step name
        uses: actions/checkout@v4 # use an action

      - name: Say hello
        run: echo "Hello, CI!"    # run shell command
```

### Example 1: CI for a Node.js app (build + test)
```yaml
name: Node CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 18
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build
```

### Example 2: Python CI
```yaml
name: Python CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install -r requirements.txt
      - run: pytest
```

### Matrix builds (test on multiple versions/OS)
```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
        node: [16, 18, 20]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
      - run: npm ci && npm test
```

### Job dependencies (`needs`)
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps: [...]

  deploy:
    needs: test               # runs only if 'test' succeeds
    runs-on: ubuntu-latest
    steps: [...]
```

### Useful features
| Feature | Example |
|---|---|
| **Conditions** | `if: github.ref == 'refs/heads/main'` |
| **Environment variables** | `env: NODE_ENV: production` |
| **Secrets** | `${{ secrets.DOCKERHUB_TOKEN }}` |
| **Contexts** | `${{ github.sha }}`, `${{ github.actor }}`, `${{ github.ref_name }}` |
| **Caching** | `actions/cache` or `cache: npm` in setup actions |
| **Artifacts** | `actions/upload-artifact@v4` / `download-artifact` |
| **Scheduled runs** | `on: schedule: - cron: "0 0 * * *"` |
| **Manual trigger** | `on: workflow_dispatch` |
| **Environments** | Add approval gates for production |
| **Built-in token** | `GITHUB_TOKEN` (auto-generated, no setup) |

### Secrets vs Variables
- **Secrets**: encrypted, masked in logs (passwords, tokens, SSH keys). Set in *Repo → Settings → Secrets and variables → Actions*.
- **Variables**: plain-text config (non-sensitive).
- Secret names: letters, numbers, underscores only; can't start with a number.

### Viewing results
Repo → **Actions** tab → select run → see each job/step logs. Green ✔ = success, red ✖ = failed. Failed job → "Re-run jobs".

---

## C5. Pipeline Workflows

### Typical multi-job pipeline
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 18 }
      - run: npm ci
      - run: npm test

  build-and-push:
    needs: test                        # only if tests pass
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      - uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/myapp:latest
            ${{ secrets.DOCKERHUB_USERNAME }}/myapp:${{ github.sha }}

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
      - name: Deploy over SSH
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            docker pull ${{ secrets.DOCKERHUB_USERNAME }}/myapp:latest
            docker stop myapp || true
            docker rm myapp || true
            docker run -d --name myapp -p 3000:3000 --restart unless-stopped \
              ${{ secrets.DOCKERHUB_USERNAME }}/myapp:latest
```

```mermaid
flowchart LR
    push[git push main] --> test[Job: test]
    test -->|needs| build[Job: build-and-push]
    build -->|needs| deploy[Job: deploy via SSH]
```

### Workflow patterns
- **Push to `main`** → build + deploy (CD).
- **Pull request** → run tests only (CI validation before merge).
- **Tag `v*`** → create release/publish artifact.
- **Schedule** → nightly builds/security scans.
- **Manual (`workflow_dispatch`)** → on-demand deploy.

```yaml
on:
  push:
    tags: [ "v*" ]
  workflow_dispatch:
```

### Branch-based pipeline logic
```yaml
- name: Deploy only from main
  if: github.ref == 'refs/heads/main'
  run: ./deploy.sh
```

---

## C6. Docker Image Build & Registry in CI

**Goal:** every push to `main` automatically builds a Docker image and pushes it to a registry — so no manual `docker build/push` from a laptop.

### Why?
- Reproducible builds on clean runners.
- Every image traceable to a commit.
- Registry becomes the **single source of truth** for deployable artifacts.

### Setup steps
1. Create **Dockerfile** in repo root.
2. Create Docker Hub **access token (Read & Write)**.
3. Add repo secrets: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`.
4. Add workflow `.github/workflows/docker.yml`.
5. Push to `main` → check **Actions** tab → check Docker Hub.

### Workflow (Docker Hub)
```yaml
name: Build and Push Docker Image
on:
  push:
    branches: [ "main" ]

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/myapp:latest
```

### Workflow (GitHub Container Registry — no extra secrets needed)
```yaml
permissions:
  contents: read
  packages: write

steps:
  - uses: actions/checkout@v4
  - uses: docker/login-action@v3
    with:
      registry: ghcr.io
      username: ${{ github.actor }}
      password: ${{ secrets.GITHUB_TOKEN }}
  - uses: docker/build-push-action@v5
    with:
      push: true
      tags: ghcr.io/${{ github.repository }}:${{ github.sha }}
```

### Image tagging strategy
| Tag | Use |
|---|---|
| `latest` | Most recent build (convenient, not traceable) |
| `${{ github.sha }}` | Exact commit — best traceability |
| `v1.2.3` | Semantic release version |
| `main` / branch name | Latest from a branch |

### Troubleshooting common errors
| Error | Cause / Fix |
|---|---|
| `unauthorized: access token has insufficient scopes` | Docker Hub token is read-only → make new **Read & Write** token, update secret |
| `denied: requested access to the resource is denied` | Wrong username/repo name in tag, or repo doesn't exist / no permission |
| `Error: Username and password required` | Secret name typo or secret not set |
| `Dockerfile: no such file` | Wrong `context` / Dockerfile path |
| Secret names invalid | Only letters, digits, underscores; no spaces/hyphens |

---

## C7. Application Deployment

**Deployment** = making a built application **available to users** by placing it on servers/cloud and configuring it to run.

### Environments
| Environment | Purpose |
|---|---|
| **Development (dev)** | Developers' local/integration testing |
| **Testing / QA** | Automated & manual tests |
| **Staging (pre-prod)** | Production-like; final validation |
| **Production (prod)** | Live users |

### Deployment targets
- Physical/virtual server (VPS: AWS EC2, DigitalOcean, Linode).
- Containers (Docker on server, Kubernetes).
- PaaS (Heroku, Render, Vercel, Azure App Service).
- Serverless (AWS Lambda).

### Typical deployment flow (Docker + Linux server)
```
Local dev ─► GitHub ─► Actions (build/test) ─► Docker Hub ─► SSH into Linux server ─► docker pull & run ─► Nginx reverse proxy ─► Users
```

### Manual deployment steps (to understand automation)
```bash
ssh user@server-ip
sudo apt update && sudo apt install -y docker.io
docker pull username/myapp:latest
docker run -d --name myapp -p 3000:3000 --restart unless-stopped username/myapp:latest
docker ps
curl http://localhost:3000
```

### Deployment checklist
- App built & tested ✔ | Config/env vars set ✔ | Secrets handled safely ✔
- Ports/firewall open ✔ | Reverse proxy/HTTPS ✔ | Logging/monitoring ✔ | Rollback plan ✔

---

## C8. Linux Server Basics

Most servers run **Linux** (Ubuntu, Debian, CentOS, RHEL) — stable, secure, free, scriptable.

### Filesystem hierarchy
| Directory | Purpose |
|---|---|
| `/` | Root of the filesystem |
| `/home` | User home directories |
| `/root` | Root user's home |
| `/etc` | Configuration files |
| `/var` | Variable data — logs (`/var/log`), web (`/var/www`), Docker data |
| `/usr` | User programs/libraries |
| `/bin`, `/sbin` | Essential binaries |
| `/tmp` | Temporary files |
| `/opt` | Optional/third-party software |
| `/dev`, `/proc` | Devices, process info |

### Essential commands
```bash
# Navigation & files
pwd                        # current directory
ls -la                     # list all (with permissions, hidden)
cd /var/www                # change directory
mkdir -p dir/sub           # create directories
touch file.txt             # create empty file
cp a.txt b.txt / cp -r dir1 dir2
mv old new                 # move/rename
rm file / rm -rf dir       # delete (careful!)
cat file / less file / head -n 10 file / tail -n 50 file
tail -f /var/log/nginx/error.log      # follow log live
nano file / vim file       # edit
grep "error" file.log      # search text
find / -name "*.conf"      # find files
wc -l file                 # count lines

# System info
whoami; hostname; uname -a; uptime
df -h                      # disk usage
free -h                    # memory
top / htop                 # processes/CPU
ps aux | grep nginx        # list processes
kill <pid> / kill -9 <pid> # terminate process

# Package management (Ubuntu/Debian)
sudo apt update            # refresh package list
sudo apt upgrade -y        # upgrade packages
sudo apt install nginx -y
sudo apt remove nginx
```

### File permissions (⭐)
```
-rwxr-xr--  1 alice devs 1024 Sep 28 file.sh
│└┬┘└┬┘└┬┘
│ │  │  └─ others: r--
│ │  └──── group : r-x
│ └─────── owner : rwx
└───────── type (- file, d directory, l link)
```
| Symbol | Meaning | Number |
|---|---|---|
| r | read | 4 |
| w | write | 2 |
| x | execute | 1 |

```bash
chmod 755 script.sh        # rwxr-xr-x  (owner all; group/others read+exec)
chmod 644 file.txt         # rw-r--r--
chmod +x script.sh         # add execute
chown user:group file      # change owner
sudo chown -R www-data:www-data /var/www/html
```

### Users & sudo
```bash
sudo adduser deploy                 # create user
sudo usermod -aG sudo deploy        # give sudo access
sudo usermod -aG docker deploy      # allow docker without sudo
su - deploy                         # switch user
sudo command                        # run as root
```

### Services (systemd)
```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx         # reload config without downtime
sudo systemctl enable nginx         # start on boot
sudo systemctl disable nginx
sudo systemctl status nginx
journalctl -u nginx -f              # service logs
```

### Networking basics
```bash
ip a                                # IP addresses
ping google.com
curl http://localhost:3000          # HTTP request
wget URL
ss -tulpn                           # listening ports & processes
netstat -tulpn                      # (older)
sudo ufw allow 22/tcp               # firewall rules
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status
```

### Pipes & redirection
```bash
ls | grep txt          # pipe output
echo "hi" > file       # overwrite
echo "hi" >> file      # append
command 2>&1           # merge error into output
```

### Common ports
| Port | Service |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 6379 | Redis |
| 27017 | MongoDB |

---

## C9. SSH (Secure Shell)

**SSH** = cryptographic network protocol for **secure remote login and command execution** over an unsecured network (default **port 22**). Replaces insecure Telnet/FTP.

### Uses
Remote server administration, secure file transfer (SCP/SFTP), tunneling, **automated deployment from CI/CD**, Git over SSH.

### How SSH authentication works
| Method | Description |
|---|---|
| **Password** | Username + password (weaker, brute-force risk) |
| **Key-based (public/private key)** | Recommended — secure, passwordless |

**Key pair concept:**
- **Private key** (`id_ed25519`) — stays secret on your machine. **Never share.**
- **Public key** (`id_ed25519.pub`) — placed on server in `~/.ssh/authorized_keys`.
- Server challenges client to prove it holds the private key (asymmetric cryptography).

```
Client (private key) ───── connects ─────► Server (has public key in authorized_keys)
        ◄──── challenge ────►  signature verified ✔ → access granted
```

### Commands
```bash
# Connect
ssh user@192.168.1.10
ssh -p 2222 user@host                 # custom port
ssh -i ~/.ssh/mykey user@host         # specific key

# Generate key pair
ssh-keygen -t ed25519 -C "you@example.com"     # creates ~/.ssh/id_ed25519(.pub)

# Copy public key to server
ssh-copy-id user@server-ip
# (manual: append .pub to ~/.ssh/authorized_keys on server)

# Run remote command
ssh user@host "docker ps"

# Copy files
scp file.txt user@host:/home/user/         # local → remote
scp user@host:/var/log/app.log .           # remote → local
scp -r folder user@host:/path/
rsync -avz ./dist/ user@host:/var/www/app/ # efficient sync

# Test GitHub SSH
ssh -T git@github.com
```

### SSH config file (`~/.ssh/config`)
```
Host myserver
    HostName 203.0.113.10
    User deploy
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```
Then just: `ssh myserver`.

### Permissions (important)
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/id_ed25519
```
Wrong permissions → SSH refuses to use keys.

### Server hardening (`/etc/ssh/sshd_config`)
```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
Port 22          # optionally change
```
```bash
sudo systemctl restart ssh
```
Also use firewall (`ufw`), `fail2ban`, keep system updated.

### SSH in CI/CD (GitHub Actions)
1. Generate dedicated deploy key pair.
2. Put **public key** in server's `~/.ssh/authorized_keys`.
3. Store **private key** in GitHub secret `SSH_PRIVATE_KEY`; also `SERVER_HOST`, `SERVER_USER`.
4. Workflow uses `appleboy/ssh-action` (see C5) to run deployment commands remotely.

---

## C10. Environment Configuration

**Environment configuration** = managing settings that **change between environments** (dev/test/prod) **without changing code**.

### Examples of config
DB host/user/password, API keys, ports, feature flags, log level, external service URLs.

### The Twelve-Factor App principle
> **Store config in the environment** (env vars), strictly separate from code.

### Methods
| Method | Description |
|---|---|
| **Environment variables** | `export DB_HOST=db` / `process.env.DB_HOST` / `os.getenv("DB_HOST")` |
| **`.env` files** | Key=value files loaded by app/Docker (**never commit!**) |
| **Config files** | `config.yaml`, `application.properties` per environment |
| **Docker** | `-e`, `--env-file`, `environment:` in Compose |
| **CI/CD secrets** | GitHub Actions secrets injected at deploy |
| **Secret managers** | HashiCorp Vault, AWS Secrets Manager, Azure Key Vault |
| **Config management/IaC** | Ansible, Terraform |

### Linux env var commands
```bash
export APP_ENV=production          # set for current session
echo $APP_ENV                      # read
env | grep APP                     # list
unset APP_ENV
# persistent: add export lines to ~/.bashrc or /etc/environment
source ~/.bashrc                   # reload
```

### Example `.env` and usage
```
# .env  (add to .gitignore!)
APP_ENV=production
PORT=3000
DB_URL=postgres://user:pass@db:5432/mydb
```
```bash
docker run --env-file .env myapp
```
Node: `const port = process.env.PORT || 3000;`  Python: `os.environ.get("PORT", 5000)`

### Best practices
- **Never commit secrets** to Git (`.gitignore` the `.env`; provide `.env.example`).
- Use different configs per environment.
- Use secrets managers/CI secrets for sensitive data.
- Least privilege for credentials; rotate regularly.
- Same image everywhere — only **config** differs ("build once, deploy anywhere").

---

## C11. Nginx

**Nginx** (pronounced "engine-x") = high-performance **web server**, **reverse proxy**, **load balancer**, and **HTTP cache**. Event-driven, asynchronous architecture handles thousands of concurrent connections with low memory.

### Roles
| Role | Description |
|---|---|
| **Web server** | Serves static files (HTML, CSS, JS, images) |
| **Reverse proxy** | Sits in front of app servers; forwards client requests to them and returns responses |
| **Load balancer** | Distributes traffic across multiple backend servers |
| **SSL/TLS termination** | Handles HTTPS encryption |
| **Caching / compression** | Speeds up responses |

### Forward proxy vs Reverse proxy
- **Forward proxy**: sits in front of *clients* (hides clients from internet).
- **Reverse proxy**: sits in front of *servers* (hides servers from clients). Nginx typically plays this role.

```
Browser ──► Nginx (port 80/443) ──► App (Node/Flask on :3000)
                   │──────────────► App (another instance)  [load balancing]
```

### Why use Nginx with your app?
- App listens on internal port (3000); Nginx exposes **80/443**.
- Handles **HTTPS**, gzip, static files efficiently.
- Load balancing, security layer (hides backend), rate limiting.
- Multiple apps/domains on one server (virtual hosts).

### Install & manage (Ubuntu)
```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl status nginx
sudo systemctl enable nginx
sudo ufw allow 'Nginx Full'
# Visit http://SERVER_IP → "Welcome to nginx!"
```

### Important paths
| Path | Purpose |
|---|---|
| `/etc/nginx/nginx.conf` | Main config |
| `/etc/nginx/sites-available/` | Site configs (all) |
| `/etc/nginx/sites-enabled/` | Symlinks to active sites |
| `/var/www/html` | Default web root |
| `/var/log/nginx/access.log` / `error.log` | Logs |

### Commands
```bash
sudo nginx -t                       # test config syntax  (always before reload!)
sudo systemctl reload nginx         # apply config, no downtime
sudo systemctl restart nginx
sudo tail -f /var/log/nginx/error.log
```

### Config structure
```
http {
    server {                # virtual host
        listen 80;
        server_name example.com;
        location / { ... }  # route rules
    }
}
```

### Example 1: Serve static site
```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    root /var/www/mysite;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Example 2: Reverse proxy to app (⭐ most common)
```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:3000;        # forward to app
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
Enable it:
```bash
sudo nano /etc/nginx/sites-available/myapp
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Example 3: Load balancing
```nginx
upstream backend {
    # default = round robin
    server 10.0.0.11:3000;
    server 10.0.0.12:3000;
    server 10.0.0.13:3000 weight=2;
}

server {
    listen 80;
    location / {
        proxy_pass http://backend;
    }
}
```
Algorithms: **round-robin** (default), **least_conn**, **ip_hash** (sticky sessions), weighted.

### Example 4: HTTPS with Let's Encrypt (Certbot)
```bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d example.com -d www.example.com
sudo certbot renew --dry-run           # test auto-renewal
```

### Example 5: Nginx + Docker Compose
```yaml
services:
  app:
    image: username/myapp:latest
    expose:
      - "3000"                    # internal only
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - app
```
`nginx.conf`:
```nginx
server {
    listen 80;
    location / {
        proxy_pass http://app:3000;   # 'app' = compose service name
    }
}
```

### Common Nginx errors
| Error | Meaning |
|---|---|
| **502 Bad Gateway** | Nginx can't reach the backend (app down/wrong port) |
| **504 Gateway Timeout** | Backend too slow |
| **404 Not Found** | Wrong root/path |
| **403 Forbidden** | Permission problem on files |
| `nginx -t` fails | Syntax error in config |

---

## C12. Basic Deployment Strategies (⭐)

How to release a new version **with minimal downtime and risk**.

### 1. Recreate (Big Bang)
Stop old version → deploy new version.
- ✅ Simple, cheap. ❌ **Downtime**. Use: dev/test, non-critical apps.

### 2. Rolling Deployment
Replace instances **gradually, one (or a few) at a time**; old and new versions run together temporarily.
- ✅ No downtime, less resource use. ❌ Slow rollback; two versions live simultaneously. Default in Kubernetes.

### 3. Blue-Green Deployment
Two identical environments: **Blue (current live)** and **Green (new version)**. Deploy & test on Green, then **switch traffic** (load balancer/router) from Blue to Green.
- ✅ **Instant rollback** (switch back), zero downtime. ❌ Double infrastructure cost; DB migrations tricky.

```
          ┌─► Blue  (v1)  ← live
Users ──► LB
          └─► Green (v2)  ← test, then switch traffic
```

### 4. Canary Deployment
Release new version to a **small % of users** (e.g. 5%), monitor, then gradually increase to 100%.
- ✅ Low risk, real-user testing. ❌ Complex monitoring/traffic routing.

### 5. A/B Testing
Route different user segments to different versions to compare **business metrics** (conversion, clicks) — a *testing* strategy more than a release strategy.

### 6. Shadow (Mirror) Deployment
Copy live traffic to the new version **without returning its responses to users** — test with real load safely.

### 7. Feature Flags (Toggles)
Deploy code with features **switched off**, enable later for chosen users — decouples **deploy** from **release**.

### Comparison table
| Strategy | Downtime | Rollback speed | Cost | Risk | Complexity |
|---|---|---|---|---|---|
| Recreate | **Yes** | Slow (redeploy) | Low | High | Very low |
| Rolling | No | Slow-medium | Low | Medium | Low |
| Blue-Green | No | **Instant** | High (2× infra) | Low | Medium |
| Canary | No | Fast | Medium | **Lowest** | High |
| A/B | No | Fast | Medium | Low | High |

### Rollback
Return to a previous stable version if new release fails. Easy when you **tag images by version/SHA**:
```bash
docker stop myapp && docker rm myapp
docker run -d --name myapp -p 3000:3000 username/myapp:v1.0.3    # previous version
```

### Simple blue-green with Docker + Nginx (concept)
```bash
docker run -d --name app-green -p 3001:3000 username/myapp:v2   # new version on 3001
curl http://localhost:3001/health                                # test it
# edit nginx upstream: proxy_pass http://localhost:3001;
sudo nginx -t && sudo systemctl reload nginx                     # switch traffic
docker stop app-blue                                             # retire old (after verifying)
```

---

## C13. End-to-End Project Flow (Ties Everything Together)

```mermaid
flowchart TD
    A[Developer: code + Dockerfile] -->|git push| B[GitHub Repo]
    B -->|trigger| C[GitHub Actions]
    C --> D[Checkout → Install → Test]
    D -->|pass| E[Docker build]
    E --> F[Push to Docker Hub / GHCR]
    F --> G[SSH into Linux Server]
    G --> H[docker pull + docker run / compose up]
    H --> I[Nginx reverse proxy :80/:443]
    I --> J[Users]
```

**Steps in words:**
1. Developer pushes code to GitHub (Git, branches, PR).
2. GitHub Actions triggers: builds and runs tests (CI).
3. If tests pass, builds Docker image and pushes to registry.
4. Pipeline SSHes into the Linux server using a key from secrets.
5. Server pulls the new image and restarts the container (`docker compose pull && docker compose up -d`).
6. Nginx reverse-proxies public traffic (80/443) to the container.
7. Monitoring/logs provide feedback; rollback if needed.

---

## ⚡ Unit C — Quick Revision
- **CI/CD** = automate build → test → package → deploy.
- **GitHub Actions**: workflow (YAML in `.github/workflows/`) → events → jobs → steps → actions; runs on runners; `needs` for order; `secrets` for credentials.
- Docker in CI: `login-action` + `build-push-action`; tag with `latest` + `github.sha`; token needs **Read & Write**.
- **SSH**: port 22; key-based auth (private stays local, public in `authorized_keys`); `ssh, scp, ssh-keygen, ssh-copy-id`.
- **Linux**: `ls cd cp mv rm cat grep chmod chown systemctl apt ufw`; permissions `rwx = 4+2+1`.
- **Env config**: config in env vars, not code; `.env` never committed; secrets managers.
- **Nginx**: web server + **reverse proxy** + load balancer; `nginx -t` then `reload`; `proxy_pass`.
- **Strategies**: Recreate, Rolling, Blue-Green, Canary (+ A/B, Shadow, Feature flags).

## 📝 Unit C — Likely Exam Questions
1. What is CI/CD? Explain a CI/CD pipeline with stages and diagram.
2. Explain automated build and testing; types of tests; test pyramid.
3. What is GitHub Actions? Explain workflow, job, step, runner, event, action with an example YAML.
4. Write a GitHub Actions workflow to build and push a Docker image to Docker Hub.
5. Explain how a Docker image is built and pushed to a registry in a pipeline.
6. What is SSH? Explain key-based authentication and how it's used in deployment.
7. Explain basic Linux commands, file permissions (`chmod 755`), and service management.
8. What is Nginx? Explain reverse proxy and load balancing with config.
9. How are environment variables and secrets managed during deployment?
10. Explain deployment strategies: recreate, rolling, blue-green, canary — with pros/cons.
11. Describe the end-to-end flow: GitHub → Actions → Docker Hub → Server → Nginx.

---
---

# Final Cheat Sheet

## Git
```bash
git init | clone | status | add . | commit -m "" | log --oneline
git branch | switch -c name | merge name | push -u origin main | pull | fetch
git restore | reset | revert | stash | tag
```

## Docker
```bash
docker build -t name:tag .          docker run -d -p 8080:80 --name x image
docker ps -a | images | logs -f x   docker exec -it x bash
docker stop x && docker rm x        docker rmi image
docker volume create v              docker network create n
docker login | tag | push | pull
docker compose up -d | down | logs -f | ps
```

## Dockerfile skeleton
```dockerfile
FROM base:tag
WORKDIR /app
COPY deps .
RUN install deps
COPY . .
ENV KEY=value
EXPOSE port
CMD ["run","app"]
```

## GitHub Actions skeleton
```yaml
name: CI
on: { push: { branches: [main] } }
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo build && echo test
```

## Linux / SSH / Nginx
```bash
ssh user@host | scp file user@host:/path | ssh-keygen -t ed25519
chmod 755 f | chown u:g f | sudo systemctl restart|reload|status nginx
sudo nginx -t | sudo apt install nginx | tail -f /var/log/nginx/error.log
```

## One-line definitions (memorize!)
| Term | One-liner |
|---|---|
| DevOps | Culture + practices uniting Dev and Ops to deliver software faster and reliably |
| CI | Frequently merging code with automatic build & test |
| Continuous Delivery | Code always releasable; production deploy is manual |
| Continuous Deployment | Every passing change auto-deployed to production |
| Git | Distributed version control system |
| GitHub | Cloud platform hosting Git repos with collaboration & CI/CD |
| Container | Lightweight isolated process packaging app + dependencies, sharing host kernel |
| Image | Read-only layered template for containers |
| Dockerfile | Script of instructions to build an image |
| Volume | Persistent storage that outlives containers |
| Docker Compose | YAML-based tool to run multi-container apps |
| Registry | Service storing/distributing Docker images |
| Pipeline | Automated sequence build → test → deploy |
| GitHub Actions | GitHub's YAML-based CI/CD automation |
| SSH | Secure encrypted remote login protocol (port 22) |
| Nginx | Web server / reverse proxy / load balancer |
| Blue-Green | Two identical environments; switch traffic for instant rollout/rollback |
| Canary | Gradual rollout to a small % of users first |

## 🎯 Last-Minute Exam Strategy
1. **Draw diagrams** (DevOps loop, Git areas, Docker architecture, CI/CD pipeline) — easy marks.
2. Always give **definition → explanation → example/code → advantages** structure.
3. For comparison questions, use **tables** (CI vs CD, VM vs Container, Git vs GitHub, Agile vs DevOps, volume vs bind mount).
4. For code questions, know **one Dockerfile, one compose file, one GitHub Actions workflow, one Nginx reverse-proxy config** by heart.
5. Memorize commands by **category** (Git / Docker / Linux) rather than randomly.

> [!success] You've got this! 🚀
> Revise the one-line definitions table, redraw the diagrams once from memory, and run through the "Likely Exam Questions" for each unit.
