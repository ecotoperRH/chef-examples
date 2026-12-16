---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys a FastAPI/Uvicorn application backed by a local PostgreSQL database. It installs required system packages, synchronizes the `main` branch of `https://github.com/dibanez/fastapi_tutorial.git` to `/opt/fastapi-tutorial`, creates a Python virtual environment, installs application requirements, provisions PostgreSQL role `fastapi` and database `fastapi_db`, writes the application `.env` and systemd unit, and enables and starts PostgreSQL and `fastapi-tutorial`. The application listens on TCP port `8000`; PostgreSQL is accessed locally using the conventional TCP port `5432`.

## Service Type and Instances

**Service Type**: FastAPI/Uvicorn Application Server with local PostgreSQL Database

**Configured Instances**:

- **fastapi-tutorial**: FastAPI/Uvicorn application service
  - Location/Path: `/opt/fastapi-tutorial`
  - Port/Socket: TCP `8000` on `0.0.0.0`
  - Key Config:
    - Virtual environment: `/opt/fastapi-tutorial/venv`
    - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
    - Revision: `main`
    - systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
    - Run user: `root`
    - Working directory: `/opt/fastapi-tutorial`
    - Executable: `/opt/fastapi-tutorial/venv/bin/uvicorn`
    - ASGI application: `app.main:app`
    - Restart policy: `always`

- **fastapi_db**: Local PostgreSQL application database
  - Location/Path: Local PostgreSQL server
  - Port/Socket: TCP `5432` on `localhost`
  - Key Config:
    - PostgreSQL service: `postgresql`
    - Database role: `fastapi`
    - Database owner: `fastapi`
    - Connection string: `postgresql://fastapi:fastapi_password@localhost/fastapi_db`

## File Structure

**MANDATORY: Preserve this section from the original plan.**

```text
Recipes:
recipes/default.rb

Providers:
None.

Templates:
None. The cookbook writes inline file content rather than rendering ERB templates.

Attributes:
None.

Files:
None. No cookbook_file or remote_file resource is used.
```

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Installs system packages through one `package` resource:
     - `python3`
     - `python3-pip`
     - `python3-venv`
     - `git`
     - `postgresql`
     - `postgresql-contrib`
     - `libpq-dev`
   - Package versions are not pinned; installed versions are determined by configured operating-system repositories.
   - Creates `/opt/fastapi-tutorial` recursively with owner `root`, group `root`, and mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` to `/opt/fastapi-tutorial`.
   - Creates the Python virtual environment using:
     ```bash
     python3 -m venv /opt/fastapi-tutorial/venv
     ```
     The command runs only when `/opt/fastapi-tutorial/venv` does not already exist.
   - Installs Python dependencies using:
     ```bash
     /opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt
     ```
     The working directory is `/opt/fastapi-tutorial`.
   - Enables and starts the `postgresql` service.
   - Creates PostgreSQL role `fastapi`, database `fastapi_db`, and grants database privileges:
     ```bash
     sudo -u postgres psql -c "CREATE USER fastapi WITH PASSWORD 'fastapi_password';" || true
     sudo -u postgres psql -c "CREATE DATABASE fastapi_db OWNER fastapi;" || true
     sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE fastapi_db TO fastapi;" || true
     ```
     The `|| true` suffix suppresses all failures, including unexpected database availability and permission failures.
   - Writes `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and mode `0644`:
     ```dotenv
     PROJECT_NAME="FastAPI Tutorial"
     API_VERSION=1.0.0
     DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
     ```
   - Writes `/etc/systemd/system/fastapi-tutorial.service` with owner `root`, group `root`, and mode `0644`:
     ```ini
     [Unit]
     Description=FastAPI Tutorial Service
     After=network.target postgresql.service

     [Service]
     Type=simple
     User=root
     WorkingDirectory=/opt/fastapi-tutorial
     Environment="PATH=/opt/fastapi-tutorial/venv/bin"
     ExecStart=/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000
     Restart=always

     [Install]
     WantedBy=multi-user.target
     ```
   - The unit is ordered after `network.target` and `postgresql.service`, but does not declare `Requires=postgresql.service`.
   - Reloads the systemd manager with `systemctl daemon-reload` when `/etc/systemd/system/fastapi-tutorial.service` changes.
   - Enables and starts the `fastapi-tutorial` service.
   - No `.each` loops or collection attributes are present in this recipe.

## Dependencies

**External cookbook dependencies**: None declared in `cookbooks/fastapi-tutorial/metadata.rb`.

**System package dependencies**:
- `python3`
- `python3-pip`
- `python3-venv`
- `git`
- `postgresql`
- `postgresql-contrib`
- `libpq-dev`

**Service dependencies**:
- `postgresql` must be enabled and started before provisioning role `fastapi` and database `fastapi_db`.
- `fastapi-tutorial` is ordered after `postgresql.service` by `/etc/systemd/system/fastapi-tutorial.service`.
- The Git repository must provide:
  - `/opt/fastapi-tutorial/requirements.txt`
  - Python module `app.main`
  - ASGI application object `app`

## Credentials

