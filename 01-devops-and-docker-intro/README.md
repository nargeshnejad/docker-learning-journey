# Session 01 — DevOps Fundamentals & Getting Started with Docker

> **Goal of this session:** understand *why* Docker exists (DevOps, CI/CD, microservices, virtualization), learn the core building blocks (image, container, registry), and install Docker on Ubuntu to pull and run a first image.

---

## Table of Contents

1. [What is DevOps?](#1-what-is-devops)
2. [CI / CD: Integration, Delivery, Deployment](#2-ci--cd-integration-delivery-deployment)
3. [Why Automate?](#3-why-automate)
4. [Monolithic vs Microservices](#4-monolithic-vs-microservices)
5. [From Bare Metal to VMs to Containers](#5-from-bare-metal-to-vms-to-containers)
6. [What is Docker?](#6-what-is-docker)
7. [Core Concepts: Image, Container, Registry](#7-core-concepts-image-container-registry)
8. [Lab: Installing Docker](#8-lab-installing-docker)
9. [Lab: Inspecting the Setup](#9-lab-inspecting-the-setup)
10. [Lab: First Images & Containers](#10-lab-first-images--containers)
11. [Troubleshooting: Pulling Images When Docker Hub Is Unreachable](#11-troubleshooting-pulling-images-when-docker-hub-is-unreachable)
12. [Command Cheat Sheet](#12-command-cheat-sheet)
13. [Quiz](#13-quiz)

---

## 1. What is DevOps?

**DevOps** is a *culture and set of practices* — not a single tool — that brings software **development (Dev)** and IT **operations (Ops)** together. Its three pillars:

- **Collaboration & communication** between developers and operations teams
- **Automation** of software delivery and infrastructure changes
- **Business focus** — delivering value to users faster and more reliably

### The "Wall of Confusion"

Traditionally, the two teams pulled in opposite directions:

| Developers | Operations |
|---|---|
| Want **change** — ship new features fast | Want **stability** — keep production safe |

DevOps removes this wall by making both teams share responsibility for the whole lifecycle.

### The DevOps Lifecycle (the ∞ loop)

```
Plan → Code → Build → Test → Release → Deploy → Operate → Monitor → (back to Plan)
```

Each stage has typical tools:

| Stage | Example tools |
|---|---|
| Plan / Code | Jira, Confluence, Git |
| Build | Maven, Gradle |
| Test | JUnit, Selenium |
| Integrate (CI server) | Jenkins, Bamboo |
| Deploy / Operate | **Docker**, Kubernetes, Ansible, Chef, Puppet, AWS |
| Monitor | Nagios, Splunk, ELK Stack, Datadog |

**Where Docker fits:** in the *Deploy/Operate* half — it packages an application so the same artifact runs identically in development, test, staging and production.

---

## 2. CI / CD: Integration, Delivery, Deployment

### Continuous Integration (CI)
Developers merge code into a shared repository **frequently**; every merge automatically triggers a **build** and **tests**.

**Benefits:** fail early (bugs are found when they're cheap to fix), more confidence in the software, better team communication, lower risk.

### Continuous Delivery (CD)
Extends CI so the software is **always in a releasable state**. Every passing build *could* go to production — but the actual release to production is a **manual decision** (a button click), so release timing becomes a *business* decision rather than a technical one.

**Main goal: shorten the cycle time.** Example: for a product earning $1B with dev cost at 10% of revenue —
- cutting dev cost by 10% saves **$10M**
- cutting the development cycle by 10% (shipping ~1.2 months earlier) can add **~$100M** in revenue

→ Speed to market is worth far more than cost cutting.

### Continuous Deployment
Same pipeline as Continuous Delivery, but **the final step to production is automatic too** — no human approval.

```mermaid
flowchart LR
    A[Code] --> B[Commit]
    subgraph CI [CI Pipeline]
      C[Build] --> D[Unit Tests] --> E[Integration Tests]
    end
    B --> C
    subgraph CD [CD Pipeline]
      F[Review] --> G[Staging] --> H[Production]
    end
    E --> F
```

| | Build & test automated? | Deploy to staging automated? | Deploy to production automated? |
|---|---|---|---|
| Continuous Integration | ✅ | ❌ | ❌ |
| Continuous Delivery | ✅ | ✅ | ❌ (manual approval) |
| Continuous Deployment | ✅ | ✅ | ✅ |

### A typical automated pipeline (example with Jenkins)
1. Developer pushes code → 2. code review → 3. approved? (no → back to developer)
4. Jenkins pulls code from Git → 5. build & deploy to a test server
6. run test cases → generate test report
7. run performance tests (e.g. JMeter) → generate performance report
8. run code-quality analysis (e.g. SonarQube) → store results and show them on a dashboard

Any failing step sends feedback straight back to the developer.

---

## 3. Why Automate?

- **Tasks as code** — repeatable, version-controlled, reviewable
- **Collaboration** — everyone sees and improves the same scripts
- **Eliminates human error**
- **Write once, run many times**
- **(Productive) laziness** — never do the same manual task twice

**Benefits of CI/CD:** easier debugging, faster releases, higher code quality, lower cost, more flexibility.

**Benefits of automated deployment:**
- Create runtime environments **on demand**
- **Fast, reliable, repeatable, predictable** results
- **Consistent** environments across staging and production
- **Fast feedback loops**
- Release days become **low-risk — almost boring** (that's a good thing!)

---

## 4. Monolithic vs Microservices

### Monolithic architecture
All logic and components live in **one unit** — one codebase, one deployable (e.g. a single `.jar`/`.war`), usually one database.

| ✅ Benefits | ❌ Drawbacks |
|---|---|
| Simple to develop | Large size → slow start-up |
| Simple to test | Hard to adopt new technologies (a change affects the whole app) |
| Simple to deploy | Hard to change quickly and safely |
| | A bug in one module can crash the entire application |

### Microservices architecture
The application is split into **small, independent services**. Each service is developed, tested, deployed and scaled **on its own**, often with its own database, and clients usually reach them through an **API Gateway**.

| ✅ Benefits | ❌ Drawbacks |
|---|---|
| Faster, simpler deployments and rollbacks | More network communication between services |
| Each service scales independently | Testing a distributed system is harder |
| Enables CI/CD for large, complex apps | Deployment is more complex |
| Better fault isolation | |
| Freedom to use different technologies per service | |

**Lifecycle difference:** a monolith has *one big team → one app → one pipeline*; microservices have *several small teams → several services → several independent pipelines*.

> 💡 **Why this matters for Docker:** microservices mean many small services to ship and run. Containers are the natural packaging unit for them.

---

## 5. From Bare Metal to VMs to Containers

### Stage 1 — One application per physical server
`Physical server → OS → one application`

Problems: slow deployments, high cost, wasted resources, hard to scale, hard to migrate, vendor lock-in.

### Stage 2 — Hypervisor-based virtualization (VMs)
`Infrastructure → Hypervisor → [Guest OS + App] × N`

| ✅ Improvements | ❌ Remaining problems |
|---|---|
| Many apps on one physical server | Every VM still needs dedicated (virtual) hardware |
| Better resource pooling | Each **guest OS** wastes CPU, RAM and disk |
| Easier to scale and migrate | App portability still **not guaranteed** |

### Stage 3 — Containers
`Infrastructure → Host OS → Container engine (Docker) → [App + dependencies] × N`

Containers **share the host's kernel**, so there's no guest OS per app → lighter, faster to start, and truly portable.

```mermaid
flowchart TB
    subgraph VM [Virtual Machines]
      direction TB
      VA[App A] --- GA[Guest OS]
      VB[App B] --- GB[Guest OS]
      GA --- HV[Hypervisor]
      GB --- HV
      HV --- I1[Infrastructure]
    end
    subgraph CT [Containers]
      direction TB
      CA[App A + libs] --- DE[Docker Engine]
      CB[App B + libs] --- DE
      DE --- HOS[Host OS / shared kernel]
      HOS --- I2[Infrastructure]
    end
```

---

## 6. What is Docker?

> **Docker — "Build, Ship and Run any app, anywhere."**

Docker is a **containerization platform**: it packages an application **together with all of its dependencies** into a container, so it runs the same way in any environment — no more *"but it works on my machine!"*

---

## 7. Core Concepts: Image, Container, Registry

### 🧱 Image
A **read-only template** containing everything needed to run an application: the app itself plus its libraries, binaries and other dependencies.

**Layered architecture:**
- An image is a **stack of layers** (e.g. `Ubuntu base → + emacs → + Apache`).
- Layers are **read-only**, **reusable** and **shared** between images → saves disk space and makes rebuilds **faster** (unchanged layers come from cache).
- To change an image you **add a new layer** on top — you never edit existing layers.
- Images have a **parent → child** relationship. The bottom-most image, which has no parent, is the **base image**.
- Underneath everything sits the host **kernel** (with cgroups & namespaces providing isolation).

### 📦 Container
A **running instance of an image** — a standard, isolated unit of software that runs quickly and reliably from one environment to another.

When a container starts, Docker adds a **thin read/write layer** on top of the image's read-only layers. Many containers can share the **same image**; each just gets its own thin writable layer.

```
 [ container 1 ]  [ container 2 ]  [ container 3 ]   ← thin R/W layers
         \               |               /
          ┌─────────────────────────────┐
          │  image layers (read-only)   │  e.g. ubuntu
          └─────────────────────────────┘
```

> **Analogy:** image = class / recipe, container = object / the cooked dish.

### 🗄️ Registry
A **storage and distribution service for images**, public or private.

- Examples: **Docker Hub** (the default), **Quay**, **Google Container Registry / Artifact Registry**, **AWS ECR**
- Hierarchy: a **registry** contains many **repositories**; each repository contains many **versions (tags)** of an image (e.g. `nginx:1.25`, `nginx:latest`).
- You can also run your own **private registry** (covered in a later session).

```
Registry ──► Repository (nginx) ──► Tags: 1.25, 1.27, latest
         └─► Repository (ubuntu) ─► Tags: 22.04, 24.04
```

**Flow:** `docker pull` downloads an image from a registry → `docker run` creates a container from it → `docker push` uploads your own image to a registry.

---

## 8. Lab: Installing Docker

### 8.1 Prepare the VM (Ubuntu 22.04)

```bash
ip a                                    # check network interfaces / IP address
sudo apt update
sudo apt install bash-completion        # tab-completion for docker commands
sudo hostnamectl set-hostname docker    # give the VM a clear hostname
```

### 8.2 Install Docker Engine on Ubuntu (official repository)

```bash
# 1. Prerequisites
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg

# 2. Add Docker's official GPG key
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 3. Add the Docker repository to apt sources
echo "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu \
"$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 4. Install Docker Engine + CLI + containerd + plugins
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

| Package | What it is |
|---|---|
| `docker-ce` | Docker Engine (the daemon / server) |
| `docker-ce-cli` | The `docker` command-line client |
| `containerd.io` | The container runtime Docker uses underneath |
| `docker-buildx-plugin` | Extended image builder (multi-platform builds) |
| `docker-compose-plugin` | `docker compose` for multi-container apps |

### 8.3 Install on CentOS / RHEL (for reference)

```bash
yum install -y yum-utils
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
yum makecache fast
yum install docker-ce
systemctl start docker
systemctl enable docker      # start automatically on boot
```

### 8.4 Verify the service

```bash
systemctl status docker
```

---

## 9. Lab: Inspecting the Setup

```bash
docker --version          # short one-line version of the client
docker version            # detailed: Client AND Server (Engine) versions
docker info               # system-wide information about the Docker host
```

> ⚠️ Without `sudo` (or membership in the `docker` group), `docker version` shows only the **Client** section and then a *permission denied* error — the client can't reach the daemon's socket (`/var/run/docker.sock`). Use `sudo docker version` for now.

### `docker version` — what to look for
- **Client:** version, API version, Go version, OS/Arch
- **Server (Engine):** version, API version (with the minimum supported API version)
- **Components:** `containerd`, `runc`, `docker-init`

> Docker uses a **client–server** architecture: the `docker` CLI (client) sends API requests to the **Docker daemon** (`dockerd`, the server), which then uses **containerd** and **runc** to actually run containers.

### `docker info` — useful fields

| Field | Meaning |
|---|---|
| Containers: Running / Paused / Stopped | Container counts |
| Images | Number of local images |
| Storage Driver | e.g. `overlay2` — how image layers are stored |
| Logging Driver | e.g. `json-file` |
| Cgroup Driver | e.g. `systemd` / `cgroupfs` |
| Plugins → Network | `bridge host ipvlan macvlan null overlay` |
| Swarm | `active` / `inactive` |
| Runtimes | e.g. `runc` |
| **Docker Root Dir** | **`/var/lib/docker`** — where images, containers and volumes live on disk |
| Registry | Default registry: `https://index.docker.io/v1/` (Docker Hub) |
| Live Restore Enabled | Whether containers keep running if the daemon restarts |

---

## 10. Lab: First Images & Containers

```bash
# Pull your first image from Docker Hub
sudo docker pull hello-world

# List images
sudo docker images            # local images
sudo docker images -a         # include intermediate images
sudo docker images -q         # only image IDs (handy in scripts)

# Run a container from the image
sudo docker run hello-world   # prints a welcome message, then exits

# List containers
sudo docker ps                # running containers only
sudo docker ps -a             # ALL containers, including stopped ones

# Pull another image
sudo docker pull nginx
sudo docker images
```

> 💡 `hello-world` exits right after printing its message, so it **won't** show up in `docker ps` — use `docker ps -a` to see it with status `Exited (0)`.

> 💡 `docker run` automatically **pulls** the image first if it isn't available locally.

---

## 11. Troubleshooting: Pulling Images When Docker Hub Is Unreachable

In some networks, `download.docker.com` and Docker Hub are blocked or return `403 Forbidden`. Options:

**Option A — Use a VPN / proxy** during installation and pulls.

**Option B — Change the DNS resolver** to a DNS service that unblocks these domains:
```bash
sudo vim /etc/resolv.conf
# nameserver <dns-server-ip>
```
> ⚠️ Such DNS services are often unstable, and on Ubuntu `/etc/resolv.conf` may be overwritten by `systemd-resolved`.

**Option C — Pull through a registry mirror** by prefixing the image name with the mirror's address:
```bash
sudo docker pull <mirror-address>/hello-world
sudo docker pull <mirror-address>/nginx
# e.g. sudo docker pull docker.arvancloud.ir/nginx
```

> **Better long-term approach (to explore later):** configure the mirror once in `/etc/docker/daemon.json` with `"registry-mirrors": ["https://<mirror-address>"]`, then `sudo systemctl restart docker` — after that, plain `docker pull nginx` uses the mirror automatically.

---

## 12. Command Cheat Sheet

| Command | Description |
|---|---|
| `systemctl status docker` | Check whether the Docker service is running |
| `docker --version` | Short client version |
| `docker version` | Client + Server versions in detail |
| `docker info` | System-wide Docker information |
| `docker pull <image>` | Download an image from a registry |
| `docker images` | List local images |
| `docker images -a` | List all images, including intermediate ones |
| `docker images -q` | List only image IDs |
| `docker run <image>` | Create and start a container from an image |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers (running + stopped) |

---

## 13. Quiz

Test yourself before moving on to the next session. Answers are hidden — click to reveal.

**Q1.** Which statement best describes DevOps?
- a) A tool for building containers
- b) A culture and set of practices that unites development and operations through collaboration and automation
- c) A programming language for infrastructure
- d) A job title that replaces system administrators

<details><summary>Answer</summary>

**b)** DevOps is a culture/practice — tools like Docker and Jenkins *support* it, but they are not DevOps itself.
</details>

**Q2.** What is the "Wall of Confusion"?

<details><summary>Answer</summary>

The conflict between developers, who want frequent **change**, and operations, who want **stability**. DevOps tries to remove this wall through shared responsibility and automation.
</details>

**Q3.** What is the key difference between **Continuous Delivery** and **Continuous Deployment**?

<details><summary>Answer</summary>

In **Continuous Delivery** the release to production requires a **manual approval**; in **Continuous Deployment** that final step is also **fully automated**.
</details>

**Q4.** According to the cycle-time example, why is shortening the development cycle more valuable than cutting development cost?

<details><summary>Answer</summary>

Cutting dev cost by 10% saves ~$10M, but shipping 10% sooner (~1.2 months earlier) can add ~$100M in revenue. Time to market has a much bigger impact than cost reduction.
</details>

**Q5.** Name two benefits and two drawbacks of a **monolithic** architecture.

<details><summary>Answer</summary>

Benefits: simple to develop, simple to test, simple to deploy.
Drawbacks: slow start-up as it grows, hard to adopt new technologies, hard to change quickly, a bug in one module can crash the whole app.
</details>

**Q6.** Which of these is a **drawback** of microservices?
- a) Independent scaling
- b) Better fault isolation
- c) Increased network communication and deployment complexity
- d) Technology diversity

<details><summary>Answer</summary>

**c)**
</details>

**Q7.** Why are containers lighter than virtual machines?

<details><summary>Answer</summary>

Containers **share the host OS kernel** and don't need a full guest operating system for each application, so they use less CPU/RAM/disk and start much faster.
</details>

**Q8.** True or false: you can directly edit a file inside an existing image layer.

<details><summary>Answer</summary>

**False.** Image layers are **read-only**. Changes are made by adding a **new layer** on top (or, at runtime, in the container's thin writable layer).
</details>

**Q9.** What is a **base image**?

<details><summary>Answer</summary>

The bottom-most image in the parent–child chain — the one that has **no parent** (e.g. `ubuntu`, `debian`, `alpine`).
</details>

**Q10.** What is the relationship between an image and a container?

<details><summary>Answer</summary>

A container is a **running instance of an image**. Docker adds a thin read/write layer on top of the image's read-only layers; many containers can be created from the same image.
</details>

**Q11.** Put these in order from largest to smallest: *tag (image version)*, *registry*, *repository*.

<details><summary>Answer</summary>

**Registry → Repository → Tag.** A registry holds many repositories, and each repository holds many tagged versions of an image.
</details>

**Q12.** Name three public container registries.

<details><summary>Answer</summary>

Any three of: Docker Hub, Quay, Google Container/Artifact Registry, AWS ECR (also GitHub Container Registry).
</details>

**Q13.** What is the default Docker root directory, and how can you confirm it?

<details><summary>Answer</summary>

`/var/lib/docker` — check the **Docker Root Dir** line in `docker info`.
</details>

**Q14.** You run `docker version` without `sudo` and see only the Client section plus a *permission denied* error. Why?

<details><summary>Answer</summary>

The client can't access the daemon's socket (`/var/run/docker.sock`), which by default belongs to root. Use `sudo`, or add your user to the `docker` group.
</details>

**Q15.** You ran `sudo docker run hello-world`, but `sudo docker ps` shows nothing. Is something broken?

<details><summary>Answer</summary>

No. `hello-world` prints its message and **exits immediately**. `docker ps` only shows **running** containers; use `docker ps -a` to see it with status `Exited (0)`.
</details>

**Q16.** Which command prints **only the IDs** of local images?

<details><summary>Answer</summary>

`docker images -q`
</details>

**Q17.** What is the role of `containerd` and `runc` in a Docker installation?

<details><summary>Answer</summary>

The Docker daemon delegates container lifecycle management to **containerd**, which uses **runc** (a low-level OCI runtime) to actually create and run containers on the host.
</details>

**Q18.** Docker Hub is blocked in your network. Give two ways to still pull `nginx`.

<details><summary>Answer</summary>

Use a VPN/proxy; change DNS to an unblocking DNS server; or pull through a registry mirror (`docker pull <mirror>/nginx`, or configure `registry-mirrors` in `/etc/docker/daemon.json`).
</details>

---

⬅️ Back to [main index](../README.md) · ➡️ Next: [Session 02](../02-docker-engine-architecture/README.md)
