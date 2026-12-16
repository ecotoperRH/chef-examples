---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys one FastAPI application service, `fastapi-tutorial`, and enables a local PostgreSQL service. The analyzed recipe installs required system packages, creates `/opt/fastapi-tutorial`, synchronizes a Git checkout, creates a Python virtual environment, installs Python dependencies, provisions PostgreSQL role `fastapi` and database `fastapi_db`, writes `/opt/fastapi-tutorial/.env` and `/etc/systemd/system/fastapi-tutorial.service`, reloads systemd when notified, and enables and starts both PostgreSQL and FastAPI. Git properties, file contents, ownership, permissions, systemd configuration, application port, and repository inventory details require direct verification from the source recipe and repository.

## Service Type and Instances

**Service Type**: FastAPI application server with a local PostgreSQL database dependency.

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application system service.
  - Location/Path: `/opt/fastapi-tutorial`
  - Service unit path: `/etc/systemd/system/fastapi-tutorial.service`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Port/Socket: Requires verification from the systemd unit content in `cookbooks/fastapi-tutorial/recipes/default.rb`; the prior plan identified TCP port `8000`, but this was not confirmed by the supplied structured analysis.
  - Key Config: The recipe creates `/opt/fastapi-tutorial/.env` and `/etc/systemd/system/fastapi-tutorial.service`; their content, ownership, mode, and notification behavior require source-recipe verification.

- **postgresql**: Local PostgreSQL service used by the FastAPI application.
  - Database: `fastapi_db`
  - Database role: `fastapi`
  - Port/Socket: Not explicitly identified by the analyzed recipe; validate the package-default PostgreSQL listener and socket configuration on the target platform.
  - Key Config: The recipe executes SQL to create role `fastapi`, create database `fastapi_db` owned by `fastapi`, and grant all database privileges on `fastapi_db` to `fastapi`.

There are no confirmed Chef collection iterations in the analyzed recipe. No `.each` loops require expansion.

## File Structure

**MANDATORY: Preserve this section from the original plan.**

**Recipes:**
```text
recipes/default.rb
```

**Providers:**
```text
None.
```

**Templates:**
```text
None. The cookbook uses inline Chef `file` resource content rather than ERB templates.
```

**Attributes:**
```text
None.
```

**Files:**
```text
None.
```

The original plan’s file inventory must be verified against the cookbook repository. The supplied structured analysis confirms only `cookbooks/fastapi-tutorial/recipes/default.rb`; it does not independently confirm template, attribute, provider, or additional-file inventories.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Installs the following unversioned system packages with one `package` resource:
     - `python3`
     - `python3-pip`
     - `python3-venv`
     - `git`
     - `postgresql`
     - `postgresql-contrib`
     - `libpq-dev`
   - Creates application directory `/opt/fastapi-tutorial` with one `directory` resource.
   - Synchronizes Git checkout `/opt/fastapi-tutorial` with one `git` resource using action `sync`.
     - The repository URL, revision, authentication configuration, and other Git properties require direct verification from the recipe.
   - Creates a Python virtual environment with `execute[create_venv]`:
     ```bash
     python3 -m venv /opt/fastapi-tutorial/venv
     ```
     - Any Chef guard or idempotence condition for this command requires source-recipe verification.
   - Installs Python dependencies with `execute[install_dependencies]`:
     ```bash
     /opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt
     ```
     - The command’s working directory and any idempotence guard require source-recipe verification.
   - Enables and starts `postgresql` with one `service` resource.
   - Provisions PostgreSQL with one execute resource that runs the following commands:
     ```bash
     sudo -u postgres psql -c "CREATE USER fastapi WITH PASSWORD 'fastapi_password';" || true
     sudo -u postgres psql -c "CREATE DATABASE fastapi_db OWNER fastapi;" || true
     sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE fastapi_db TO fastapi;" || true
     ```
     - The `|| true` suffix suppresses failures, including failures other than already-existing database objects.
   - Creates `/opt/fastapi-tutorial/.env` with one `file` resource.
     - File content, owner, group, mode, and whether content is inline or template-based require source-recipe verification.
   - Creates `/etc/systemd/system/fastapi-tutorial.service` with one `file` resource.
     - Unit content, owner, group, mode, and notification configuration require source-recipe verification.
   - Defines `execute[systemctl daemon-reload]`:
     ```bash
     systemctl daemon-reload
     ```
     - The analyzed execution tree identifies this resource as notification-driven; the notifying resource and timing require source-recipe verification.
   - Enables and starts `fastapi-tutorial` with one `service` resource.

## Dependencies

**External cookbook dependencies**: Not confirmed by the supplied structured analysis. Verify `cookbooks/fastapi-tutorial/metadata.rb` before migration.

**System package dependencies**:
- `python3`
- `python3-pip`
- `python3-venv`
- `git`
- `postgresql`
- `postgresql-contrib`
- `libpq-dev`

**Service dependencies**:
- `postgresql` must be enabled and started before PostgreSQL role and database provisioning.
- `fastapi-tutorial` is enabled and started after its systemd unit is created.
- Any explicit systemd ordering, dependency, restart, or reload relationships require verification from the unit-file resource content.

## Credentials

**Detection Summary**: 1 credential detected across 1 file.

**Source**:
  - **Provider**: Hardcoded / Internal
  - **URL**: None
  - **Path**: None

