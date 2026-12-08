# Session 03 — Docker Daemon, Storage Drivers & Managing Containers

> **Goal of this session:** understand what the Docker daemon actually does (and why containers can survive without it), how container storage works under the hood, how to list / limit / inspect / delete containers and images, and how to work *inside* containers with `attach`, `exec` and `cp`.

---

## Table of Contents

1. [Daemonless Containers & Live Restore](#1-daemonless-containers--live-restore)
2. [What Is the Daemon For?](#2-what-is-the-daemon-for)
3. [Storage Drivers](#3-storage-drivers)
4. [docker.sock — How the Client Talks to the Daemon](#4-dockersock--how-the-client-talks-to-the-daemon)
5. [Creating & Listing Containers](#5-creating--listing-containers)
6. [Runtime Resource Constraints (CPU, Memory, Swap, Disk)](#6-runtime-resource-constraints-cpu-memory-swap-disk)
7. [Monitoring with `docker stats`](#7-monitoring-with-docker-stats)
8. [Image Naming, Tagging & Dangling Images](#8-image-naming-tagging--dangling-images)
9. [Searching Images & Multi-Architecture Images](#9-searching-images--multi-architecture-images)
10. [`docker inspect`](#10-docker-inspect)
11. [Deleting Containers & Images](#11-deleting-containers--images)
12. [Lab: Where Does a Container's Data Live? (overlay2)](#12-lab-where-does-a-containers-data-live-overlay2)
13. [`docker attach` vs `docker exec`](#13-docker-attach-vs-docker-exec)
14. [`docker cp` — Copying Files In and Out](#14-docker-cp--copying-files-in-and-out)
15. [Lab: Running a Script Inside a Container](#15-lab-running-a-script-inside-a-container)
16. [Command Cheat Sheet](#16-command-cheat-sheet)
17. [Quiz](#17-quiz)

---

## 1. Daemonless Containers & Live Restore

Early Docker had one big monolithic daemon that did everything — including running containers. Today, the code that actually runs containers has been **moved out of the daemon** into separate components:

| Component | Role |
|---|---|
| `dockerd` | The Docker daemon — API, images, networking, volumes, orchestration |
| `containerd` | Manages the container lifecycle (start, stop, pause, delete) |
| `containerd-shim` | Sits between containerd and each running container; keeps the container alive and holds its STDIN/STDOUT if containerd/dockerd restarts |
| `runc` | Low-level OCI runtime that actually creates the container (using namespaces & cgroups), then exits |

**Why it matters — "daemonless containers":** because the runtime is decoupled from `dockerd`, you can **upgrade or restart the Docker daemon without killing running containers**.

### Live restore
By default, when the Docker daemon stops, **it stops all running containers too**. With **live restore** enabled, containers **keep running** while the daemon is down.

```bash
sudo vim /etc/docker/daemon.json
```
```json
{
  "live-restore": true
}
```
```bash
sudo systemctl reload docker
```

> Live restore works for Linux containers (including Linux containers on Docker Desktop for Windows), not Windows containers.

### Exercise — test live restore
```bash
# 1. enable live-restore (above)
sudo docker run -d --name web nginx       # 2. run nginx in the background
ps aux | grep nginx                       # 3. nginx processes are visible on the host
sudo systemctl stop docker                # 4. stop the daemon
ps aux | grep nginx                       # 5. nginx is STILL running
sudo systemctl start docker               # 6. start the daemon again
sudo docker ps                            # 7. container is still Up
```
> 💡 On Ubuntu, stopping `docker.service` may print a warning that `docker.socket` can re-activate it — that's normal.

---

## 2. What Is the Daemon For?

If containers can run without it, what does `dockerd` still do?

- Image management (pull, push, store)
- Image builds
- Authentication (to registries)
- Security
- Core networking
- Orchestration (Swarm)

---

## 3. Storage Drivers

Every container gets its **own local storage area** where all its read/write operations happen. That area is managed by the **storage driver** (also called the *graph driver*).

Storage drivers available on Linux:

| Driver | Notes |
|---|---|
| `overlay2` | ✅ The recommended default on modern Linux |
| `aufs` | The original/oldest driver (legacy) |
| `devicemapper` | Used on older RHEL/CentOS with older kernels (deprecated) |
| `btrfs` | Used on SUSE / btrfs filesystems |
| `zfs` | For ZFS filesystems |

**Which one to use:**

| OS | Driver |
|---|---|
| RHEL with 4.x+ kernel & Docker 17.06+ | `overlay2` |
| RHEL with older kernel / older Docker | `devicemapper` |
| Ubuntu with 4.x+ kernel | `overlay2` |
| Ubuntu with older kernel | `aufs` |
| SUSE Linux Enterprise Server | `btrfs` |

**Changing the storage driver** — set it in `/etc/docker/daemon.json` and restart Docker:
```json
{
  "storage-driver": "overlay2"
}
```

> ⚠️ After switching drivers, existing images and containers become **invisible**. To keep them: `docker save` the images → push them to a registry → change the driver → restart Docker → pull the images back → re-create the containers.

Check the current driver:
```bash
docker info | grep -i "storage driver"
```

---

## 4. docker.sock — How the Client Talks to the Daemon

Docker has two main components:
- the **Docker client** (`docker` CLI)
- the **Docker daemon** (`dockerd`, also called the *server* or *engine*)

On Linux, the client talks to the local daemon through a **Unix socket**: `/var/run/docker.sock`. The client can also talk to a **remote** daemon over **TCP**.

```
 [ docker CLI ] ──unix socket (/var/run/docker.sock)──► [ dockerd ]     (same host)
 [ docker CLI ] ─────────────── TCP ──────────────────► [ dockerd ]     (remote host)
```

> 🔐 Anyone who can write to `docker.sock` effectively has **root** on the host — protect it.

---

## 5. Creating & Listing Containers

```bash
docker create centos          # create a container but DON'T start it (status: Created)
docker run -itd --name cent4 centos:8   # create + start, interactive TTY, detached
```

| Flag | Meaning |
|---|---|
| `-i` | Keep STDIN open (interactive) |
| `-t` | Allocate a pseudo-terminal |
| `-d` | Detached — run in the background |
| `--name` | Give the container a name (otherwise Docker generates one like `pensive_ei`) |

### `docker ps` options

| Command | Shows |
|---|---|
| `docker ps` | Running containers only |
| `docker ps -a` | All containers (running, exited, created) |
| `docker ps -a -f status=exited` | Filter by status (`created`, `running`, `paused`, `exited`…) |
| `docker ps -q` | IDs of running containers only |
| `docker ps -qa` | IDs of all containers |
| `docker ps -n 2` | The last 2 created containers |
| `docker ps -l` | The latest created container |
| `docker ps -s` | Adds a SIZE column: writable-layer size + `(virtual …)` = image size |
| `docker ps --no-trunc` | Don't truncate IDs and commands |

---

## 6. Runtime Resource Constraints (CPU, Memory, Swap, Disk)

By default a container can use **all** of the host's resources. Limits are enforced by the kernel's **cgroups**.

### Memory & swap

```bash
docker run -itd --name test1 -m 400M centos:8                      # RAM limit 400 MB
docker run -itd --name test5 -m 500M --memory-swap 1G centos:8     # 500 MB RAM + 500 MB swap
docker run -it -m 400M --memory-swap -1 ubuntu:22.04 /bin/bash     # 400 MB RAM + unlimited swap
```

> ⚠️ `--memory-swap` is the **total of memory + swap**, not swap alone.
> `-m 500M --memory-swap 1G` → 500 MB RAM **+ 500 MB** swap.
> `-m 300M --memory-swap 5G` → 300 MB RAM **+ 4.7 GB** swap.

### CPU pinning

```bash
lscpu                                                       # how many cores do I have?
docker run -itd --name c0 --cpuset-cpus="0"   centos:8      # only core 0
docker run -itd --name c01 --cpuset-cpus="0-1" centos:8     # cores 0 and 1 (range)
docker run -itd --name c13 --cpuset-cpus="1,3" centos:8     # cores 1 and 3 (list)
docker run -itd --name mynginx --cpuset-cpus="0,1" -m 500M nginx
```

> On a 2-core VM, `--cpuset-cpus="2"` **fails** — cores are numbered from 0, so only `0` and `1` exist.

> 💡 There are more CPU options (`--cpus`, `--cpu-shares`, `--cpu-quota`…). Type `docker run --cpu` + **Tab Tab** to list them (needs `bash-completion`).

### Changing limits on an existing container

```bash
docker update --help
docker update --memory 600M test1
```
> ⚠️ If the container already has a `--memory-swap` limit, the new memory value must stay below it — otherwise update both: `docker update --memory 1G --memory-swap 2G test5`.

### Disk size per container (`--storage-opt`)

```bash
docker run -it --name test1 --storage-opt size=5G centos:8
```

This fails by default with:
```
Error response from daemon: --storage-opt is supported only for overlay over xfs with 'pquota' mount option.
```

**Why:** with `overlay2`, a per-container disk quota is only possible when the **backing filesystem is XFS** mounted with **project quotas (`pquota`)**. It does **not** work on ext4.

**Fix (only if `/` is XFS):**
```bash
docker info | grep -i "backing filesystem"   # must be: xfs
df -hT                                        # check the filesystem type of /
mount | grep xfs                              # look for "noquota"

# ⚠️ Take a VM snapshot first — a wrong GRUB line can make the machine unbootable!
sudo vim /etc/default/grub
#   GRUB_CMDLINE_LINUX_DEFAULT="rootflags=uquota,pquota"

sudo grub-mkconfig -o /boot/grub/grub.cfg     # Ubuntu  (RHEL/CentOS: grub2-mkconfig -o /boot/grub2/grub.cfg)
sudo reboot

mount | grep xfs                              # should now show usrquota,prjquota
docker run -it --name test2 --storage-opt size=5G centos:8
df -h                                          # inside the container: / is now 5G
```

### Exercise — limit a container and watch it
```bash
docker run -it --name myc --cpuset-cpus="1" -m 300M --memory-swap 5G centos:8
df -h
yes > /dev/null &     # burn CPU in the background
top                   # press 1 to see per-core usage
# detach without stopping:  Ctrl+P  then  Ctrl+Q
docker stats
```

> ❓ **Why can CPU % in `docker stats` go above 100%?** The percentage is relative to **one core**. A container allowed to use 2 cores can show up to 200%, 4 cores up to 400%, etc. Pinned to a single core (`--cpuset-cpus="1"`) it tops out at ~100%.

---

## 7. Monitoring with `docker stats`

Live stream of resource usage per container: CPU %, memory usage / limit, memory %, network I/O, block I/O, PIDs.

```bash
docker stats                       # all running containers, live
docker stats cent1                 # one container
docker stats cent2 mynginx         # several containers
docker stats --no-stream           # print one snapshot and exit
```
> The **MEM USAGE / LIMIT** column shows the `-m` limit you set (or total host RAM if none).

---

## 8. Image Naming, Tagging & Dangling Images

Image name format: `repository:tag` → e.g. `centos:8`, `nginx:latest`.

- If you **omit the tag**, Docker assumes **`latest`**.
- `latest` is just a tag name — it does **not** guarantee the newest version.
- One image can have **many tags** (all pointing to the same IMAGE ID).

```bash
docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
docker tag centos:latest mycentos:v1
docker tag 5435658a63ac myimage:v1        # you can also tag by image ID
docker images                             # both names share the same IMAGE ID
```

### Dangling images
An image that **no longer has a tag** — shown as `<none>:<none>`. Usually happens when you build/tag a new image with a tag that already existed, or untag an image.

```bash
docker image ls --filter dangling=true    # list dangling images
docker image prune                        # delete all dangling images
```

---

## 9. Searching Images & Multi-Architecture Images

### Search Docker Hub from the CLI
```bash
docker search nginx
docker search alpine
```
Columns: NAME, DESCRIPTION, STARS, **OFFICIAL**. `[OK]` under OFFICIAL = an **official image** — vetted by Docker, kept up to date, secure, documented and following best practices. You can also browse at [hub.docker.com](https://hub.docker.com).

### Multi-architecture images
One tag (e.g. `golang:latest`) can support many platforms — `amd64/linux`, `arm64/linux`, `s390x/linux`, `amd64/windows`…

The registry stores:
- a **manifest list** — one entry per platform
- a **manifest** per platform — its config + layers

When you pull, Docker reads the manifest list, picks the entry matching **your** architecture, and downloads that manifest's layers. Same command, correct image on any machine.

---

## 10. `docker inspect`

Returns **all low-level details** (JSON) of an image or container.

```bash
docker inspect centos          # an image
docker inspect mynginx         # a container
```

Useful sections: `Id`, `State`, `Mounts`, `Config`, `NetworkSettings` (IP address!), `GraphDriver` (where the files live), `HostConfig` (limits, log config…).

Extract a single value with `-f` (Go template):
```bash
docker inspect -f '{{.NetworkSettings.IPAddress}}' mynginx
docker inspect -f '{{.GraphDriver.Data.UpperDir}}' cent1
```

---

## 11. Deleting Containers & Images

### Containers

```bash
docker rm cent4                    # remove a STOPPED container (error if it's running)
docker rm <container_id>
docker rm -f cent4                 # force-remove, even if running
docker rm -f $(docker ps -qa)      # remove ALL containers, running or not
docker rm -v mycontainer           # also remove its anonymous volumes
```
> Exiting the main shell (`Ctrl+D`) **stops** the container; `docker rm` then deletes it and everything in its writable layer.

### Images

```bash
docker rmi mycentos:v1             # removes only that TAG if other tags point to the same image ("Untagged")
docker rmi centos:latest           # error if a container (even a stopped one) uses it
docker rmi -f centos:latest        # force: the tag is removed, image may become <none> (dangling)
```

### Lab — what happens when you force-delete an image that's in use?

| Step | Result |
|---|---|
| `docker rmi -f centos:latest` while `cent1` is running from it | The image is only **untagged** → becomes dangling `<none>` |
| `docker rmi <dangling_id>` | ❌ Error — image is used by a **running** container, even `-f` can't remove it |
| `docker stop cent1`, then `docker rmi -f <dangling_id>` | ✅ Disappears from `docker images` and `docker images -a` |
| `docker ps -a` | `cent1` still exists and still shows the old image ID |
| `docker start cent1` | ✅ Starts fine — its **layers are still on disk** because the container depends on them |
| `docker run --name cent2 <dangling_id>` | ❌ Fails — the image reference is gone, so no **new** containers can be created from it |
| `docker pull centos` | Very fast — layers already exist locally (`Already exists`) |

> **Lesson:** deleting an image deletes its *name/reference*. The actual layers are kept as long as any container still needs them.

---

## 12. Lab: Where Does a Container's Data Live? (overlay2)

```bash
docker run -it --name cent1 centos
cd /home && touch test.txt && echo hello > test.txt
```

In a **second terminal**, on the host:
```bash
sudo -i
docker inspect -f '{{.GraphDriver.Data.UpperDir}}' cent1   # find the container's writable layer
cd /var/lib/docker/overlay2/<id>/diff
ls home/                     # test.txt is here!
touch home/test2.txt         # create a file from the HOST side
```

Back inside the container:
```bash
ls /home                     # test.txt AND test2.txt — the container sees the host-side change
```

Now exit (`Ctrl+D`) and run `docker rm cent1` → the `/var/lib/docker/overlay2/<id>` directory is **deleted**, along with all the files.

> **Lesson:** a container's changes live in its **writable layer** (`diff/` = the "upper" dir of the overlay mount). Remove the container and that data is gone — this is why we need **volumes** (later session).

---

## 13. `docker attach` vs `docker exec`

### `docker attach`
Connects your terminal to the **main process (PID 1)** of a running container — its STDIN, STDOUT and STDERR.

```bash
docker attach cent1
docker attach mynginx     # you just see nginx's output; you can't type commands
```

- Everyone attached to the same container sees the **same session** (it's like screen-sharing the main process).
- `Ctrl+D` / `exit` ends the main process → **the container stops**.
- `Ctrl+P` then `Ctrl+Q` → **detach** and leave the container running.

### `docker exec`
Starts a **new, separate process** inside a running container.

```bash
docker exec -it cent2 echo hello                 # one-off command
docker exec -it mynginx curl localhost           # test nginx from inside
docker exec -it mynginx ls /var                  # list a directory
docker exec -it -w /var mynginx ls               # same, using -w (working dir)
docker exec -it mynginx /bin/bash                # open a NEW shell inside
docker exec -it cent2 /bin/sh                    # use sh if bash isn't installed
docker exec -it -e myvar=123 mynginx bash        # env var only for THIS exec session
```

- Exiting an `exec` shell only ends **that** process → the container keeps running.
- Minimal images often lack editors (`vim`, `nano`, `vi`) — use `docker cp` to edit files from the host instead.

| | `docker attach` | `docker exec` |
|---|---|---|
| Connects to | The existing main process (PID 1) | A **new** process |
| Shared between users? | Yes — everyone sees the same thing | No — each exec is independent |
| `exit` / `Ctrl+D` | Stops the container | Only closes that shell |
| Typical use | Watch / interact with the main process | Debugging, running commands, opening a shell |

### Exercise — attach vs exec (two terminals)
```bash
# Terminal 1
docker run -itd --name mycon ubuntu
docker exec -it mycon bash
ps aux            # bash (PID 1) + your new bash (another PID) + ps
# Ctrl+D          → only the exec shell ends
docker ps         # mycon is still Up

# Terminal 1 and Terminal 2
docker attach mycon      # in BOTH terminals
# type in one → the same text and output appear in the other
# Ctrl+P Ctrl+Q to detach

docker exec -it mycon bash   # separate session, independent of the attached ones
```

---

## 14. `docker cp` — Copying Files In and Out

Works with **running or stopped** containers.

```bash
docker cp [OPTIONS] SRC_PATH CONTAINER:DEST_PATH     # host → container
docker cp [OPTIONS] CONTAINER:SRC_PATH DEST_PATH     # container → host
```

```bash
> myfile                                   # create an empty file on the host
docker cp myfile cent2:/home               # host → container
docker exec -it cent2 ls /home

docker cp cent2:/home/myfile2 .            # container → host (current dir)

docker cp -a myfile ubuntu1:/tmp           # -a = archive mode: copy all UID/GID info
```

### Lab — file ownership (UID/GID)
Linux stores file ownership as **numbers** (UID/GID), not names. The *name* is looked up in `/etc/passwd` of whichever system is reading the file.

| Where | What `ls -l` shows for a file owned by host UID 1000 |
|---|---|
| Host | `devops` (UID 1000 on the host) |
| CentOS container | `1000` — no user with UID 1000 exists there |
| Ubuntu container | `ubuntu` — the Ubuntu image ships with a user `ubuntu` = UID 1000 |
| CentOS container after `useradd ali` | `ali` — the new user got UID 1000 |

```bash
cat /etc/passwd | grep 1000     # who is UID 1000 here?
chown root:root f1              # change ownership inside the container
```

> **Lesson:** the same UID can mean different users on the host and inside containers — this matters a lot later for volumes and security.

---

## 15. Lab: Running a Script Inside a Container

```bash
docker run -itd --name cent5 centos

# on the host
vim myscript.sh
```
```bash
#!/bin/bash
echo "hello docker" > /home/script.out
```
```bash
docker cp myscript.sh cent5:/home                     # copy it in
docker exec -it cent5 chmod +x /home/myscript.sh      # make it executable
docker exec -it cent5 /home/myscript.sh               # run it — without entering the container
docker exec -it cent5 cat /home/script.out            # → hello docker
```

---

## 16. Command Cheat Sheet

| Command | Description |
|---|---|
| `docker create <image>` | Create a container without starting it |
| `docker ps -a -f status=exited` | List containers by status |
| `docker ps -q` / `-qa` | IDs of running / all containers |
| `docker ps -n 2` / `-l` | Last N / latest created container |
| `docker ps -s` | Show container size |
| `docker ps --no-trunc` | Full IDs and commands |
| `docker run -m 400M` | Memory limit |
| `docker run -m 500M --memory-swap 1G` | Memory + swap total limit |
| `docker run --cpuset-cpus="0-1"` | Pin to specific CPU cores |
| `docker run --storage-opt size=5G` | Disk quota (overlay2 on XFS + pquota only) |
| `docker update --memory 600M <c>` | Change limits of an existing container |
| `docker stats [--no-stream] [c…]` | Live resource usage |
| `docker tag <src> <target:tag>` | Add a new name/tag to an image |
| `docker image ls --filter dangling=true` | List dangling images |
| `docker image prune` | Remove dangling images |
| `docker search <term>` | Search Docker Hub |
| `docker inspect <image/container>` | Full JSON details |
| `docker inspect -f '{{...}}' <c>` | Extract one field |
| `docker rm [-f] [-v] <c>` | Remove container (force / with volumes) |
| `docker rm -f $(docker ps -qa)` | Remove all containers |
| `docker rmi [-f] <image>` | Remove/untag an image |
| `docker attach <c>` | Attach to the main process |
| `Ctrl+P` `Ctrl+Q` | Detach without stopping |
| `docker exec -it [-w dir] [-e VAR=x] <c> <cmd>` | Run a new process in a container |
| `docker cp [-a] <src> <c>:<dest>` | Copy host → container |
| `docker cp <c>:<src> <dest>` | Copy container → host |

---

## 17. Quiz

Answers are hidden — click to reveal.

**Q1.** What does "daemonless containers" mean, and what's its main benefit?

<details><summary>Answer</summary>

The container runtime (containerd, shim, runc) is decoupled from `dockerd`. The main benefit: you can restart or upgrade the Docker daemon **without stopping running containers** (when live restore is enabled).
</details>

**Q2.** Which file and which setting enable live restore?

<details><summary>Answer</summary>

`/etc/docker/daemon.json` → `{ "live-restore": true }`, then `systemctl reload docker`.
</details>

**Q3.** Match each component to its job: `containerd`, `runc`, `containerd-shim`.

<details><summary>Answer</summary>

- `containerd` → manages the container lifecycle
- `runc` → low-level runtime that actually creates the container using namespaces/cgroups, then exits
- `containerd-shim` → keeps each container running and holds its I/O, so containerd/dockerd can restart without killing it
</details>

**Q4.** What is the recommended storage driver on modern Linux, and what happens to your images if you change the driver?

<details><summary>Answer</summary>

`overlay2`. After changing it, existing images and containers are no longer visible — you need to save/push them first and pull/load them again afterwards.
</details>

**Q5.** How does the Docker client talk to a local daemon on Linux?

<details><summary>Answer</summary>

Through the Unix socket `/var/run/docker.sock` (or over TCP for a remote daemon).
</details>

**Q6.** What's the difference between `docker ps -q`, `docker ps -qa` and `docker ps -l`?

<details><summary>Answer</summary>

`-q` → IDs of running containers; `-qa` → IDs of all containers; `-l` → the latest created container.
</details>

**Q7.** A container is started with `-m 300M --memory-swap 1G`. How much swap can it use?

<details><summary>Answer</summary>

**700 MB.** `--memory-swap` is the total of memory + swap: 1G − 300M = 700M of swap.
</details>

**Q8.** Your VM has 2 CPU cores. What happens with `--cpuset-cpus="2"`?

<details><summary>Answer</summary>

It fails — cores are numbered from 0, so only cores `0` and `1` exist.
</details>

**Q9.** Why does `docker run --storage-opt size=5G ...` give an error on a default installation?

<details><summary>Answer</summary>

With `overlay2`, per-container disk quotas only work when the backing filesystem is **XFS mounted with `pquota`**. On ext4, or XFS without project quotas, it's not supported.
</details>

**Q10.** In `docker stats`, a container shows 180% CPU. Is that a bug?

<details><summary>Answer</summary>

No. CPU % is relative to a single core, so a container using almost 2 cores shows ~200%.
</details>

**Q11.** Does the `latest` tag always point to the newest version of an image?

<details><summary>Answer</summary>

No. `latest` is just the default tag name used when no tag is specified — it's not automatically updated to the newest version.
</details>

**Q12.** What is a dangling image and how do you remove all of them?

<details><summary>Answer</summary>

An image with no tag (`<none>:<none>`). Remove them all with `docker image prune`.
</details>

**Q13.** You run `docker rmi mycentos:v1`, but the output says only *Untagged* and the image still exists. Why?

<details><summary>Answer</summary>

Another tag (e.g. `centos:latest`) still points to the same image ID, so Docker only removed that one tag.
</details>

**Q14.** You force-deleted an image while a stopped container still used it. Can you still start that container? Can you create a new container from that image ID?

<details><summary>Answer</summary>

You can still **start** the existing container — its layers remain on disk because it depends on them. You **can't** create a new container from that image, because the image reference is gone.
</details>

**Q15.** Where on the host can you find the files a container wrote, and how do you find the exact path?

<details><summary>Answer</summary>

Under `/var/lib/docker/overlay2/<id>/diff` (the writable "upper" layer). Find it with `docker inspect -f '{{.GraphDriver.Data.UpperDir}}' <container>`.
</details>

**Q16.** You're attached to a container with `docker attach` and press `Ctrl+D`. What happens? How should you leave instead?

<details><summary>Answer</summary>

`Ctrl+D` ends the main process, so the **container stops**. To leave it running, detach with **`Ctrl+P` then `Ctrl+Q`**.
</details>

**Q17.** Two people run `docker attach mycon` at the same time, and a third runs `docker exec -it mycon bash`. Who sees what?

<details><summary>Answer</summary>

The two attached users share the same session (PID 1) and see each other's input/output. The `exec` user has a separate, independent process and sees neither.
</details>

**Q18.** How do you run `ls` inside `/var` of a container without entering it, in two different ways?

<details><summary>Answer</summary>

`docker exec -it <c> ls /var` or `docker exec -it -w /var <c> ls`.
</details>

**Q19.** A file owned by UID 1000 on the host is copied into a CentOS container and shows owner `1000`, but in an Ubuntu container it shows `ubuntu`. Why?

<details><summary>Answer</summary>

Ownership is stored as a number. Each system maps UIDs to names using its own `/etc/passwd`: the CentOS image has no user with UID 1000, while the Ubuntu image has a user `ubuntu` with UID 1000.
</details>

**Q20.** Write the steps to run a script inside a container without ever opening a shell in it.

<details><summary>Answer</summary>

```bash
docker cp myscript.sh <c>:/home
docker exec <c> chmod +x /home/myscript.sh
docker exec <c> /home/myscript.sh
```
</details>

---

⬅️ Previous: [Session 02](../02-docker-engine-architecture/README.md) · 🏠 [Main index](../README.md) · ➡️ Next: [Session 04](../04-container-lifecycle-images-logging/README.md)
