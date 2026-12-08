# Session 04 — Container Lifecycle, Building Images from Containers & Logging

> **Goal of this session:** control the full container lifecycle (stop, wait, start, restart, kill, pause), work with environment variables, logs and events, turn containers into images (`commit`), move images between machines (`save`/`load`, `export`/`import`), and configure Docker logging drivers.

---

## Table of Contents

1. [Stopping Containers: `stop`, `wait`, `kill`](#1-stopping-containers-stop-wait-kill)
2. [Starting & Restarting: `start`, `restart`](#2-starting--restarting-start-restart)
3. [Lab: Does Data Survive Stop/Start?](#3-lab-does-data-survive-stopstart)
4. [Environment Variables](#4-environment-variables)
5. [`docker logs` & `docker events`](#5-docker-logs--docker-events)
6. [`docker pause` & `unpause`](#6-docker-pause--unpause)
7. [`docker rename`](#7-docker-rename)
8. [`docker commit` — Container → Image](#8-docker-commit--container--image)
9. [Moving Images Between Machines: `save` & `load`](#9-moving-images-between-machines-save--load)
10. [`docker export` & `import`](#10-docker-export--import)
11. [`save/load` vs `export/import`](#11-saveload-vs-exportimport)
12. [The Docker Flow (Big Picture)](#12-the-docker-flow-big-picture)
13. [Docker Logging Drivers](#13-docker-logging-drivers)
14. [Command Cheat Sheet](#14-command-cheat-sheet)
15. [Quiz](#15-quiz)

---

## 1. Stopping Containers: `stop`, `wait`, `kill`

### `docker stop`
```bash
docker stop cent1              # graceful stop, default grace period = 10 s
docker stop -t 20 cent1        # wait up to 20 s before killing
```

How it works:
1. Docker sends **`SIGTERM`** to the main process (PID 1) → "please shut down cleanly".
2. If it's still running after the grace period → Docker sends **`SIGKILL`** → forced kill.

> Think of it as: *"You've got 20 seconds to say your last words."*

> ❓ **Why do some containers stop instantly and others take the full timeout?** It depends on whether PID 1 **handles `SIGTERM`**. Inside a container, PID 1 gets no default signal behavior, so a process that doesn't install its own `SIGTERM` handler simply ignores it — Docker then waits the whole grace period and sends `SIGKILL`.

### `docker wait`
Blocks until a container stops, then **prints its exit code**. Useful in scripts to be sure a container has really stopped.

```bash
# Terminal 1
docker run -itd --name cent2 centos:8 ping 8.8.8.8
docker wait cent2          # hangs here...

# Terminal 2
docker stop cent2          # → Terminal 1 now prints the exit code
```

### `docker kill`
```bash
docker kill cent1                    # sends SIGKILL immediately — no grace period
docker kill --signal=SIGHUP cent1    # send a different signal
```

### Exit codes to know

| Exit code | Meaning |
|---|---|
| `0` | Process finished successfully |
| `137` | Killed by `SIGKILL` (128 + 9) — from `docker kill` or a `docker stop` timeout |
| `143` | Terminated by `SIGTERM` (128 + 15) — a graceful stop |

---

## 2. Starting & Restarting: `start`, `restart`

```bash
docker start cent1           # start a stopped container (in the background)
docker start -a cent1        # + attach STDOUT/STDERR (you see output but can't type)
docker start -ai cent1       # + attach STDIN too → fully interactive
docker restart cent1         # stop + start
docker restart -t 15 cent1   # wait up to 15 s for the stop part
```

> `docker start -ai` ≈ `docker start` + `docker attach`.
> With only `-a`, typing `ls` gets no response — STDIN isn't attached.

---

## 3. Lab: Does Data Survive Stop/Start?

```bash
docker run -itd --name mycon alpine
touch myfile
docker cp ./myfile mycon:/home       # put a file in the container
docker stop mycon
docker run -itd --name mycon1 alpine
docker ps -a -f status=exited        # only mycon shows up
docker start mycon
docker exec -it mycon ls /home       # myfile is still there ✅
```

> **Lesson:** `stop`/`start` keep the container's writable layer. Data is only lost when the container is **removed** (`docker rm`).

---

## 4. Environment Variables

Docker automatically sets some variables in Linux containers:

| Variable | Value |
|---|---|
| `HOME` | Based on the user (e.g. `/root`) |
| `HOSTNAME` | The container's hostname (by default, its short ID) |
| `PATH` | Standard dirs: `/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin` |
| `TERM` | `xterm` if a TTY is allocated (`-t`) |

```bash
docker attach cent1
echo $HOME; echo $HOSTNAME; hostname; echo $PATH
```

### Setting your own
```bash
docker run -it --name cent3 -e myvar=123 centos:8
echo $myvar          # 123
```
A variable set with `docker run -e` belongs to the container's **main process** — it's still there after `docker start -ai cent3`.

### Exercise — `run -e` vs `exec -e` (two terminals)
```bash
# Terminal 1
docker run -it --name ubu -e myvar1=123 ubuntu
echo $myvar1     # 123
echo $myvar2     # (empty)
ps aux           # bash is PID 1

# Terminal 2
docker exec -it -e myvar2=456 ubu /bin/bash
echo $myvar1     # 123  ← inherited from the container config
echo $myvar2     # 456  ← only exists in THIS exec shell (a different PID)
```

---

## 5. `docker logs` & `docker events`

### `docker logs`
Shows what the container's **main process** wrote to STDOUT/STDERR.

```bash
docker logs mynginx
docker logs -f mynginx              # follow (live)
docker logs -ft mynginx             # follow + timestamps
docker logs --until=5s test         # only logs older than 5 seconds
docker logs cent1 | grep ls         # it's just text — pipe it anywhere
```

For an interactive `bash` container, the "logs" are your whole terminal session — the commands you typed and their output.

**Where they're stored (default `json-file` driver):**
```
/var/lib/docker/containers/<container-id>/<container-id>-json.log
```

### Exercise — logs
```bash
docker run --name test -d busybox sh -c "while true; do echo \$(date); sleep 1; done"
docker logs -ft --until=5s test
```

### `docker events`
Real-time events from the daemon for **all** containers, images, networks and volumes (the last 1000 events are kept).

```bash
# Terminal 1
docker events
# Terminal 2
docker stop my_container
# → Terminal 1 shows: container kill → container die → network disconnect → container stop
```

Filtering:
```bash
docker events --since '20m'
docker events --since '2025-11-26T03:49:29' --until '2025-11-26T04:49:29'
docker events --filter 'event=stop'
docker events --filter 'container=mynginx'
docker events --filter 'type=network'
docker events --filter 'type=volume'
```

---

## 6. `docker pause` & `unpause`

`pause` **freezes all processes** in a container (using the cgroup freezer). The container stays in `docker ps` with status `Paused` — nothing is lost, it just stops running.

```bash
docker pause cent1      # typing in its terminal does nothing
docker unpause cent1    # everything you typed is processed now
```

### Lab — pause a web server
```bash
docker run -d --name mynginx nginx
docker inspect -f '{{.NetworkSettings.IPAddress}}' mynginx   # e.g. 172.17.0.3
curl 172.17.0.3         # ✅ responds
docker pause mynginx
curl 172.17.0.3         # ⏳ hangs — no response
docker unpause mynginx  # the waiting curl now gets its answer
```

### Exercise — pause a ping
```bash
docker run -itd --name mycon --rm alpine ping 8.8.8.8   # --rm: auto-delete when it exits
docker logs -f mycon            # terminal 1: watch the ping
docker pause mycon              # terminal 2: output freezes
docker unpause mycon            # ping continues from the next sequence number
```
> The `icmp_seq` numbers continue without a gap → the process was **frozen**, not doing anything while paused.

---

## 7. `docker rename`

```bash
docker rename my_container my_newcontainer
```

---

## 8. `docker commit` — Container → Image

Creates a **new image** from a container's current state (its writable layer).

```bash
docker run -it --name cent1 centos:8
cd /home && touch myfile && echo "hello docker" > test.txt
# Ctrl+P Ctrl+Q  (detach, keep running)

docker commit cent1 mycentos:v1
docker images
docker run -it --name test mycentos:v1
cat /home/test.txt         # hello docker ✅
```

- By default, the container is **paused** while it's being committed.
- ⚠️ **Not for production.** Images built by `commit` are undocumented "black boxes". Use a **Dockerfile** instead (later session) — it's documented, repeatable and version-controlled.

### Changing the default command: `--change`
```bash
docker run -itd --name test4 nginx
docker commit --change='CMD ["/bin/bash"]' test4 myimage:v1
docker run -it --name ba1 myimage:v1     # opens bash instead of starting nginx
```
> **CMD** sets the image's **default command** = the container's main process (PID 1).
> Note: the `nginx` image is minimal — `ps` and `top` aren't installed in it.

---

## 9. Moving Images Between Machines: `save` & `load`

### Where images live on disk
```bash
sudo -i
cd /var/lib/docker/image/overlay2
cat repositories.json        # list of images on this machine
ls imagedb/content/sha256    # image configs
ls layerdb/sha256            # layer metadata
```

### `docker save` — image → tar archive
```bash
docker save -o myimage.tar mycentos:v1
docker save -o myimage.tar 9fda25b5b942          # by image ID
docker save mycentos:v1 | gzip > myimage.tar.gz  # compressed
```
> `docker save -o file.tar.gz` doesn't actually compress — it just names the file `.tar.gz`. Pipe through `gzip` for a real compressed archive.

### Copy the file to another machine
```bash
scp myimage.tar user1@192.168.10.10:/tmp
# or: rsync -avP myimage.tar user1@192.168.10.10:/tmp
```
> **`scp`** securely copies files over **SSH**: `scp source user@host:/path`. Useful flags: `-r` (directories), `-P` (custom SSH port), `-p` (preserve timestamps/permissions).

### `docker load` — tar archive → image
```bash
docker load -i myimage.tar        # or:  docker load < myimage.tar
docker images                     # mycentos:v1 is back
```
> If you saved by **image ID**, the loaded image has no name (`<none>`) → tag it: `docker tag 9fda25b5b942 my_image:v1`.

### Exercise — customize Apache, then ship it
```bash
docker run -d --name test-http httpd
docker exec -it test-http bash       # no vim/nano/vi inside → edit from the host instead
docker cp test-http:/usr/local/apache2/conf/httpd.conf .
vim httpd.conf                       # change:  Listen 80  →  Listen 8080
docker cp httpd.conf test-http:/usr/local/apache2/conf/httpd.conf
docker exec -it test-http grep -i listen conf/httpd.conf

docker commit test-http myapache:v1
docker save -o myapache.tar myapache:v1

# simulate "another machine"
docker rm -f $(docker ps -qa)
docker rmi myapache:v1
docker load < myapache.tar
docker run -d --name apache-v1 myapache:v1
docker exec -it apache-v1 grep -i listen conf/httpd.conf    # Listen 8080 ✅
```
> ⚠️ **Tags are case-sensitive:** `myapache:v1` and `myapache:V1` are two different tags. (Repository names must be lowercase.)

---

## 10. `docker export` & `import`

`export` saves a **container's filesystem** as a single flat tar archive.

```bash
docker run -itd --name cent1 centos:8
docker exec -it cent1 touch /home/myfile
docker export cent1 > mycent.tar           # or: docker export --output="mycent.tar" cent1
```

`import` creates an **image** from that tarball:
```bash
docker import mycent.tar                   # → <none>:<none>
docker tag <image_id> mycent:v1
# or in one step:
docker import mycent.tar mycent:v1
```

Running it:
```bash
docker run -it --name test mycent:v1               # ❌ error: no command specified
docker run -it --name test mycent:v1 /bin/bash     # ✅ must give the command explicitly
ls /home                                           # myfile ✅
```

> **Why the error?** `export` only saves **files**. Metadata like `CMD`, `ENV`, exposed ports and layer history is **lost**, so the imported image has no default command.

### Exercise
Run an `httpd` container → change `index.html` → `export` it → copy the tar to another machine → `import` it as a new image → `tag` it → run it (remember to pass the command, e.g. `httpd-foreground`).

---

## 11. `save/load` vs `export/import`

| | `docker save` / `load` | `docker export` / `import` |
|---|---|---|
| Works on | An **image** | A **container** |
| Keeps layers? | ✅ Yes, all layers | ❌ No — one flattened layer |
| Keeps history & metadata (CMD, ENV, ports…)? | ✅ Yes | ❌ No |
| Keeps name/tag? | ✅ Yes (if saved by name) | ❌ No — must tag after import |
| Output size | Larger | Usually smaller |
| Typical use | Move images to a machine without registry access | Snapshot a container's filesystem / flatten an image |

---

## 12. The Docker Flow (Big Picture)

```mermaid
flowchart LR
    DF[Dockerfile] -- build --> IMG[Images]
    IMG -- tag --> IMG
    IMG -- run --> CT[Containers]
    CT -- commit --> IMG
    CT -- stop / start / restart --> CT
    IMG -- push --> REG[(Registry)]
    REG -- pull --> IMG
    IMG -- save --> TAR[(backup.tar)]
    TAR -- load --> IMG
```

---

## 13. Docker Logging Drivers

The **logging driver** decides where a container's logs go. The default is **`json-file`**.

```bash
docker info --format '{{.LoggingDriver}}'                       # daemon default
docker inspect -f '{{.HostConfig.LogConfig.Type}}' cent1        # driver of one container
```

### Available drivers

| Driver | Where logs go |
|---|---|
| `none` | Nowhere — `docker logs` returns nothing |
| `local` | Custom compact format, minimal overhead (`/var/lib/docker/containers/<id>/local-logs/`) |
| `json-file` | JSON files — **the default** |
| `syslog` | The host's syslog daemon |
| `journald` | systemd journal |
| `gelf` | Graylog / Logstash (GELF endpoint) |
| `fluentd` | Fluentd |
| `awslogs` | Amazon CloudWatch Logs |
| `splunk` | Splunk (HTTP Event Collector) |
| `gcplogs` | Google Cloud Logging |
| `logentries` | Rapid7 Logentries |
| `etwlogs` | Event Tracing for Windows (Windows only) |

> Classically, `docker logs` only works with **`local`, `json-file` and `journald`**. Newer Docker versions add "dual logging" (a local cache), so `docker logs` can work with other drivers too.

### Change the default for the whole daemon (`/etc/docker/daemon.json`)
```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3",
    "labels": "production_status",
    "env": "os,customer"
  }
}
```
Restart Docker afterwards. Only **new** containers use the new default.

### Per container
```bash
docker run -it --name cent2 --log-driver local centos:8 echo hello
docker run -it --name cent3 --log-driver json-file \
  --log-opt max-size=10m --log-opt max-file=3 centos:8 echo hello   # log rotation
docker run --log-driver local --log-opt max-size=10m alpine echo hello world
```
> 💡 Without `max-size`, `json-file` logs grow **forever** and can fill the disk — always set rotation in production.

### Delivery modes: blocking vs non-blocking
- **blocking (default, `direct`)** — the app waits until each message is delivered to the driver.
- **non-blocking** — messages go into an in-memory **ring buffer** first; the app never waits. If the buffer is full, the **oldest messages are dropped**.

```bash
docker run -it --log-opt mode=non-blocking --log-opt max-buffer-size=4m alpine ping 127.0.0.1
```

### Customizing the log tag
```bash
docker run -d --name mynginx --log-opt tag="{{.ImageName}}/{{.Name}}/{{.ID}}" nginx
sudo cat /var/lib/docker/containers/<id>/<id>-json.log
# {"log":"...","stream":"stdout","attrs":{"tag":"nginx/mynginx/8e19f1fafdd"},"time":"..."}
```

| Markup | Meaning |
|---|---|
| `{{.ID}}` | First 12 characters of the container ID |
| `{{.FullID}}` | Full container ID |
| `{{.Name}}` | Container name |
| `{{.ImageID}}` | First 12 characters of the image ID |
| `{{.ImageFullID}}` | Full image ID |
| `{{.ImageName}}` | Image name |
| `{{.DaemonName}}` | Name of the docker program (`docker`) |

---

## 14. Command Cheat Sheet

| Command | Description |
|---|---|
| `docker stop [-t N] <c>` | SIGTERM, then SIGKILL after N seconds (default 10) |
| `docker wait <c>` | Block until the container stops, print exit code |
| `docker kill [--signal=SIG] <c>` | Send SIGKILL (or another signal) immediately |
| `docker start [-a] [-i] <c>` | Start a stopped container (attach output / input) |
| `docker restart [-t N] <c>` | Restart a container |
| `docker run -e VAR=value` | Set an environment variable |
| `docker exec -e VAR=value` | Env var for that exec session only |
| `docker logs [-f] [-t] [--until] <c>` | Show container logs |
| `docker events [--since] [--filter]` | Real-time daemon events |
| `docker pause` / `unpause <c>` | Freeze / resume all processes |
| `docker rename <old> <new>` | Rename a container |
| `docker commit [--change='CMD [...]'] <c> <img:tag>` | Create an image from a container |
| `docker save -o file.tar <image>` | Image → tar |
| `docker load -i file.tar` | Tar → image |
| `docker export <c> > file.tar` | Container filesystem → flat tar |
| `docker import file.tar [img:tag]` | Flat tar → image (no metadata) |
| `scp file user@host:/path` | Copy a file to another machine over SSH |
| `docker info --format '{{.LoggingDriver}}'` | Default logging driver |
| `docker run --log-driver <d> --log-opt k=v` | Per-container logging config |

---

## 15. Quiz

Answers are hidden — click to reveal.

**Q1.** What exactly happens when you run `docker stop -t 20 web`?

<details><summary>Answer</summary>

Docker sends `SIGTERM` to the main process. If it hasn't exited after 20 seconds, Docker sends `SIGKILL`.
</details>

**Q2.** A container takes exactly 10 seconds to stop every time. What's the likely cause?

<details><summary>Answer</summary>

Its main process (PID 1) doesn't handle `SIGTERM`, so it ignores it; Docker waits the full default 10-second grace period and then sends `SIGKILL`.
</details>

**Q3.** A container's exit code is `137`. What happened?

<details><summary>Answer</summary>

It was killed with `SIGKILL` (128 + 9) — by `docker kill` or because `docker stop` timed out.
</details>

**Q4.** What does `docker wait` do and when is it useful?

<details><summary>Answer</summary>

It blocks until the container stops and then prints its exit code — useful in scripts to confirm a container has really stopped and to check whether it succeeded.
</details>

**Q5.** What's the difference between `docker start -a cent1` and `docker start -ai cent1`?

<details><summary>Answer</summary>

`-a` attaches only STDOUT/STDERR (you see output but can't type). `-ai` also attaches STDIN, so you can interact — like `start` + `attach`.
</details>

**Q6.** You copy a file into a container, stop it, then start it again. Is the file still there? When would it be lost?

<details><summary>Answer</summary>

Yes, it's still there. It's only lost when the container is removed (`docker rm`).
</details>

**Q7.** You run a container with `-e myvar1=123`, then open a shell with `docker exec -e myvar2=456`. In a second `docker exec` shell, which variables exist?

<details><summary>Answer</summary>

Only `myvar1`. Variables from `docker run -e` are part of the container config; a variable from `docker exec -e` exists only in that one exec session.
</details>

**Q8.** Where are the logs of a container stored with the default logging driver?

<details><summary>Answer</summary>

`/var/lib/docker/containers/<container-id>/<container-id>-json.log` (the `json-file` driver).
</details>

**Q9.** What does `docker logs` actually show?

<details><summary>Answer</summary>

Whatever the container's **main process** wrote to STDOUT and STDERR.
</details>

**Q10.** Which command shows only `stop` events for the container `mynginx`?

<details><summary>Answer</summary>

`docker events --filter 'event=stop' --filter 'container=mynginx'`
</details>

**Q11.** You pause an nginx container and `curl` it. What happens? What happens after `unpause`?

<details><summary>Answer</summary>

The request hangs with no response because all processes are frozen. After `unpause`, nginx resumes and the waiting request gets its answer.
</details>

**Q12.** What does `--rm` do in `docker run --rm alpine ping 8.8.8.8`?

<details><summary>Answer</summary>

Docker automatically removes the container when it exits.
</details>

**Q13.** Why shouldn't you use `docker commit` to build production images?

<details><summary>Answer</summary>

The result isn't documented or reproducible — nobody knows exactly what changed. Use a **Dockerfile**, which is version-controlled, repeatable and reviewable.
</details>

**Q14.** What does `--change='CMD ["/bin/sh"]'` do in a `docker commit`?

<details><summary>Answer</summary>

It sets the new image's default command (`CMD`), which becomes the main process (PID 1) of containers created from it.
</details>

**Q15.** You need to move an image to a server with no internet access. Which commands do you use?

<details><summary>Answer</summary>

`docker save -o img.tar <image>` → copy the file (e.g. `scp img.tar user@server:/tmp`) → on the server: `docker load -i img.tar`.
</details>

**Q16.** You imported a tarball made with `docker export`, but `docker run mycent:v1` fails with "no command specified". Why, and how do you fix it?

<details><summary>Answer</summary>

`export` only saves the filesystem — metadata like `CMD` is lost. Pass the command explicitly: `docker run -it mycent:v1 /bin/bash`.
</details>

**Q17.** Name three differences between `save/load` and `export/import`.

<details><summary>Answer</summary>

`save` works on images, `export` on containers. `save` keeps all layers and history, `export` flattens to a single layer. `save` keeps metadata (CMD, ENV…) and tags, `export` loses them.
</details>

**Q18.** You committed `myapache:v1` but `docker run myapache:V1` says the image isn't found. Why?

<details><summary>Answer</summary>

Tags are case-sensitive — `V1` and `v1` are different tags.
</details>

**Q19.** How do you limit a container's `json-file` logs to 3 files of 10 MB each?

<details><summary>Answer</summary>

`docker run --log-driver json-file --log-opt max-size=10m --log-opt max-file=3 ...` (or set the same in `log-opts` in `/etc/docker/daemon.json`).
</details>

**Q20.** What is the trade-off of `mode=non-blocking` logging?

<details><summary>Answer</summary>

The application never waits for log delivery (better performance), but if the ring buffer fills up, the **oldest log messages are dropped**.
</details>

**Q21.** Which command shows the logging driver of a specific container?

<details><summary>Answer</summary>

`docker inspect -f '{{.HostConfig.LogConfig.Type}}' <container>`
</details>

---

⬅️ Previous: [Session 03](../03-container-management-and-resources/README.md) · 🏠 [Main index](../README.md) · ➡️ Next: Session 05
