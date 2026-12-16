## Delivered

- Implemented the C++17 CRUD CLI with libpqxx parameterized queries, transactions, validation, and logging.
- Added PostgreSQL initialization, private Docker networking, volume persistence, readiness checks, and Bash start/stop/reset/status/push scripts. Docker Compose is not used.
- Added unit and PostgreSQL integration tests, GitHub Actions CI, and README/INSTALL/MANUAL documentation.
- Published `amroalkilani/sis-project-app:v1.0` and `:latest` to Docker Hub.
- Prepared and verified the seven-page presentation PDF and the demo/Q&A outline.
- Created the Blackboard ZIP `240304139 - AMRO KHALID AL KILANI.zip` with source, docs, course requirements, and PDF; secrets and generated files are excluded.

## Verification

- Native CMake configure/build, CTest, Bash syntax, and ShellCheck pass.
- Docker CRUD cycle passes against PostgreSQL.
- `RUN_DB_TESTS=1` passes all 10 assertions.
- PR #8 checks passed and the feature branch has been merged into `develop`.
- PR #13 (`develop` to `main`) is open. Its push CI passed; the pull-request CI check is still being verified.
- GitHub Actions reports a non-blocking Node.js 20 deprecation warning for `actions/checkout@v4`.

## Remaining Wrap-up

- Merge PR #13 after its pull-request CI passes.
- Upload the ZIP and presentation PDF to Blackboard.

## Technical Notes

The Ubuntu 24.04 image provides libpqxx 7.8 while local development provides 7.10. A version-aware query helper preserves parameter binding on both. PostgreSQL data persists in the `sis_pgdata` named volume; `reset.sh` permanently deletes it.