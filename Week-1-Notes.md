# Week 1 Progress Notes (25/11/2026 – 02/12/2026)

## Overview
Completed Week 1 setup and initial repository structure for the individual **Student Information System (SIS)** term project (C++ CLI application connected to PostgreSQL and orchestrated via Bash scripts and Docker containers).

## Completed Tasks
* Created GitHub and Docker Hub accounts using my official university email.
* Initialized the `sis-project` repository with `main` and `develop` branches, `.gitignore`, `LICENSE`, and `README.md`.
* Set up the local Ubuntu (WSL2) environment with Git, Docker, C++ compiler (`g++`), CMake, `libpqxx`, PostgreSQL client tools, and `shellcheck`.
* Opened initial GitHub Issues for Docker/Bash orchestration, C++ `libpqxx` CRUD operations, and testing/CI/documentation.
* Created the GitHub Projects board and added the initial issues.
* Created starter skeletons for `Dockerfile`, `scripts/start.sh`, and `scripts/stop.sh` via `feature/*` branches and Pull Requests merged into `develop`.

## Plan for Week 2 (02/12/2026 – 09/12/2026)
* Configure PostgreSQL container persistence using a named Docker volume and private bridge network.
* Implement idempotent Bash scripts (`start.sh`, `stop.sh`, `status.sh`, `reset.sh`, `push.sh`) using `set -euo pipefail`, `pg_isready`, and `.env`/`.env.example` without using Docker Compose.
* Build and push an initial application image to Docker Hub.
```[cite: 1, 3]


