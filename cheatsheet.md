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

<!-- Add new sections here as new sessions are completed -->
