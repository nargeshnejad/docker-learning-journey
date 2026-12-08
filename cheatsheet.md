# 📋 Docker Cheat Sheet

All commands from every session, grouped by topic. Each section links back to the session where it was covered.

---

## Installation & Setup — [Session 01](./01-devops-and-docker-intro/README.md)

| Command | Description |
|---|---|
| `systemctl status docker` | Check whether the Docker service is running |
| `sudo systemctl start docker` | Start the Docker service |
| `sudo systemctl enable docker` | Start Docker automatically on boot |
| `docker --version` | Short client version |
| `docker version` | Client + Server versions in detail |
| `docker info` | System-wide Docker information |

## Images — [Session 01](./01-devops-and-docker-intro/README.md)

| Command | Description |
|---|---|
| `docker pull <image>` | Download an image from a registry |
| `docker images` | List local images |
| `docker images -a` | List all images, including intermediate ones |
| `docker images -q` | List only image IDs |

## Containers — [Session 01](./01-devops-and-docker-intro/README.md)

| Command | Description |
|---|---|
| `docker run <image>` | Create and start a container from an image |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers (running + stopped) |

## Running Containers — [Session 02](./02-docker-engine-architecture/README.md)

| Command | Description |
|---|---|
| `sudo usermod -aG docker $USER` | Run Docker without sudo (log out and back in) |
| `docker run -it <image> /bin/bash` | Interactive shell (`/bin/sh` for alpine/busybox) |
| `docker run -itd --name <n> <image>` | Detached, named container |
| `docker run -it <image> <command>` | Override the default command |
| `Ctrl+P` `Ctrl+Q` | Detach without stopping |
| `docker container ls` | Same as `docker ps` |
| `docker login` | Log in to Docker Hub |
| `ps aux \| grep container` | See containerd / shim processes |

## Listing & Inspecting — [Session 03](./03-container-management-and-resources/README.md)

| Command | Description |
|---|---|
| `docker create <image>` | Create a container without starting it |
| `docker ps -a -f status=exited` | Filter containers by status |
| `docker ps -q` / `docker ps -qa` | IDs of running / all containers |
| `docker ps -n 2` / `docker ps -l` | Last N / latest created container |
| `docker ps -s` | Show container size |
| `docker ps --no-trunc` | Don't truncate output |
| `docker inspect <image/container>` | Full JSON details |
| `docker inspect -f '{{.NetworkSettings.IPAddress}}' <c>` | Extract one field |
| `docker search <term>` | Search Docker Hub |

## Resource Limits & Monitoring — [Session 03](./03-container-management-and-resources/README.md)

| Command | Description |
|---|---|
| `docker run -m 400M` | Memory limit |
| `docker run -m 500M --memory-swap 1G` | Memory + swap (total) |
| `docker run --cpuset-cpus="0-1"` | Pin to CPU cores |
| `docker run --storage-opt size=5G` | Disk quota (overlay2 + XFS + pquota) |
| `docker update --memory 600M <c>` | Change limits on a live container |
| `docker stats [--no-stream] [c…]` | Live resource usage |

## Tagging & Deleting — [Session 03](./03-container-management-and-resources/README.md)

| Command | Description |
|---|---|
| `docker tag <src> <target:tag>` | Add a tag to an image |
| `docker image ls --filter dangling=true` | List dangling images |
| `docker image prune` | Remove dangling images |
| `docker rm [-f] [-v] <c>` | Remove a container |
| `docker rm -f $(docker ps -qa)` | Remove all containers |
| `docker rmi [-f] <image>` | Remove / untag an image |

## Working Inside Containers — [Session 03](./03-container-management-and-resources/README.md)

| Command | Description |
|---|---|
| `docker attach <c>` | Attach to the main process |
| `Ctrl+P` `Ctrl+Q` | Detach without stopping |
| `docker exec -it [-w dir] [-e VAR=x] <c> <cmd>` | Run a new process inside |
| `docker cp [-a] <src> <c>:<dest>` | Host → container |
| `docker cp <c>:<src> <dest>` | Container → host |

## Lifecycle — [Session 04](./04-container-lifecycle-images-logging/README.md)

| Command | Description |
|---|---|
| `docker stop [-t N] <c>` | SIGTERM, then SIGKILL after N s |
| `docker wait <c>` | Wait for stop, print exit code |
| `docker kill [--signal=SIG] <c>` | Kill immediately |
| `docker start [-a] [-i] <c>` | Start (attach output / input) |
| `docker restart [-t N] <c>` | Restart |
| `docker pause` / `docker unpause <c>` | Freeze / resume |
| `docker rename <old> <new>` | Rename |
| `docker run -e VAR=value` | Environment variable |

## Logs & Events — [Session 04](./04-container-lifecycle-images-logging/README.md)

| Command | Description |
|---|---|
| `docker logs [-f] [-t] [--until=5s] <c>` | Container logs |
| `docker events [--since 20m] [--filter k=v]` | Real-time events |
| `docker info --format '{{.LoggingDriver}}'` | Default logging driver |
| `docker inspect -f '{{.HostConfig.LogConfig.Type}}' <c>` | Container's logging driver |
| `docker run --log-driver local --log-opt max-size=10m` | Per-container logging |

## Building & Moving Images — [Session 04](./04-container-lifecycle-images-logging/README.md)

| Command | Description |
|---|---|
| `docker commit [--change='CMD [...]'] <c> <img:tag>` | Container → image |
| `docker save -o file.tar <image>` | Image → tar |
| `docker load -i file.tar` | Tar → image |
| `docker export <c> > file.tar` | Container filesystem → flat tar |
| `docker import file.tar <img:tag>` | Flat tar → image |
| `scp file user@host:/path` | Copy to another machine |

<!-- Add new sections here as new sessions are completed -->
