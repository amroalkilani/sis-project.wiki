## Delivered

- Implemented the C++17 CLI for adding, listing, updating, and deleting students with libpqxx parameterized queries, transactions, validation, and logging.
- Added PostgreSQL initialization, Docker networking and volume setup, readiness checks, and Bash start/stop/reset/status/push scripts. Docker Compose is not used.
- Added unit and PostgreSQL integration tests, GitHub Actions CI, and README/INSTALL/MANUAL documentation.
- Published `amroalkilani/sis-project-app:v1.0` and `:latest` to Docker Hub.
- Prepared the presentation PDF and a demo/Q&A outline.

## Verification

- Native CMake configure/build and CTest pass.
- Bash syntax and ShellCheck pass for all orchestration scripts.
- Docker CRUD cycle passes against PostgreSQL.
- `RUN_DB_TESTS=1` passes all 10 assertions, including duplicate rejection and CRUD persistence.
- CI workflow is configured to run the same build, lint, and PostgreSQL checks; the latest GitHub Actions run is being verified on PR #8.

## Remaining Wrap-up

- Complete review and merge of PR #8 into `develop`, then open and merge `develop` into `main` through a PR.
- Confirm GitHub Actions is green on the final branch.
- Create the Blackboard archive as `240304139 - AMRO KHALID AL KILANI.zip` and upload it to Blackboard.

## Technical Notes

The Ubuntu 24.04 image provides libpqxx 7.8 while the local development environment provides 7.10. The repository uses a version-aware parameterized-query helper to preserve safe binding on both versions. PostgreSQL data persists in the `sis_pgdata` named volume; `reset.sh` deletes that volume and is destructive.