# 🐳 Docker Learning Journey

My personal notes, labs and quizzes from learning **Docker** step by step — from DevOps fundamentals to Compose, Swarm and container security.

Each session has its own folder with:
- 📘 a **summary** of the concepts
- 🧪 **hands-on labs** with the exact commands I ran
- 📋 a **command cheat sheet**
- ❓ a **quiz** (answers hidden) to test understanding

> I'm a network specialist moving into DevOps. This repo documents what I learn as I learn it — feel free to use it, star it, or open an issue if you spot a mistake.

---

## 📚 Sessions

| # | Topic | Key concepts | Status |
|---|---|---|---|
| 01 | [DevOps Fundamentals & Getting Started with Docker](./01-devops-and-docker-intro/README.md) | DevOps, CI/CD, monolith vs microservices, VMs vs containers, image / container / registry, installing Docker | ✅ Done |
| 02 | [Containers vs VMs, Docker History & Engine Architecture](./02-docker-engine-architecture/README.md) | Non-root Docker, containers vs VMs, bare metal vs VMs, LXC → libcontainer, cgroups & namespaces, dockerd / containerd / shim / runc, `docker run` flags, live restore | ✅ Done |
| 03 | [Docker Daemon, Storage Drivers & Managing Containers](./03-container-management-and-resources/README.md) | Live restore, storage drivers, `docker ps`, CPU / memory / disk limits, `docker stats`, tagging, dangling images, `inspect`, `rm` / `rmi`, `attach` vs `exec`, `docker cp` | ✅ Done |
| 04 | [Container Lifecycle, Images from Containers & Logging](./04-container-lifecycle-images-logging/README.md) | `stop` / `wait` / `kill` / `start` / `restart`, env vars, `logs` & `events`, `pause`, `commit`, `save` / `load`, `export` / `import`, logging drivers | ✅ Done |
| 05 | _Coming soon_ | | ⏳ |

<!--
How to add a new session:
1. Create a folder:  NN-short-topic-name/   (e.g. 02-docker-engine-architecture)
2. Put the session notes in NN-short-topic-name/README.md
3. Add a new row to the table above and change its status to ✅ Done
-->

---

## 🗺️ Roadmap

- [x] DevOps fundamentals, CI/CD, architecture styles
- [x] Docker installation & first containers
- [x] Docker Engine architecture (containerd, runc, cgroups, namespaces)
- [x] Running & managing containers (lifecycle, logs, exec, cp)
- [x] Images: tagging, inspect, save/load, commit, export/import
- [x] Logging & logging drivers
- [ ] Storage: volumes, bind mounts, tmpfs
- [ ] Networking: bridge, host, macvlan, port mapping
- [ ] Dockerfile & best practices, multi-stage builds, distroless images
- [ ] Private registry
- [ ] Docker Compose
- [ ] Docker Swarm
- [ ] Docker security

---

## 🛠️ Lab Environment

| Item | Value |
|---|---|
| OS | Ubuntu 22.04 LTS (VM) |
| Docker | Docker Engine (Community Edition) |
| Shell | Bash |

---

## 📂 Repository Structure

```
docker-learning-journey/
├── README.md                          ← you are here
├── cheatsheet.md                      ← all commands from every session in one place
├── 01-devops-and-docker-intro/
│   └── README.md
├── 02-.../
│   ├── README.md
│   └── (Dockerfiles, compose files, scripts used in the session)
└── ...
```

---

## 🤝 Connect

- GitHub: [nargeshnejad](https://github.com/nargeshnejad)
- LinkedIn: [Narges Heidarinejad](https://www.linkedin.com/in/narges-heidarinejad/)

⭐ If these notes helped you, consider giving the repo a star!
