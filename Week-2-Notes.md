# Week 2 Progress Notes (02/12/2026 – 09/12/2026)

## Overview
Week 2 focused on containerizing the PostgreSQL database and C++ (`libpqxx`) CLI application using pure Docker CLI commands (`docker network`, `docker volume`, `docker build`, `docker run`) without Docker Compose, backed by idempotent Bash scripts and environment configuration.

## Completed Tasks
* **Environment & Security:** Added `.env.example` and `.env` (excluded via `.gitignore`) to configure network, volume, PostgreSQL credentials, and Docker Hub image tags cleanly.
* **Database & Schema Initialization:** Configured PostgreSQL 16 with a dedicated bridge network (`sis_private_net`), a persistent named volume (`sis_pgdata`), and `sql/init.sql` to initialize the `students` table and seed sample data on first startup.
* **C++ Build & Connectivity Check:** Updated `Dockerfile` (`ubuntu:24.04` with `build-essential`, `make`, `g++`, `cmake`, `pkg-config`, `libpqxx-dev`, `libpq-dev`, and `postgresql-client`) and `src/main.cpp` to verify live database connectivity over the private network.
* **Idempotent Bash Orchestration:** Implemented `scripts/start.sh`, `scripts/stop.sh`, `scripts/status.sh`, `scripts/reset.sh`, and `scripts/push.sh` using `set -euo pipefail`, `trap` error reporting, and `pg_isready -h 127.0.0.1` readiness checks.
* **Validation & Registry:** Verified all scripts with `shellcheck`, tested full resets, restarts, and data persistence, merged work into `develop` via Pull Request, and published `amroalkilani/sis-project-app:v0.1.0` (`latest`) to Docker Hub.