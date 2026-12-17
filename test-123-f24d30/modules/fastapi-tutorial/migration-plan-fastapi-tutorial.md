---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI tutorial application from a Git checkout into `/opt/fastapi-tutorial`, creates a Python virtual environment, installs dependencies, manages a `fastapi-tutorial` systemd service, and provisions a local PostgreSQL database named `fastapi_db` with the `fastapi` role. The application service unit content, Git repository URL/revision, application port, and `.env` content were present in the original plan but are unverified by the supplied recipe analysis; retain and confirm them against the recipe source before migration.

## Service Type and Instances

**Service Type**: FastAPI application server with a local PostgreSQL database dependency. The exact Uvicorn binding and TCP port are unverified because the systemd unit content was not included in the supplied analysis.

**Configured Instances**:
- **fastapi-tutorial**: FastAPI application service managed by systemd.
  - Location/Path: `/opt/fastapi-tutorial`
  - Python virtual environment: `/opt/fastapi-tutorial/venv`
  - Git checkout: `git[/opt/fastapi-tutorial]` with `sync` action; repository URL and revision are unverified.
  - Service unit path: `/etc/systemd/system/fastapi-tutorial.service`
  - Port/Socket: Uvicorn binding to `0.0.0.0:8000` was stated in the original plan but is unverified from the supplied analysis.
  - Key Config: The `service[fastapi-tutorial]` resource is present. Unit ownership, mode, service user, command, startup ordering, restart behavior, and enable/start behavior require confirmation from the original recipe source.

- **postgresql**: Local PostgreSQL database service.
  - Location/Path: Distribution-managed PostgreSQL data and configuration paths are not declared by the cookbook.
  - Port/Socket: The cookbook does not configure a port or socket. A standard package installation commonly uses TCP port `5432`, but this is distribution-dependent.
  - Key Config:
    - Packages installed: `postgresql`, `postgresql-contrib`, `libpq-dev`
    - Service `postgresql` is enabled and started.
    - Database: `fastapi_db`
    - Database owner: `fastapi`
    - Privileges: all privileges on `fastapi_db` are granted to `fastapi`.

