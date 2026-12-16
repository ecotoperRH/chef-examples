---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the `fastapi-tutorial` application and a local PostgreSQL dependency. The verified Chef resource inventory contains seven package resources, one directory resource, one Git resource, four execute resources, two service resources, and two file resources in `cookbooks/fastapi-tutorial/recipes/default.rb`. The cookbook creates `/opt/fastapi-tutorial`, manages a Git checkout, creates a Python virtual environment, installs dependencies, manages PostgreSQL objects, writes an application environment file and systemd unit, and enables PostgreSQL and the application service. Repository, revision, directory properties, environment-file content, systemd-unit content, network binding, and application port require verification against the Chef source before migration.

## Service Type and Instances

**Service Type**: Application Server with a local PostgreSQL Database dependency

**Configured Instances**:
- **fastapi-tutorial**: FastAPI application managed by the `fastapi-tutorial` systemd service.
  - Location/Path: `/opt/fastapi-tutorial`
  - Python virtual environment: `/opt/fastapi-tutorial/venv`
  - Service manager: systemd service `fastapi-tutorial`
  - Database dependency: local PostgreSQL database `fastapi_db`, owned by role `fastapi`
  - Port/Socket: Application listener and bind address are not confirmed by the supplied analysis. The original plan reports `0.0.0.0:8000`; verify the deployed systemd unit or Chef source before relying on this endpoint.
  - Key Config: The cookbook writes `/opt/fastapi-tutorial/.env` and `/etc/systemd/system/fastapi-tutorial.service`; file content, ownership, modes, and notification relationships are not confirmed by the supplied analysis.

- **fastapi_db**: Local PostgreSQL database created for the application.
  - Location/Path: PostgreSQL package-managed data location; not configured by the analyzed cookbook resources.
  - Port/Socket: PostgreSQL port and listener configuration are not explicitly confirmed. Test conventional TCP port `5432` only when enabled by the platform PostgreSQL configuration.
  - Key Config: Database role `fastapi`; database ownership and privileges should be verified after deployment.

## File Structure

**Recipes:**
```text
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**
```text
None.
```

**Templates:**
```text
None. The cookbook writes inline file content rather than rendering ERB templates.
```

**Attributes:**
```text
None.
```

**Files:**
```text
None. No cookbook_file or remote_file resource deploys static cookbook files.
```

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Installs the following system packages:
     1. `python3`
     2. `python3-pip`
     3. `python3-venv`
     4. `git`
     5. `postgresql`
     6. `postgresql-contrib`
     7. `libpq-dev`
   - No package versions are specified in the migration evidence.

2. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Creates the application directory `/opt/fastapi-tutorial`.
   - Recursive creation, owner, group, and mode are not confirmed by the supplied analysis. The original plan reports recursive creation as `root:root` with mode `0755`; verify these properties against the Chef source before reproducing them.

3. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Synchronizes a Git working tree at `/opt/fastapi-tutorial`.
   - Chef action: `sync`.
   - The repository URL and revision are not confirmed by the supplied analysis. The original plan reports `https://github.com/dibanez/fastapi_tutorial.git` at revision `main`; verify both values against the Chef source before migration.
   - The checked-out repository is expected to provide `/opt/fastapi-tutorial/requirements.txt`, but this source relationship should be verified with the repository and Chef resource configuration.

4. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Creates a Python virtual environment using:
     ```bash
     python3 -m venv /opt/fastapi-tutorial/venv
     ```
   - The command is confirmed by the analysis.
   - The original plan reports a `creates '/opt/fastapi-tutorial/venv'` guard; this guard is not confirmed by the supplied analysis.

5. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Installs Python dependencies using:
     ```bash
     /opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt
     ```
   - The command is confirmed by the analysis.
   - The original plan reports `/opt/fastapi-tutorial` as the command working directory and reports that the command runs on every convergence; neither execution property is confirmed by the supplied analysis.
   - For migration, use an idempotent Python package task with:
     - Requirements: `/opt/fastapi-tutorial/requirements.txt`
     - Virtual environment: `/opt/fastapi-tutorial/venv`
     - Virtual environment command: `python3 -m venv`

6. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Enables and starts the PostgreSQL service:
     ```text
     postgresql
     ```
   - Chef actions: `enable`, `start`.

7. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Runs PostgreSQL user and database creation commands as the local operating-system user `postgres`.
   - Creates or manages PostgreSQL role `fastapi`.
   - Creates or manages PostgreSQL database `fastapi_db`.
   - Grants database privileges for `fastapi` on `fastapi_db`.
   - The role password is hardcoded in the Chef recipe. Its literal value is intentionally omitted.
   - The original plan reports shell error suppression for the database commands; verify the exact command structure and error handling against the Chef source.
   - Migrate this operation with idempotent PostgreSQL management tasks executed as operating-system user `postgres`.

8. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Writes `/opt/fastapi-tutorial/.env`.
   - The existence of the file resource is confirmed.
   - The file content, ownership, mode, and whether it contains a database connection URL are not confirmed by the supplied analysis.
   - The original plan reports non-secret `PROJECT_NAME` and `API_VERSION` settings and a password-bearing database connection setting. Verify the Chef source before reproducing these settings.
   - If the file contains database credentials, deploy it as `root:root` with mode `0600` and render its secret value from an approved credential source.

9. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Writes `/etc/systemd/system/fastapi-tutorial.service`.
   - The existence of the file resource is confirmed.
   - The unit content, owner, mode, application user, working directory, executable, bind address, port, restart policy, service ordering, and install target are not confirmed by the supplied analysis.
   - The original plan reports a Uvicorn service for `app.main:app` using `/opt/fastapi-tutorial/venv`; verify the complete unit body against the Chef source before migration.

10. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Defines `execute[systemd_reload]` with `action: nothing`.
    - The resource existence and `nothing` action are confirmed.
    - The original plan reports that systemd-unit changes immediately notify this resource; the notification relationship is not confirmed by the supplied analysis.
    - In the migration, notify a systemd daemon-reload handler when the unit file changes.

11. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Enables and starts the `fastapi-tutorial` systemd service.
    - Chef actions: `enable`, `start`.
    - The original plan recommends restarting the service when the Git checkout, Python dependencies, environment file, or systemd unit changes. This restart behavior should be implemented during migration after verifying the intended unit configuration.

**Resources**: package (7), directory (1), git (1), execute (4), service (2), file (2).

## Dependencies

**External cookbook dependencies**: No external cookbook dependency information is confirmed by the supplied analysis. The original plan reports none declared in `cookbooks/fastapi-tutorial/metadata.rb`; verify against that file.

**System package dependencies**:
- `python3`
- `python3-pip`
- `python3-venv`
- `git`
- `postgresql`
- `postgresql-contrib`
- `libpq-dev`

**Service dependencies**:
- `postgresql`
- `fastapi-tutorial`
- The original plan reports that the FastAPI unit starts after `network.target` and `postgresql.service`; this unit ordering is not confirmed by the supplied analysis.

**Application source dependency**:
- Git checkout destination: `/opt/fastapi-tutorial`
- Reported repository: `https://github.com/dibanez/fastapi_tutorial.git` — unverified from the supplied analysis.
- Reported revision: `main` — unverified from the supplied analysis.

**Python dependency source**:
- `/opt/fastapi-tutorial/requirements.txt`
- Its presence in the application Git repository is not confirmed by the supplied analysis.

## Credentials

**Detection Summary**: 1 credential detected across 1 file.

**Source**:
  - **Provider**: Hardcoded
  - **URL**: None
  - **Path**: None

### PostgreSQL Password for the `fastapi` Role

- **Variable(s)**:
  - Inline password argument in the PostgreSQL role-creation SQL executed by `execute[create_db_user]`.
  - A password-bearing application database connection setting in `/opt/fastapi-tutorial/.env` is reported by the original plan but is not confirmed by the supplied analysis.
- **Inputs**:
  - PostgreSQL role: `fastapi`
  - PostgreSQL database: `fastapi_db`
  - Password input: hardcoded inline in `cookbooks/fastapi-tutorial/recipes/default.rb`; literal value omitted.
  - Reported connection details for the application environment file:
    - Connection scheme: `postgresql`
    - Host: `localhost`
    - Database: `fastapi_db`
    - Role: `fastapi`
  - The reported environment-file connection details are unverified because the `.env` file content was not supplied in the analysis.
- **Source file(s)**:
  - Defined and consumed in `cookbooks/fastapi-tutorial/recipes/default.rb` by `execute[create_db_user]`.
  - The `/opt/fastapi-tutorial/.env` file resource exists in `cookbooks/fastapi-tutorial/recipes/default.rb`; secret consumption by this file is unverified.
- **Current storage**: Hardcoded in the Chef recipe.
- **Usage context**:
  - Authenticates the PostgreSQL `fastapi` role during database-user creation.
  - The original plan reports that the same password is embedded in the application database connection setting; confirm this against the Chef source before migration.
  - No Chef data bags, encrypted data bags, Chef Vault, CyberArk, Conjur, HashiCorp Vault, AWS Secrets Manager, TLS private keys, or API-token references were detected.

**Migration handling**:
- Retrieve the PostgreSQL password from an Ansible Automation Platform credential, Ansible Vault, or supported external secret manager.
- Supply the retrieved secret to the PostgreSQL role-management task and, only if confirmed necessary, the application environment-file rendering task.
- Keep secret-store authentication distinct from the retrieved PostgreSQL password.
- Mark tasks that process the retrieved password with `no_log: true`.
- Do not place the password in playbooks, inventories, unencrypted variable files, systemd units, task output, or validation output.
- If `/opt/fastapi-tutorial/.env` contains the database password, set owner `root`, group `root`, and mode `0600`.

