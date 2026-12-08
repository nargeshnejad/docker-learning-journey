# Session 02 — Containers vs VMs, Docker History & Engine Architecture

> **Goal of this session:** run Docker without `sudo`, compare containers with virtual machines, see where Docker came from (LXC → libcontainer → runc), understand the Docker Engine architecture (client → daemon → containerd → shim → runc), and get comfortable with `docker run` flags.

---

## Table of Contents

1. [What Happens When You Run `hello-world`?](#1-what-happens-when-you-run-hello-world)
2. [Managing Docker as a Non-Root User](#2-managing-docker-as-a-non-root-user)
3. [Containers vs Virtual Machines](#3-containers-vs-virtual-machines)
4. [Containers on Bare Metal or on VMs?](#4-containers-on-bare-metal-or-on-vms)
5. [Benefits of Docker & the Problems It Solves](#5-benefits-of-docker--the-problems-it-solves)
6. [A Short History of Docker](#6-a-short-history-of-docker)
7. [LXC vs Docker & the Docker Family Tree](#7-lxc-vs-docker--the-docker-family-tree)
8. [cgroups & Namespaces](#8-cgroups--namespaces)
9. [Docker Engine Architecture](#9-docker-engine-architecture)
10. [What Happens When You Run a Container?](#10-what-happens-when-you-run-a-container)
11. [Lab: `docker run` Flags](#11-lab-docker-run-flags)
12. [Lab: Seeing the Engine Components & Live Restore](#12-lab-seeing-the-engine-components--live-restore)
13. [Command Cheat Sheet](#13-command-cheat-sheet)
14. [Quiz](#14-quiz)

---

## 1. What Happens When You Run `hello-world`?

```bash
docker pull hello-world     # download the image (tag "latest" is used by default)
docker images               # list local images
docker run hello-world
```

```mermaid
flowchart LR
    A[docker run] --> B{Image on this<br/>computer?}
    B -- Yes --> E[Create a new container<br/>and start the program]
    B -- No --> C{Found on<br/>Docker Hub?}
    C -- Yes --> D[Download the image<br/>layers] --> E
    C -- No --> F[Error: image not found]
    E --> G[Container is running]
```

The steps the `hello-world` message describes:
1. The Docker **client** contacts the Docker **daemon**.
2. The daemon **pulls** the `hello-world` image from Docker Hub (if it isn't local).
3. The daemon **creates a container** from the image and runs its program.
4. The daemon **streams the output** back to the client, which prints it in your terminal.

> 💡 The full name of the image is `docker.io/library/hello-world:latest` — registry / namespace / repository : tag.

---

## 2. Managing Docker as a Non-Root User

The Docker daemon listens on a **Unix socket** (`/var/run/docker.sock`), not a TCP port. That socket is owned by **root** (and the `docker` group), so a normal user gets:

```
permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock
```

Fix — add your user to the `docker` group:
```bash
whoami
sudo usermod -aG docker $USER
grep docker /etc/group           # check: your user is listed in the docker group
```
Then **log out and log back in** (or run `newgrp docker`) so the new group takes effect. Now `docker images` works without `sudo`.

> ⚠️ **Security note:** membership in the `docker` group is effectively **root access** on the host — only add trusted users.
> The daemon itself **always runs as root**.

---

## 3. Containers vs Virtual Machines

```
   Containers                              Virtual Machines
 ┌─────┬─────┬─────┬─────┐            ┌──────────┬──────────┬──────────┐
 │App A│App B│App C│App D│            │  App A   │  App B   │  App C   │
 ├─────┴─────┴─────┴─────┤            │ Guest OS │ Guest OS │ Guest OS │
 │        Docker         │            ├──────────┴──────────┴──────────┤
 ├───────────────────────┤            │           Hypervisor           │
 │   Host OS (1 kernel)  │            ├────────────────────────────────┤
 ├───────────────────────┤            │         Infrastructure         │
 │    Infrastructure     │            └────────────────────────────────┘
 └───────────────────────┘
```

### Differences

| Virtual Machines | Docker containers |
|---|---|
| Each VM runs its **own OS (kernel)** | All containers **share the host kernel** |
| Boot time: **minutes** | Start time: **seconds** (or less) |
| VM snapshots are used sparingly | Images are built **incrementally in layers** |
| Not easy to diff or version-control | Images can be **diffed and version-controlled** |
| Only a few VMs fit on a laptop | **Many** containers fit on a laptop |
| One VM per set of disk files (VMX/VMDK) | **Many containers** from one image |

### Similarities

| Virtual Machines | Docker containers |
|---|---|
| A process in one VM can't see processes in other VMs | A process in one container can't see processes in other containers |
| Each VM has its own root filesystem | Each container has its own root filesystem (but **not** its own kernel) |
| Each VM gets its own virtual network adapter | Each container can get its own virtual network adapter |
| A VM is a running instance of its disk files | A container is a running instance of an image |
| The guest OS can differ from the host OS | The container's distro can differ from the host's (e.g. CentOS container on an Ubuntu host) |

---

## 4. Containers on Bare Metal or on VMs?

### ✅ Why run containers directly on bare metal
- Direct access to the hardware — no pass-through tricks needed
- Optimal use of system resources
- Bare-metal performance — **no hardware emulation layer**
- Portable environments that move easily between hosts
- App isolation

### ❌ Why *not* run them on bare metal
- Upgrading physical servers is difficult
- Most clouds give you **VMs**, not bare metal
- Container platforms don't support every hardware/software configuration
- Containers are **OS-dependent** (Linux containers need a Linux kernel)
- Bare-metal servers don't offer **rollback** features like VM snapshots

### Bare-metal containers vs VM-based containers
- **Fewer layers** → simpler management and troubleshooting
- **Fewer teams** involved — no separate virtualization team (hypervisor layer is gone)
- Higher efficiency → **more containers per server** — VM-based setups can need up to ~5× the infrastructure for the same workload
- Better, more predictable performance — up to ~30% more compute and I/O performance
- Lower total cost

> In practice, many companies still run containers **on VMs** (especially in the cloud) and accept the overhead in exchange for flexibility.

---

## 5. Benefits of Docker & the Problems It Solves

**Benefits:** modularity · frees up lots of system resources · speed · portability · fewer OS licenses and less patching · layers and image version control · rollback · rapid deployment · each app runs in an isolated, independent environment.

**Problems Docker solves:**

1. **Dependency conflicts** — without containers, several programs on one server share the same libraries (`gcc`, `python`, `libjpeg`…); upgrading one can break another. With Docker, **each container carries its own dependencies**.
2. **Portability** — your laptop, the dev environment, the company server and the cloud can all run the **same image**.
3. **Protecting your computer** — a container acts like a **jail**: if a program inside is compromised, it's isolated from your keyboard input, network, personal data and other processes (though isolation isn't as strong as a VM's).

---

## 6. A Short History of Docker

| Year | Event |
|---|---|
| 2004 | Solaris Containers / Zones introduced |
| 2008 | Linux Containers (**LXC 1.0**) introduced |
| 2013 | Solomon Hykes starts Docker as an internal project at **dotCloud** |
| Mar 2013 | Docker is released as **open source** |
| Feb 2016 | Docker's first commercial product — **Docker Enterprise Edition** |

- **License:** Apache 2.0
- **Written in:** Go

---

## 7. LXC vs Docker & the Docker Family Tree

| LXC (system containers) | Docker (application containers) |
|---|---|
| Behaves like a lightweight VM — runs **multiple apps/services** inside | Designed to run **one application (process tree)** per container |

### The Docker family tree
- **Moby project** — the **open-source framework** of components that make up a container platform (Docker's upstream project). For open-source contributors and ecosystem developers.
- **Docker Community Edition (CE)** — free, community-supported; for software development and testing.
- **Docker Enterprise Edition (EE)** — subscription-based, commercially supported; for production deployments and enterprise customers.

> 💡 Run `ps aux | grep docker` on the host and you'll see paths and names like `moby` — that's Docker's open-source project name.

---

## 8. cgroups & Namespaces

Containers aren't magic — they're ordinary Linux processes, isolated by two **kernel features**:

| Feature | What it does | Example |
|---|---|---|
| **cgroups** (control groups) | **Limits and measures** the resources a group of processes can use | CPU, memory, network or I/O quotas |
| **Namespaces** | **Limits what a group of processes can see** of the rest of the system | Its own process tree, network interfaces, user IDs, filesystem mounts |

> **Easy way to remember:** namespaces = *what you can see*, cgroups = *how much you can use*.

---

## 9. Docker Engine Architecture

The **Docker Engine** is the core software that runs and manages containers. It uses a **client–server** architecture:

- **Server** — the Docker daemon (`dockerd`)
- **REST API** — how you tell the daemon what to do
- **CLI** — the `docker` command (the client)

The daemon manages **containers, images, networks and data volumes**.

### How it evolved

**1. Old Docker:** `Docker daemon (one monolithic binary) → LXC → kernel (namespaces, cgroups…)`

**2. Getting rid of LXC.** LXC was Linux-specific, and depending on an external tool for something so central was risky. Docker built its own replacement: **libcontainer** — a platform-agnostic way to use the kernel's container building blocks.

**3. Getting rid of the monolithic daemon.** One giant daemon was hard to innovate on, got slower, and wasn't what the ecosystem wanted. All container execution and runtime code was **removed from the daemon** and split into small, specialized tools.

### Today's architecture

```
 Docker client (CLI)        → docker commands
        │
 Docker daemon (dockerd)    → API and other features
        │
 containerd                 → container supervisor: start | stop | pause | rm …
        │
 shim  shim  shim  shim     → enables daemonless containers
 runc  runc  runc  runc     → container runtime (talks to kernel primitives)
  ▭     ▭     ▭     ▭       → running containers
```

| Component | Job |
|---|---|
| **runc** | Has a single purpose: **create containers**. It's the reference OCI runtime (built from libcontainer). |
| **containerd** | Manages the **container lifecycle**: start, stop, pause, delete… |
| **shim** (`containerd-shim`) | Once runc exits, the shim becomes the **container's parent**. It keeps STDIN/STDOUT streams open and reports the container's exit status back to the daemon. |

---

## 10. What Happens When You Run a Container?

```bash
docker container run -it centos:latest /bin/bash
```

1. You type `docker run` into the **Docker CLI**.
2. The client converts it into an **API request** and POSTs it to the daemon's API endpoint.
3. The daemon calls **containerd** to start a new container.
4. containerd can't create containers itself — it hands the image (an **OCI bundle**) to **runc**.
5. runc talks to the **kernel** to set up everything a container needs (**namespaces, cgroups**…).
6. The container process starts as a **child of runc** — and as soon as it's started, **runc exits**.
7. The **containerd-shim** becomes the container's parent process.

```mermaid
sequenceDiagram
    participant CLI as Docker client
    participant D as dockerd
    participant C as containerd
    participant S as shim
    participant R as runc
    participant K as Kernel
    CLI->>D: POST /containers/create + start (REST API)
    D->>C: start a new container
    C->>S: start shim
    S->>R: create container from OCI bundle
    R->>K: set up namespaces, cgroups…
    R-->>S: container process started, runc exits
    Note over S: shim is now the container's parent
```

### Anatomy of `docker run`
```
docker container run   <options>   <image>:<tag>    <app>
docker run             -it         centos:latest    /bin/bash
```
- `docker run` → start a **new container**
- `-it` → make it **interactive** and attach your shell to the container's terminal
- `centos:latest` → the image to base it on
- `/bin/bash` → the **process to run** inside the container

Inside the container, `ps aux` shows your command as **PID 1**:
```
USER  PID  ... COMMAND
root    1  ... /bin/bash
root   15  ... ps aux
```

---

## 11. Lab: `docker run` Flags

```bash
docker run -it centos:latest /bin/bash
docker run -it ubuntu:latest /bin/bash
ps aux                 # bash is PID 1
exit                   # or Ctrl+D → bash ends → the container STOPS

docker ps              # running containers
docker ps -a           # all containers (including exited)
docker container ls    # same as docker ps
```

### Image not found locally? Docker pulls it automatically
```bash
docker run -it busybox:latest /bin/sh
# Unable to find image 'busybox:latest' locally
# latest: Pulling from library/busybox ...
```

> ⚠️ Minimal images like **busybox** and **alpine** have **no `bash`** — use `/bin/sh`.
> `docker run -it alpine /bin/bash` → error: executable file not found.

### Exiting with or without stopping

| Action | Result |
|---|---|
| `Ctrl+D` / `exit` | Ends PID 1 → **container stops** |
| `Ctrl+P` then `Ctrl+Q` | **Detaches** → container keeps running |

### Background, names and custom commands
```bash
docker run -itd centos                       # -d: start detached (in the background)
docker run -itd --name mycentos centos:8     # give it a name
docker run -it --name cent2 centos:8 top     # run "top" instead of the default bash
docker run -it --name cent3 centos:8 ping 8.8.8.8
docker run -d --name mynginx nginx           # nginx is now listening on port 80 inside the container
docker ps --no-trunc                         # full IDs and full commands
```

> ⚠️ `docker run -it --name test nginx /bin/bash` **replaces** nginx's default command — you get a shell, but **nginx is not running**. The command you pass always overrides the image's default.

### Logging in to Docker Hub
```bash
docker login        # prompts for your Docker Hub username and password/access token
```
> 🔐 Credentials are saved in `~/.docker/config.json` (only base64-encoded, **not** encrypted). Prefer a Docker Hub **access token** instead of your password, and never write credentials in notes or commit them to Git.

### Pulling through a registry mirror
If Docker Hub isn't reachable, prefix the image with a mirror address:
```bash
docker pull <mirror-address>/alpine
docker run -it <mirror-address>/alpine /bin/sh
```

### Exercise
1. Run a container from `centos:latest` and exit **without stopping** it (`Ctrl+P` `Ctrl+Q`).
2. Run a `centos` container in the background with `-d`.
3. Give the container a name with `--name`.
4. Check `docker ps`.
5. Run another `centos` container with `top` as its command instead of `/bin/bash`.

---

## 12. Lab: Seeing the Engine Components & Live Restore

### See the components on the host
```bash
ps aux | grep docker        # dockerd
ps aux | grep container     # containerd (+ a containerd-shim per running container)
docker run -itd --name cent1 centos:8
ps aux | grep container     # a new containerd-shim process appeared for cent1
```

### Exercise — what happens to containers when the daemon stops?

**Without live restore:**
```bash
docker rm -f $(docker ps -qa)
docker info | grep -i "live restore"     # Live Restore Enabled: false
docker run -d --name mynginx nginx
ps aux | grep nginx                      # nginx processes are running on the host
curl 172.17.0.2                          # ✅ nginx welcome page
sudo systemctl stop docker
curl 172.17.0.2                          # ❌ no response — the container was stopped too
ps aux | grep nginx                      # nginx is gone
```

**With live restore:**
```bash
sudo vim /etc/docker/daemon.json
```
```json
{
  "live-restore": true
}
```
```bash
sudo systemctl restart docker
docker info | grep -i "live restore"     # Live Restore Enabled: true

docker rm -f $(docker ps -qa)
docker run -d --name mynginx nginx
curl 172.17.0.2                          # ✅
sudo systemctl stop docker
systemctl status docker                  # inactive
curl 172.17.0.2                          # ✅ still answers!
ps aux | grep nginx                      # nginx still running — kept alive by the shim
```

> 💡 Find a container's IP with `docker inspect -f '{{.NetworkSettings.IPAddress}}' mynginx` (the first container on the default bridge usually gets `172.17.0.2`).
> More on live restore and daemonless containers in [Session 03](../03-container-management-and-resources/README.md).

---

## 13. Command Cheat Sheet

| Command | Description |
|---|---|
| `sudo usermod -aG docker $USER` | Allow your user to run Docker without sudo (re-login after) |
| `docker run hello-world` | Test the installation |
| `docker run -it <image> /bin/bash` | Interactive container with a bash shell |
| `docker run -it <image> /bin/sh` | Same, for minimal images (alpine, busybox) |
| `docker run -itd --name <n> <image>` | Detached, named container |
| `docker run -it <image> <command>` | Override the default command (e.g. `top`, `ping`) |
| `Ctrl+P` `Ctrl+Q` | Detach without stopping |
| `Ctrl+D` / `exit` | Exit and stop the container |
| `docker ps` / `docker container ls` | Running containers |
| `docker ps -a` | All containers |
| `docker ps --no-trunc` | Untruncated output |
| `docker login` | Log in to Docker Hub |
| `ps aux \| grep container` | See containerd and shim processes on the host |
| `/etc/docker/daemon.json` → `"live-restore": true` | Keep containers running when the daemon stops |

---

## 14. Quiz

Answers are hidden — click to reveal.

**Q1.** You run `docker run nginx` and the image isn't on your machine. What does Docker do?

<details><summary>Answer</summary>

It searches Docker Hub, downloads the image layers, then creates and starts the container.
</details>

**Q2.** A normal user gets *permission denied … /var/run/docker.sock*. How do you fix it, and what's the security trade-off?

<details><summary>Answer</summary>

`sudo usermod -aG docker $USER`, then log out and back in. Trade-off: the `docker` group is effectively **root access** on the host.
</details>

**Q3.** Give three differences between containers and virtual machines.

<details><summary>Answer</summary>

Any three: containers share the host kernel (VMs each have their own OS); containers start in seconds (VMs in minutes); images are layered and version-controllable; many more containers than VMs fit on one machine; many containers can run from one image.
</details>

**Q4.** True or false: a container has its own kernel.

<details><summary>Answer</summary>

**False.** Each container has its own root filesystem, but all containers share the **host's kernel**.
</details>

**Q5.** Name two reasons to run containers on bare metal and two reasons not to.

<details><summary>Answer</summary>

For: better performance (no hypervisor), more containers per server, fewer layers to manage, lower cost.
Against: most clouds only offer VMs, physical upgrades are hard, no VM-style rollback/snapshots, containers are OS-dependent.
</details>

**Q6.** How does Docker solve the "dependency conflict" problem?

<details><summary>Answer</summary>

Each container carries its own libraries and dependencies, so applications that need different versions of the same library don't interfere with each other.
</details>

**Q7.** What is the main difference between LXC and Docker containers?

<details><summary>Answer</summary>

LXC provides **system containers** that can run many applications/services (like a lightweight VM). Docker is designed around **application containers** — one application per container.
</details>

**Q8.** What is the Moby project?

<details><summary>Answer</summary>

Docker's open-source upstream project — a framework of components for assembling container platforms. Docker CE/EE are built from it.
</details>

**Q9.** What's the difference between cgroups and namespaces?

<details><summary>Answer</summary>

**cgroups** limit and measure how much of a resource processes can **use** (CPU, memory, I/O). **Namespaces** limit what processes can **see** (process tree, network, users, mounts).
</details>

**Q10.** Why did Docker replace LXC with libcontainer?

<details><summary>Answer</summary>

LXC was Linux-specific and relying on an external tool for such a core function was a risk. libcontainer is Docker's own platform-agnostic library for using the kernel's container features.
</details>

**Q11.** Put these in order from the user down to the container: `runc`, `docker CLI`, `containerd`, `dockerd`, `shim`.

<details><summary>Answer</summary>

`docker CLI` → `dockerd` → `containerd` → `shim` → `runc` → container.
</details>

**Q12.** After a container starts, `runc` exits. Who becomes the container's parent process, and what does it do?

<details><summary>Answer</summary>

The **containerd-shim**. It keeps the container's STDIN/STDOUT open and reports its exit status back to the daemon — which is what makes daemonless containers possible.
</details>

**Q13.** In `docker run -it centos:latest /bin/bash`, what does each part do?

<details><summary>Answer</summary>

`run` → start a new container; `-it` → interactive with a terminal attached; `centos:latest` → the image; `/bin/bash` → the process to run inside (PID 1).
</details>

**Q14.** `docker run -it alpine /bin/bash` fails. Why, and what should you run instead?

<details><summary>Answer</summary>

Alpine is a minimal image with no `bash`. Use `docker run -it alpine /bin/sh`.
</details>

**Q15.** You're in a container's shell. How do you leave it **without** stopping the container?

<details><summary>Answer</summary>

Press `Ctrl+P` then `Ctrl+Q`. (`exit` or `Ctrl+D` would stop it.)
</details>

**Q16.** You run `docker run -d --name web nginx /bin/bash`. Is nginx serving pages?

<details><summary>Answer</summary>

No. The `/bin/bash` you passed **replaces** the image's default command, so nginx never starts (and without `-it`, bash exits immediately and the container stops).
</details>

**Q17.** Without live restore, what happens to running containers when you run `systemctl stop docker`? And with live restore?

<details><summary>Answer</summary>

Without live restore they're **stopped** too. With `"live-restore": true` in `/etc/docker/daemon.json`, they **keep running** while the daemon is down.
</details>

**Q18.** Where does `docker login` store your credentials, and why should you be careful?

<details><summary>Answer</summary>

In `~/.docker/config.json`, only base64-encoded (not encrypted). Anyone who can read that file can recover them — use an access token and never put credentials in notes or Git.
</details>

---

⬅️ Previous: [Session 01](../01-devops-and-docker-intro/README.md) · 🏠 [Main index](../README.md) · ➡️ Next: [Session 03](../03-container-management-and-resources/README.md)