No iterable collection attributes or `.each` loops are present.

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
None.
```

**Attributes:**
```text
None.
```

**Files:**
```text
None. The cookbook creates inline-content files with Chef file resources; it does not deploy cookbook static files.
```

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Installs the required operating-system packages:
     - `python3`
     - `python3-pip`
     - `python3-venv`
     - `git`
     - `postgresql`
     - `postgresql-contrib`
     - `libpq-dev`
   - No package versions are pinned by the cookbook.

2. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Creates the application directory:
     ```text
     /opt/fastapi-tutorial
     ```
   - The directory resource is verified. Its ownership, mode, and recursive-parent behavior are unverified from the supplied analysis.

3. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Synchronizes the FastAPI source checkout into:
     ```text
     /opt/fastapi-tutorial
     ```
   - Chef action: `sync`.
   - The Git resource and destination are verified.
   - The repository URL and Git revision stated in the original plan are unverified and must be confirmed from the recipe source before implementing the Ansible `ansible.builtin.git` task.

4. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Creates the Python virtual environment with:
     ```bash
     python3 -m venv /opt/fastapi-tutorial/venv
     ```
   - The command is verified.
   - The asserted Chef guard that runs the command only when `/opt/fastapi-tutorial/venv` does not exist is unverified from the supplied analysis. Confirm the original `not_if` or other guard before preserving that idempotence behavior.

5. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Installs application dependencies with:
     ```bash
     /opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt
     ```
   - The dependency-install command is verified.
   - The asserted Chef working directory of `/opt/fastapi-tutorial` is unverified from the supplied analysis.
   - For an idempotent Ansible implementation, use `ansible.builtin.pip` with the verified requirements path and virtual environment path.

6. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Enables and starts the PostgreSQL service:
     ```text
     postgresql
     ```

7. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Provisions local PostgreSQL access:
     - Creates the `fastapi` database role using a hardcoded password.
     - Creates the `fastapi_db` database owned by `fastapi`.
     - Grants all privileges on `fastapi_db` to `fastapi`.
   - The PostgreSQL commands execute as the `postgres` operating-system user through `sudo -u postgres psql`.
   - Each SQL command ends in `|| true`, suppressing both expected idempotence errors and genuine provisioning failures.
   - For the Ansible migration, do not reproduce `|| true`. Use idempotent PostgreSQL modules such as:
     - `community.postgresql.postgresql_user`
     - `community.postgresql.postgresql_db`
     - `community.postgresql.postgresql_privs`
   - Execute PostgreSQL tasks with `become_user: postgres`.
   - PostgreSQL Ansible modules may require a Python PostgreSQL driver on the managed node. The cookbook installs `libpq-dev` but does not explicitly install a Python PostgreSQL driver.

8. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Creates the inline-content environment file:
     ```text
     /opt/fastapi-tutorial/.env
     ```
   - The file resource is verified.
   - File ownership, mode, and contents—including whether a database connection URL is present—are unverified from the supplied analysis.
   - If the file contains database connection credentials, render the secret from an approved credential source and use `no_log: true` for tasks handling that value.

9. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Creates the inline-content systemd unit file:
     ```text
     /etc/systemd/system/fastapi-tutorial.service
     ```
   - The file resource is verified.
   - Unit-file ownership, mode, description, dependency ordering, service user, working directory, environment variables, Uvicorn command, listener address, port, restart policy, and install target are unverified from the supplied analysis.
   - Confirm the complete unit content from the original recipe source before migration.

10. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Defines a dormant systemd daemon reload command:
      ```bash
      systemctl daemon-reload
      ```
    - Chef action: `nothing`.
    - The daemon-reload command and dormant action are verified.
    - The notification relationship from the systemd unit file to this resource is unverified from the supplied analysis.
    - In Ansible, deploy the unit through a task that notifies an `ansible.builtin.systemd` handler with `daemon_reload: true` after confirming the original notification behavior.

11. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Manages the `fastapi-tutorial` service resource.
    - The service resource name is verified.
    - Its enable/start actions and restart-notification behavior are unverified from the supplied analysis.
    - Confirm whether changes to the application checkout, Python dependencies, `.env`, or unit file should restart `fastapi-tutorial`; restarting on such changes is an operational enhancement unless verified in the original recipe.

**Resources: package (1), directory (1), git (1), execute (4), service (2), file (2).**

## Dependencies

**External cookbook dependencies**: No external cookbook dependencies are declared in the original plan, but `metadata.rb` was not included in the supplied analysis. This requires confirmation.

**System package dependencies**:
- `python3`
- `python3-pip`
- `python3-venv`
- `git`
- `postgresql`
- `postgresql-contrib`
- `libpq-dev`

**Service dependencies**:
- `postgresql`: enabled and started before PostgreSQL database provisioning.
- `fastapi-tutorial`: a named Chef service resource is present; exact unit configuration and service actions require confirmation.
- `systemd`: a dormant daemon-reload command is defined. The notification edge from the unit file is unverified.

## Credentials

**Detection Summary**: 1 credential detected across 1 file.

**Source**:
- **Provider**: Hardcoded in the Chef recipe
- **URL**: None
- **Path**: None

### PostgreSQL Application Role Password

- **Variable(s)**:
  - PostgreSQL role password used when creating role `fastapi`
  - Possible database connection-password component in `/opt/fastapi-tutorial/.env`; this use is unverified.
- **Inputs**:
  - Database role: `fastapi`
  - Database: `fastapi_db`
  - PostgreSQL administrative execution context: `sudo -u postgres psql`
  - Application database host and connection URL format were stated in the original plan but are unverified because `.env` content was not available in the supplied analysis.
- **Source file(s)**:
  - Defined and consumed in `cookbooks/fastapi-tutorial/recipes/default.rb` by the `create_db_user` execute resource.
  - Possible additional consumption by `file[/opt/fastapi-tutorial/.env]` is unverified.
- **Current storage**: Hardcoded in the database-user creation command.
- **Usage context**: Authenticates creation of the local PostgreSQL role `fastapi`. Application authentication using this same value is unverified pending confirmation of `.env` content.

**AAP/Ansible migration guidance**:
- Supply the PostgreSQL application-role password from an AAP credential, Ansible Vault-encrypted variable, or approved external secret manager.
- Keep secret-store authentication distinct from the retrieved PostgreSQL password.
- Pass the retrieved password only to the database-role task and any confirmed application connection-file rendering task.
- Apply `no_log: true` to tasks that process the password.
- If the `.env` file contains a database credential, consider restrictive permissions such as `0640` or `0600` where application compatibility permits. This is a security improvement from the unverified original file mode.
- No Chef data bag, encrypted data bag, Chef Vault, CyberArk/Conjur lookup, environment-secret lookup, TLS private key, certificate, or other secret-store integration is referenced by the analyzed execution flow.

## Checks for the Migration

**Files to verify**:
- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`