**Detection Summary**: 1 credential detected in 1 file, exposed in two contexts.

**Source**:
  - **Provider**: Hardcoded / None detected
  - **URL**: None
  - **Path**: None

### PostgreSQL `fastapi` Role Password

- **Variable(s)**:
  - Literal password: `fastapi_password`
  - Connection string: `DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Hardcoded plaintext in the Chef recipe.
- **Usage context**:
  - Creates PostgreSQL role `fastapi` with password `fastapi_password`.
  - Supplies the same password in `/opt/fastapi-tutorial/.env` for application database connectivity.
- **Migration requirement**:
  - Store the password in Ansible Vault or an AAP credential, such as `fastapi_db_password`.
  - Use `no_log: true` for PostgreSQL user-management tasks.
  - Render the secret into `DATABASE_URL` without logging it.
  - Set `/opt/fastapi-tutorial/.env` to owner `root`, group `root`, mode `0600`.
  - Do not store the password in plaintext inventory, role defaults, playbooks, command lines, or task output.

## Checks for the Migration

**Files to verify**:
- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/venv/bin/python`
- `/opt/fastapi-tutorial/venv/bin/uvicorn`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`

**Service endpoints to check**:
- `fastapi-tutorial`: HTTP on `0.0.0.0:8000`
- PostgreSQL database `fastapi_db`: PostgreSQL on `localhost:5432`

**Templates rendered**:
- No ERB templates are rendered.
- `/opt/fastapi-tutorial/.env`: inline file content written once.
- `/etc/systemd/system/fastapi-tutorial.service`: inline file content written once.

## Pre-flight checks:
```bash
# PostgreSQL instance: postgresql
systemctl status postgresql --no-pager
systemctl is-enabled postgresql
systemctl is-active postgresql

# PostgreSQL role and database: fastapi / fastapi_db
sudo -u postgres psql -d postgres -tAc \
  "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"
# Expected output: fastapi

sudo -u postgres psql -d postgres -tAc \
  "SELECT datname FROM pg_database WHERE datname = 'fastapi_db';"
# Expected output: fastapi_db

sudo -u postgres psql -d postgres -tAc \
  "SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"
# Expected output: fastapi

PGPASSWORD='<migrated-fastapi-password>' \
  psql -h localhost -U fastapi -d fastapi_db \
  -c "SELECT current_database(), current_user;"
# Expected output identifies database fastapi_db and role fastapi.

# Verify application files and virtual environment
test -d /opt/fastapi-tutorial
test -d /opt/fastapi-tutorial/venv
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
test -f /opt/fastapi-tutorial/requirements.txt
test -f /opt/fastapi-tutorial/.env
test -f /etc/systemd/system/fastapi-tutorial.service

ls -ld /opt/fastapi-tutorial /opt/fastapi-tutorial/venv
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
# Chef behavior: root:root 644.
# Recommended migrated behavior: root:root 600.

# Validate application environment settings without exposing the password
grep -E '^PROJECT_NAME="FastAPI Tutorial"$' /opt/fastapi-tutorial/.env
grep -E '^API_VERSION=1\.0\.0$' /opt/fastapi-tutorial/.env
grep -E '^DATABASE_URL=postgresql://fastapi:.*@localhost/fastapi_db$' \
  /opt/fastapi-tutorial/.env

# Validate systemd unit settings for fastapi-tutorial
systemctl daemon-reload
systemctl cat fastapi-tutorial

grep -Fx 'WorkingDirectory=/opt/fastapi-tutorial' \
  /etc/systemd/system/fastapi-tutorial.service
grep -Fx 'Environment="PATH=/opt/fastapi-tutorial/venv/bin"' \
  /etc/systemd/system/fastapi-tutorial.service
grep -Fx 'ExecStart=/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000' \
  /etc/systemd/system/fastapi-tutorial.service
grep -Fx 'After=network.target postgresql.service' \
  /etc/systemd/system/fastapi-tutorial.service
grep -Fx 'Restart=always' \
  /etc/systemd/system/fastapi-tutorial.service

# FastAPI application instance: fastapi-tutorial
systemctl status fastapi-tutorial --no-pager
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
ps -ef | grep '[u]vicorn app.main:app --host 0.0.0.0 --port 8000'

# FastAPI network endpoint
ss -ltnp | grep ':8000'
curl -sS -o /dev/null -w 'HTTP %{http_code}\n' http://127.0.0.1:8000/
curl -sS -I http://127.0.0.1:8000/docs

# PostgreSQL network endpoint required by DATABASE_URL
ss -ltnp | grep ':5432'

# Service logs
journalctl -u postgresql -n 100 --no-pager
journalctl -u fastapi-tutorial -n 100 --no-pager

# fastapi-tutorial process and restart policy
systemctl show fastapi-tutorial \
  -p ActiveState \
  -p SubState \
  -p Restart \
  -p MainPID

FASTAPI_PID="$(systemctl show -p MainPID --value fastapi-tutorial)"
test "$FASTAPI_PID" -gt 0 && \
  ps -p "$FASTAPI_PID" -o pid,user,%cpu,%mem,rss,cmd
```