### PostgreSQL Password for the `fastapi` Role

- **Variable(s)**:
  - Literal PostgreSQL password: `fastapi_password`
  - PostgreSQL role: `fastapi`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Hardcoded plaintext in the PostgreSQL provisioning command.
- **Usage context**:
  - Used to create PostgreSQL role `fastapi`:
    ```sql
    CREATE USER fastapi WITH PASSWORD 'fastapi_password';
    ```
  - The prior plan stated that this password is also written to `/opt/fastapi-tutorial/.env`; this requires direct verification of the file resource content.

Store the password in Ansible Vault or an approved secret manager. Do not store it in plaintext role defaults, inventory, source control, or job templates. Mark tasks that render the password or a derived database URL with `no_log: true`.

## Checks for the Migration

**Files to verify**:
- `cookbooks/fastapi-tutorial/recipes/default.rb`
- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`

**Service endpoints to check**:
- **postgresql**: Confirm the local PostgreSQL TCP listener port and Unix socket directory from the target platform’s PostgreSQL configuration.
- **fastapi-tutorial**: Confirm bind address, TCP port, and Uvicorn command from `/etc/systemd/system/fastapi-tutorial.service`. The previously documented `0.0.0.0:8000` endpoint is pending source-recipe verification.

**Templates rendered**:
- No template rendering is confirmed by the supplied structured analysis.
- Two Chef `file` resources are confirmed:
  - `/opt/fastapi-tutorial/.env`
  - `/etc/systemd/system/fastapi-tutorial.service`
- Verify whether these resources use inline content or templates before migration. Render count cannot be confirmed from the supplied analysis.

## Pre-flight checks:
```bash
# ---- Cookbook source verification ----

# Verify Git resource properties, directory properties, file content, ownership,
# permissions, notifications, guards, and systemd configuration directly from
# the source recipe.
grep -nE '^(package|directory|git|execute|service|file) ' \
  cookbooks/fastapi-tutorial/recipes/default.rb

# Confirm all expected package names are available for the target platform.
# libpq-dev is Debian/Ubuntu naming and may require platform-specific handling.
command -v python3
command -v git
command -v psql

# ---- PostgreSQL instance: postgresql ----

systemctl is-enabled postgresql
systemctl is-active postgresql
systemctl status postgresql --no-pager

# Verify PostgreSQL role fastapi.
sudo -u postgres psql -tAc \
  "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"
# Expected output: fastapi

# Verify PostgreSQL database fastapi_db and its owner.
sudo -u postgres psql -tAc \
  "SELECT datname || ':' || pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"
# Expected output: fastapi_db:fastapi

# Verify database privileges granted to role fastapi.
sudo -u postgres psql -tAc \
  "SELECT has_database_privilege('fastapi', 'fastapi_db', 'ALL');"
# Expected output: t

# Identify package-default PostgreSQL listeners and sockets.
sudo -u postgres psql -tAc "SHOW port;"
sudo -u postgres psql -tAc "SHOW listen_addresses;"
sudo -u postgres psql -tAc "SHOW unix_socket_directories;"
ss -ltnp | grep '[p]ostgres' || true

# Test database authentication. Retrieve the password from the approved secret
# store rather than placing it directly in shell history.
PGPASSWORD="${FASTAPI_TUTORIAL_DB_PASSWORD}" psql \
  -h localhost \
  -U fastapi \
  -d fastapi_db \
  -c "SELECT current_database(), current_user;"

# ---- FastAPI instance: fastapi-tutorial ----

# Verify required application paths.
test -d /opt/fastapi-tutorial
test -d /opt/fastapi-tutorial/venv
test -f /opt/fastapi-tutorial/requirements.txt
test -f /opt/fastapi-tutorial/.env
test -f /etc/systemd/system/fastapi-tutorial.service

# Verify virtual-environment executables.
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/pip --version
/opt/fastapi-tutorial/venv/bin/uvicorn --version

# Verify the checked-out repository and current revision after confirming the
# declared repository URL and revision in the source recipe.
git -C /opt/fastapi-tutorial remote -v
git -C /opt/fastapi-tutorial branch --show-current
git -C /opt/fastapi-tutorial rev-parse HEAD

# Verify the named FastAPI systemd service.
systemctl daemon-reload
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl status fastapi-tutorial --no-pager
systemctl cat fastapi-tutorial
systemctl show fastapi-tutorial \
  -p LoadState -p ActiveState -p SubState -p User -p WorkingDirectory -p ExecStart

# Inspect the generated files after confirming expected source-recipe content.
stat -c '%a %U:%G %n' /opt/fastapi-tutorial
stat -c '%a %U:%G %n' /opt/fastapi-tutorial/.env
stat -c '%a %U:%G %n' /etc/systemd/system/fastapi-tutorial.service
cat /etc/systemd/system/fastapi-tutorial.service

# Determine the FastAPI bind address and port from the verified systemd unit,
# then test the resulting listener and HTTP endpoint.
ps -ef | grep '[u]vicorn' || true
ss -ltnp | grep '[p]ython\|[u]vicorn' || true

# After identifying the configured port, substitute it below.
# curl -i --max-time 10 http://127.0.0.1:<verified-port>/

# ---- Logs ----

journalctl -u postgresql -n 100 --no-pager
journalctl -u fastapi-tutorial -n 100 --no-pager
```