**Service endpoints to check**:
- **fastapi-tutorial**: The original plan identifies Uvicorn at `0.0.0.0:8000`, but this binding and port are unverified pending review of `/etc/systemd/system/fastapi-tutorial.service`.
- **postgresql**: The cookbook does not configure a listener port or socket. Verify the distribution-specific PostgreSQL listener configuration; TCP port `5432` is a conventional default, not a cookbook-defined setting.

**Templates rendered**:
- None. The cookbook contains no template resources or `.erb` files.
- Inline file content is written once to `/opt/fastapi-tutorial/.env`.
- Inline file content is written once to `/etc/systemd/system/fastapi-tutorial.service`.

## Pre-flight checks:
```bash
# Verify required packages on Debian/Ubuntu hosts.
dpkg-query -W python3 python3-pip python3-venv git postgresql postgresql-contrib libpq-dev

# Verify required packages on RHEL/CentOS hosts.
rpm -q python3 python3-pip git postgresql postgresql-contrib libpq-devel

# Verify the fastapi-tutorial application instance.
test -d /opt/fastapi-tutorial && echo "fastapi-tutorial application directory exists"
test -d /opt/fastapi-tutorial/venv && echo "fastapi-tutorial virtual environment exists"
test -f /opt/fastapi-tutorial/requirements.txt && echo "requirements.txt exists"
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/pip --version

# Verify the two inline Chef-managed file paths without exposing secret values.
test -f /opt/fastapi-tutorial/.env && echo ".env exists"
test -f /etc/systemd/system/fastapi-tutorial.service && echo "systemd unit exists"
stat -c '%a %U:%G %n' /opt/fastapi-tutorial/.env
stat -c '%a %U:%G %n' /etc/systemd/system/fastapi-tutorial.service
grep -q '^PROJECT_NAME=' /opt/fastapi-tutorial/.env && echo "PROJECT_NAME key exists"
grep -q '^API_VERSION=' /opt/fastapi-tutorial/.env && echo "API_VERSION key exists"
grep -q '^DATABASE_URL=' /opt/fastapi-tutorial/.env && echo "DATABASE_URL key exists"

# Confirm the systemd unit content against the original recipe before relying on its command or endpoint.
systemctl daemon-reload
systemctl cat fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl status fastapi-tutorial --no-pager
journalctl -u fastapi-tutorial -n 100 --no-pager

# Verify the postgresql instance.
systemctl is-enabled postgresql
systemctl is-active postgresql
systemctl status postgresql --no-pager
journalctl -u postgresql -n 100 --no-pager

# Verify PostgreSQL readiness and explicitly named database objects.
sudo -u postgres psql -d postgres -tAc "SELECT 1;"
sudo -u postgres psql -d postgres -tAc \
  "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"
sudo -u postgres psql -d postgres -tAc \
  "SELECT datname FROM pg_database WHERE datname = 'fastapi_db';"
sudo -u postgres psql -d postgres -tAc \
  "SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"

# Inspect PostgreSQL listeners. Port 5432 is conventional but not cookbook-configured.
ss -ltnp | grep '[p]ostgres' || true

# After confirming the systemd unit's Uvicorn command from recipe source,
# verify the configured fastapi-tutorial listener and application response.
ps -ef | grep '[u]vicorn app.main:app' || true
ss -ltnp | grep ':8000' || true
curl -i --max-time 10 http://127.0.0.1:8000/ || true
```