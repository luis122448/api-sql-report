<h1 align="center">SQL Report · API</h1>

<p align="center">
  FastAPI service that runs scheduled SQL extracts on Oracle, stores them as Parquet and CSV in MinIO and serves them behind JWT auth.
</p>

<p align="center">
  <a href="https://bbg.pe"><img src="https://img.shields.io/badge/portfolio-bbg.pe-2ea44f?style=flat-square" alt="Portfolio"></a>
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.11">
  <img src="https://img.shields.io/badge/FastAPI-0.115-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI 0.115">
  <img src="https://img.shields.io/badge/Oracle-oracledb_3.2-F80000?style=flat-square&logo=oracle&logoColor=white" alt="Oracle">
  <img src="https://img.shields.io/badge/pandas-2.3-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas 2.3">
  <img src="https://img.shields.io/badge/MinIO-S3-C72E49?style=flat-square&logo=minio&logoColor=white" alt="MinIO">
</p>

## About

SQL Report is a reporting suite that takes the heavy queries of an Oracle ERP out of the request path. This repository
is the **API and ETL engine**: it reads the report definitions (SQL text and refresh interval per company) from Oracle,
schedules each one with APScheduler, runs the query, writes the result to Parquet and CSV with pandas, and uploads the
files to a per-company MinIO bucket. Clients then download the latest file through a short-lived presigned URL instead
of hitting the database. A SQLite file keeps the execution history, the scheduler log and the API usage log, which feed
the [dashboard](https://github.com/luis122448/dashboard-sql-report).

```mermaid
flowchart LR
    oracle[(Oracle<br/>ERP database)] -->|report definitions + extracts| api[FastAPI + APScheduler<br/>api-sql-report]
    api -->|Parquet / CSV| minio[(MinIO<br/>storage-sql-report)]
    api --> sqlite[(SQLite<br/>metadata.db)]
    dash[Angular dashboard<br/>dashboard-sql-report] -->|"/api/dashboard/*, /api/usage/*"| api
    client([Analytics client]) -->|"JWT: /api/reports/*"| api
    client -.->|307 presigned URL| minio
    classDef current fill:#2563eb,stroke:#1e40af,color:#fff
    class api current
```

## Features

- **Scheduled extracts**: report definitions come from an Oracle procedure and are reloaded every 60 minutes. Each
  report runs every `refreshtime` minutes, or once a day at 03:00 when `refreshtime` is above 999. At startup, frequent reports
  (30 minutes or less) whose last successful run is out of date are run right away.
- **Query placeholders**: every query must contain `_PID_CIA`, which is replaced by the company id. Period
  placeholders such as `:P02PERIODO` and `:P02MES_STOCK` are filled with the current year and month.
- **Parquet and CSV output** (pandas and pyarrow; CSV uses `|` as separator), uploaded to the MinIO bucket
  `bucket-<id_cia>`.
- **JWT-protected downloads**: `/api/reports/last/{id_report}` and `/api/reports/specified/{file_name}` answer with a
  307 redirect to a presigned MinIO URL valid for 5 minutes. The company comes from the token, so a client only sees its own files.
- **Login** delegates the credential check to an external login service (`API_LOGIN_ANALYTICS`) and issues a 30-day
  HS256 token.
- **Guardian job**: every 25 minutes it looks for reports that missed their schedule (more than twice their interval),
  logs them and reruns them in parallel.
- **Manual runs**: `POST /api/reports/force-run` queues one report in the background, and `POST /api/extract`
  (rate-limited to 4 per minute) runs an ad-hoc query.
- **Metadata and usage endpoints** for the dashboard: scheduled reports, last executions, status, stale jobs and the
  most requested reports.
- Daily cleanup of old scheduler logs (04:00) and of week-old objects in MinIO (05:00).
- Oracle sessions use the configured time zone (`APP_TIMEZONE`), with a pooled `oracledb` connection in thick mode.

### Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/auth/login` | none | Exchange `ruc`, `coduser` and `clave` for a JWT |
| GET | `/api/reports/last/{id_report}?format=parquet\|csv` | JWT | Redirect to the latest file of a report |
| GET | `/api/reports/specified/{file_name}` | JWT | Redirect to a specific file |
| POST | `/api/reports/force-run?id_cia=&id_report=` | none | Queue one report in the background |
| POST | `/api/extract` | none | Run an ad-hoc extraction (4 per minute) |
| GET | `/api/dashboard/total_scheduled_reports` | none | Scheduled reports per company |
| GET | `/api/dashboard/last_execution_details` | none | Recent executions |
| GET | `/api/dashboard/status` | none | Current status of each report |
| GET | `/api/dashboard/executions_by_report` | none | Execution history of one report |
| GET | `/api/dashboard/stale_jobs_log` | none | Reports flagged by the guardian |
| GET | `/api/usage/summary/top-reports` | none | Most requested reports |
| GET | `/api/usage/detail/{id_cia}/{id_report}` | none | Request log of one report |
| GET | `/docs` | none | Swagger UI |

## Tech stack

| Area | Technology |
|------|------------|
| API | FastAPI 0.115, Pydantic 2.11, Uvicorn 0.35 (port `8001`), slowapi |
| Scheduling | APScheduler 3.10 |
| Data | python-oracledb 3.2 with Oracle Instant Client 23.8, pandas 2.3, pyarrow 20 |
| Storage | MinIO Python SDK 7.2, SQLite (`database/metadata.db`) |
| Auth | PyJWT (HS256) |
| Build | Python 3.11 slim Docker image, amd64 and arm64 |

## Getting started locally

**Prerequisites:** Python 3.11 or later, an Oracle database reachable from your machine, a MinIO server
(see [storage-sql-report](https://github.com/luis122448/storage-sql-report)) and the Oracle Instant Client.

```bash
git clone https://github.com/luis122448/api-sql-report.git
cd api-sql-report
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp /path/to/your.env .env       # see Configuration
python app/server.py            # http://localhost:8001/docs
```

- **Oracle Instant Client**: the app loads it from `oracle_home/instantclient`. Download the Basic, SQL\*Plus, Tools
  and SDK zips (version 23.8) for your architecture from Oracle into `oracle_home/` and unzip them there, or run
  `oracle_home/dev-install-instantclient.sh`. The zips are not committed.
- **Wallet**: to connect to an Oracle Autonomous Database, put `cwallet.sso`, `sqlnet.ora` and `tnsnames.ora` in
  `app/keys/` and point `TNS_ADMIN` at that folder.
- **SQLite**: the tables are created on startup in `database/metadata.db` (see `database/README.md`).

`dev-install.sh` installs the system packages (Python venv, libaio) on Ubuntu, and `dev-init.sh` sets the Oracle
library paths and starts the server. Adjust the paths in `dev-init.sh` to your checkout.

### Docker

The Dockerfile expects the Instant Client zips in `oracle_home/` and installs the right ones for the build architecture.

```bash
docker build -t api-sql-report .
docker run --rm -p 8001:8001 --env-file .env \
  -v "$(pwd)/database:/opt/database" api-sql-report
```

`docker compose up -d` does the same with `docker-compose.yml`, and `compileDocker.sh` pulls the latest code and
recreates the container.

## Configuration

| Variable | Description | Example |
|----------|-------------|---------|
| `DB_ORACLE_USER` | Oracle user | `<oracle-user>` |
| `DB_ORACLE_PASSWORD` | Oracle password | `<oracle-password>` |
| `DB_ORACLE_DSN` | Oracle DSN or TNS alias | `<oracle-host>:1521/<service>` |
| `DB_ORACLE_POOL_MIN` / `_MAX` / `_INCREMENT` | Connection pool size (optional) | `2` / `5` / `1` |
| `MINIO_URL` | MinIO API endpoint, without scheme (plain HTTP) | `<minio-host>:9000` |
| `MINIO_ROOT_USER` | MinIO access key | `<minio-user>` |
| `MINIO_ROOT_PASSWORD` | MinIO secret key | `<minio-password>` |
| `API_LOGIN_ANALYTICS` | External login service that validates `ruc`, `coduser` and `clave` and returns `id_cia` | `https://<login-host>/api/login` |
| `JWT_SECRET_KEY` | Secret used to sign the tokens. Always set it: the code has an insecure fallback | `<random-secret>` |
| `APP_TIMEZONE` | Time zone for Oracle sessions (default `UTC`) | `America/Lima` |
| `PORT` | HTTP port (default `8001`) | `8001` |
| `TNS_ADMIN` | Folder with the Oracle wallet, if used | `/opt/app/keys` |

Keep these values in a local `.env` file (it is git-ignored) or in a Kubernetes Secret. Never commit them.

## CI/CD and deployment

There is no automated pipeline for this repository. Releases are manual:

- `build-release.sh` builds a multi-architecture image (`linux/amd64`, `linux/arm64`) with Docker Buildx and pushes it
  to Docker Hub.
- `kubernetes/` holds sample manifests: a Deployment (2 replicas, arm64 nodes) that reads the configuration from a
  Secret and uses an OpenVPN init container to reach the Oracle network, a PVC for the SQLite file, a ClusterIP
  Service on port `8001` and an nginx Ingress with cert-manager TLS. Create the Secrets first, then apply the PVC,
  Deployment, Service and Ingress, adjusting the namespace, storage class and host to your cluster.

## Related repositories

| Repository | Role | Stack |
|------------|------|-------|
| [api-sql-report](https://github.com/luis122448/api-sql-report) | Extracts from Oracle to Parquet in MinIO, serves reports and metadata | FastAPI · pandas · APScheduler |
| [dashboard-sql-report](https://github.com/luis122448/dashboard-sql-report) | Web UI to monitor executions and usage | Angular 18 · Chart.js |
| [storage-sql-report](https://github.com/luis122448/storage-sql-report) | Object storage for the extracts | MinIO · Kubernetes |

## Author

**Luis Antonio Calvo Quispe** · BBG Software

- Portal: <https://bbg.pe>
- GitHub: [@luis122448](https://github.com/luis122448)
