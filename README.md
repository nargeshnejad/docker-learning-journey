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
| 02 | _Coming soon_ | | ⏳ |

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
- [ ] Docker Engine architecture (containerd, runc, cgroups, namespaces)
- [ ] Running & managing containers (lifecycle, logs, exec, cp)
- [ ] Images: tagging, inspect, save/load, commit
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