## Checks for the Migration

**Files to verify**:
```text
/opt/fastapi-tutorial
/opt/fastapi-tutorial/venv
/opt/fastapi-tutorial/requirements.txt
/opt/fastapi-tutorial/.env
/etc/systemd/system/fastapi-tutorial.service
```

**Database objects to verify**:
```text
PostgreSQL role: fastapi
PostgreSQL database: fastapi_db
Database owner: fastapi
```

**Service endpoints to check**:
- PostgreSQL local service: verify the configured Unix socket and/or TCP listener. TCP `5432` is conventional but not configured by the verified cookbook analysis.
- `fastapi-tutorial` application endpoint: verify from the deployed systemd unit. The original plan reports TCP `8000` on `0.0.0.0`, but this is unverified from the supplied analysis.
- Unix sockets: none are explicitly configured by the verified cookbook analysis.

**Templates rendered**:
- None. Template render count: `0`.
- The cookbook uses inline Chef `file` resources rather than ERB templates.

## Pre-flight checks:
```bash
# Confirm the required packages are installed.
dpkg-query -W -f='${Package} ${Status}\n' \
  python3 python3-pip python3-venv git postgresql postgresql-contrib libpq-dev \
  2>/dev/null || \
rpm -q python3 python3-pip python3-venv git postgresql postgresql-contrib libpq-dev

# Confirm the fastapi-tutorial application directory, virtual environment,
# and dependency manifest exist.
test -d /opt/fastapi-tutorial && echo "/opt/fastapi-tutorial exists"
test -d /opt/fastapi-tutorial/venv && echo "virtual environment exists"
test -f /opt/fastapi-tutorial/requirements.txt && echo "requirements.txt exists"
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/pip --version

# Inspect the Git checkout. Confirm its remote URL and revision against the
# verified Chef source before treating either result as compliant.
git -C /opt/fastapi-tutorial remote get-url origin
git -C /opt/fastapi-tutorial branch --show-current
git -C /opt/fastapi-tutorial rev-parse HEAD

# PostgreSQL service status and process check.
systemctl is-enabled postgresql
systemctl is-active postgresql
systemctl status postgresql --no-pager
pgrep -a postgres

# Verify PostgreSQL database objects individually.
sudo -u postgres psql -d postgres -tAc \
  "SELECT 1 FROM pg_roles WHERE rolname = 'fastapi';" \
  | grep -x '1'

sudo -u postgres psql -d postgres -tAc \
  "SELECT 1 FROM pg_database WHERE datname = 'fastapi_db';" \
  | grep -x '1'

sudo -u postgres psql -d postgres -tAc \
  "SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';" \
  | grep -x 'fastapi'

# Verify that fastapi_db is connectable through the local PostgreSQL service.
sudo -u postgres psql -d fastapi_db -c \
  "SELECT current_database(), current_user;"

# Inspect the application environment file without disclosing any secret value.
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION)=' /opt/fastapi-tutorial/.env || true
grep -q '^DATABASE_URL=' /opt/fastapi-tutorial/.env \
  && echo "DATABASE_URL is configured" || true

# Validate the fastapi-tutorial systemd unit and inspect the deployed settings.
stat -c '%U:%G %a %n' /etc/systemd/system/fastapi-tutorial.service
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl cat fastapi-tutorial

# FastAPI service status and process check for the named instance.
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl status fastapi-tutorial --no-pager
pgrep -af 'uvicorn|app.main:app' || true

# Identify the listener configured by the deployed fastapi-tutorial unit.
ss -ltnp
# If the verified unit confirms the original reported endpoint, check TCP 8000:
ss -ltnp | grep ':8000' || true

# Confirm PostgreSQL listens on the conventional TCP port only when TCP access
# is enabled by platform configuration.
ss -ltnp | grep ':5432' || true

# Test the FastAPI HTTP endpoint only after confirming its bind address and port
# from the deployed systemd unit. The original plan reports 127.0.0.1:8000.
curl --fail --show-error --silent \
  --connect-timeout 5 \
  -o /dev/null \
  -w 'FastAPI HTTP status: %{http_code}\n' \
  http://127.0.0.1:8000/ || true

# Journal checks. The cookbook does not confirm a separate application log file.
journalctl -u fastapi-tutorial -n 100 --no-pager
journalctl -u postgresql -n 100 --no-pager

# Resource and filesystem capacity checks.
ps -eo pid,user,cmd,%cpu,%mem --sort=-%mem \
  | grep -E '[u]vicorn|[p]ostgres' || true
df -h /opt /var/lib/postgresql 2>/dev/null || df -h /opt
```