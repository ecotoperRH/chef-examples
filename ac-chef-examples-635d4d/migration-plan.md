# MIGRATION FROM CHEF TO ANSIBLE

This repository is a Chef Solo/Policyfile configuration for a small, three-cookbook web application stack: hardened multi-site Nginx, Redis/Memcached caching, and a FastAPI tutorial application backed by local PostgreSQL. Chef 16+ is required by the local cookbook metadata; external cookbook versions are locked in the Policyfile lock. The configuration is suitable for a phased conversion into Ansible roles and a coordinating playbook, but it has several deployment correctness and security issues that must be resolved rather than copied verbatim.

The migration is moderate in scope (three local cookbooks) but has moderate-to-high operational risk because it changes SSH/firewall behavior, manages TLS private keys, creates database credentials, and relies on third-party Chef cookbooks and an unpinned application Git branch. A two-person team (platform/Ansible and application/security review) can reasonably complete an initial parity implementation and VM validation in **2–3 weeks**, followed by hardening and production readiness work. The supplied Vagrant environment should be treated as development/test only.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

**CRITICAL PATH VERIFICATION:**
Only modules whose paths appear in the supplied repository tree are listed below. External Chef Supermarket cookbooks are recorded under dependencies, not as local modules.

- **nginx-multisite**:
  - Description: Provisions an Nginx web server that hosts the `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local` static sites; it installs Nginx, renders core/security/site configuration, deploys supplied site index files, enables virtual hosts, and removes the default enabled site.
  - Path: `cookbooks/nginx-multisite`
  - Technology: Chef
  - Key Features: Per-site document roots and static content; SSL-enabled server configuration; generated self-signed certificates; Fail2ban, UFW, sysctl, and SSH hardening; a custom `lineinfile` resource is present in the cookbook.

- **cache**:
  - Description: Installs and enables Memcached and Redis, creates `/var/log/redis`, and configures a Redis server on port 6379 with authentication before applying a post-convergence Ruby configuration workaround.
  - Path: `cookbooks/cache`
  - Technology: Chef
  - Key Features: Memcached recipe inclusion; Redis authentication; Redis service enablement; direct cleanup of unsupported/undesired replication-related Redis directives in `/etc/redis/6379.conf`.

- **fastapi-tutorial**:
  - Description: Deploys the `dibanez/fastapi_tutorial` Python application from Git, creates a virtual environment, installs Python requirements, installs and starts local PostgreSQL, creates the application database/user, writes application database environment configuration, and runs Uvicorn as a systemd service.
  - Path: `cookbooks/fastapi-tutorial`
  - Technology: Chef
  - Key Features: Python 3 virtual environment; Git checkout of the `main` branch; local PostgreSQL database provisioning; systemd service on TCP/8000; `.env` database URL configuration.

### Infrastructure Files

- `Berksfile`: Declares local cookbooks and Chef Supermarket dependencies. It constrains Nginx, Memcached, and Redis cookbooks; the `ssl_certificate` declaration is commented out here, creating an inconsistency with the Policyfile.
- `Policyfile.rb`: Defines the `nginx-multisite-policy` run list and sources all three local cookbooks plus Nginx, SSL certificate, Memcached, and Redis dependencies. It is the intended dependency/run-list definition.
- `Policyfile.lock.json`: Locks resolved external versions, including `memcached` 6.1.0, `nginx` 12.3.1, `redisio` 7.2.4, `ssl_certificate` 2.1.0, and transitive `selinux` 6.2.4. Use it as the authoritative record of the currently resolved Chef dependency set, while confirming which recipes were actually converged.
- `solo.rb`: Chef Solo configuration that sets cache, cookbook paths, and console logging. Replace with Ansible configuration, inventories, and collection/role requirements.
- `solo.json`: Chef node/run-list input. Defines three sites, certificate/key directories, and enabled hardening choices. Convert these values into version-controlled role defaults and environment-specific `group_vars`; do not put secrets there.
- `Vagrantfile`: Development VM definition using `generic/fedora42`, libvirt, a private address (`192.168.121.10`), and HTTP/HTTPS port forwards. Preserve or replace this test harness with an Ansible provisioner/Molecule scenario.
- `vagrant-provision.sh`: Installs Chef/Berkshelf and runs Chef Solo after `apt-get` operations. It is internally inconsistent with the Fedora Vagrant box and should be replaced by an OS-correct bootstrap that invokes `ansible-playbook`.
- `cookbooks/nginx-multisite/attributes/default.rb`: Default sites, document roots, certificate paths, and security defaults. Note that its `/opt/server/...` document roots conflict with the `/var/www/...` values in `solo.json`; define a single Ansible variable precedence model and select the intended values.
- `cookbooks/nginx-multisite/templates/`: Nginx, per-site, Fail2ban, sysctl, and security templates. Convert them to Jinja2 only after preserving their current rendered semantics through configuration tests.
- `cookbooks/nginx-multisite/files/default/`: Static `index.html` files for the three named sites. Migrate as role files or application content deployment artifacts.

### Target Details

- **Operating System**: Ubuntu/Debian is strongly implied by `apt-get`, UFW, `www-data`, `/etc/nginx/sites-available`, and the configured `ssh` service name. Cookbook metadata also claims Ubuntu 18.04+ and CentOS 7+ support. However, the Vagrant box is Fedora 42, which conflicts with the provisioner and Nginx layout. Establish a supported target matrix before implementation; the current executable configuration most closely targets Ubuntu/Debian, not Fedora. Do not default to RHEL 9 because relevant source evidence specifies Debian-family mechanisms.
- **Virtual Machine Technology**: Vagrant with the libvirt provider (KVM/libvirt) is explicitly configured.
- **Cloud Platform**: Not specified; no cloud-provider tooling or metadata configuration is present.

## Migration Approach

Create an Ansible repository with a top-level playbook ordering roles as `security`/base prerequisites, `nginx_multisite`, `cache`, and `fastapi_tutorial`, with explicit handlers for daemon reloads and service reload/restarts. Although the Chef source has three cookbooks, splitting security from the Nginx role is recommended because SSH/firewall/sysctl policy is cross-cutting and needs an independently reviewed rollout. Keep role defaults non-sensitive; place environment topology in inventory/group variables and credentials/certificates in Ansible Vault or an approved external secret manager.

Build idempotence into database provisioning (`community.postgresql`), Git checkout, Python virtual environment/dependency installation, package management, Nginx site links, UFW policy, and Redis configuration. Test each role first on a disposable Ubuntu VM, then validate the full stack through Nginx virtual-host/TLS checks, cache service checks, PostgreSQL authentication, FastAPI health checks, and Ansible check/diff mode. Coordinate platform ownership of base/security/Nginx/cache with application ownership of FastAPI/PostgreSQL settings, and require security sign-off before hardening or credential changes reach shared hosts.

### Key Dependencies to Address

- **Chef Infra Client / Chef Solo 16+**: Remove runtime reliance; use `ansible-core` with a pinned Python/collection requirements file and CI lint/syntax checks.
- **Chef Berkshelf / Chef Supermarket**: Replace dependency resolution with repository-owned Ansible roles and `collections/requirements.yml`. No direct conversion of Berkshelf vendoring is needed.
- **nginx Chef cookbook (locked 12.3.1)**: The local Nginx cookbook installs/configures Nginx directly rather than including this cookbook in its reviewed entrypoint. Confirm whether it is unused or used transitively; implement with `ansible.builtin.package`, templates, file/link tasks, and service handlers rather than retaining a third-party Chef dependency.
- **memcached Chef cookbook (locked 6.1.0)**: Replace with OS package/service tasks (or a reviewed Ansible role), explicitly setting service state and any required configuration not visible in the local recipe.
- **redisio Chef cookbook (locked 7.2.4)**: Replace with OS-specific Redis packages, a managed Redis configuration template/drop-in, and a service handler. Reassess the Chef Ruby cleanup hack instead of carrying it forward.
- **ssl_certificate Chef cookbook (locked 2.1.0)**: The reviewed SSL recipe uses OpenSSL directly, but the Policyfile locks this cookbook. Replace development self-signed issuance with `community.crypto` tasks, or production certificate deployment/ACME integration as approved. Resolve the mismatch with the commented Berksfile entry.
- **selinux Chef cookbook (locked 6.2.4)**: Appears as a locked transitive dependency. Determine whether it was ever applied; only add SELinux tasks when the approved target OS and required policy are known.
- **Python application dependencies**: `requirements.txt` is retrieved from the remote application repository and was not present in this repository. Use a pinned Git revision/tag and preferably dependency hashes or a vetted artifact/package source.
- **PostgreSQL client tooling**: Use `community.postgresql` and ensure its controller/managed-host Python driver prerequisite is declared. Avoid shell `psql` commands with ignored failures.

### Security Considerations

- **Hardcoded Redis password**: `cache::default` embeds `redis_secure_password_123` in source. Move the Redis password to Ansible Vault/external secrets, rotate it, set restricted Redis configuration permissions, and validate application consumers before enforcing authentication.
- **Hardcoded PostgreSQL/FastAPI credentials**: `fastapi` / `fastapi_password` appears both in SQL commands and in `/opt/fastapi-tutorial/.env`. Move the database password and full database URL to encrypted variables or a secret manager; rotate the exposed password. Render `.env` with a dedicated non-root service account and restrictive mode (for example, `0600`), not the current world-readable `0644`.
- **TLS keys and certificates**: Nginx sites use generated 2048-bit RSA self-signed certificates valid for 365 days. The key directory mode is `0710` and key files are `0640`, group `ssl-cert`. Preserve least privilege but use managed production certificates/renewal and secure secret distribution for non-development deployments. Do not use the Chef `-nodes` self-signed pattern as a production certificate process.
- **SSH hardening risk**: Root login and password authentication are disabled through direct `sed` edits to `sshd_config`; a migration can lock out administrators if key access, correct daemon name, and syntax validation are not verified first. Use `blockinfile`/a drop-in where supported, `sshd -t` validation, serial rollout, and a break-glass path.
- **Firewall policy**: UFW defaults to deny and allows SSH/HTTP/HTTPS. Implement declaratively with `community.general.ufw` only on Ubuntu/Debian targets, preserving management access and validating existing rules before enablement. Use an OS-appropriate firewall role for Fedora/RHEL if that becomes the target.
- **Fail2ban and sysctl hardening**: Convert reviewed templates to Jinja2 and validate against the approved OS/security baseline; apply sysctl changes through Ansible modules and controlled handlers.
- **Service privilege exposure**: FastAPI is explicitly run as `root` and listens on all interfaces at port 8000. Create a dedicated non-login application user, use a systemd hardening profile, restrict file ownership, and normally expose the service only behind Nginx (prefer localhost binding unless an external requirement exists).
- **Supply chain controls**: Chef is installed through a remote curl-to-shell installer, Berkshelf downloads public artifacts, and the application tracks mutable Git `main`. Replace these with pinned, verified packages/collections and immutable application revisions.
- **Credential patterns by module**:
  - `nginx-multisite`: TLS private keys/certificates and SSH/firewall settings; no application password was seen in its reviewed entrypoint, but self-signed key generation is present.
  - `cache`: A hardcoded Redis `requirepass` is present.
  - `fastapi-tutorial`: A hardcoded PostgreSQL user/password and plaintext `DATABASE_URL` in `.env` are present.

### Technical Challenges

- **Conflicting platform assumptions**: Fedora 42/libvirt is configured while provisioning uses APT, UFW, Debian Nginx directories, `www-data`, and `ssh`; metadata claims both Ubuntu and CentOS support. Select and test one authoritative OS target first, then add a separately tested OS abstraction layer if multi-platform support is required.
- **Chef input precedence conflict**: `solo.json` overrides Nginx document roots from attributes, resulting in different intended content paths. Inventory and group variables must have documented precedence and a configuration decision for the production values.
- **Incomplete/ambiguous third-party dependency usage**: Policyfile locks more cookbooks than are explicitly included by the reviewed local entrypoints, and Berksfile differs on `ssl_certificate`. Review a real Chef convergence log or rendered policy before declaring feature parity.
- **Imperative workarounds and non-idempotent shell**: Redis configuration is mutated by Ruby regex replacement, SSL is generated with shell OpenSSL, firewall/SSH changes use shell commands, and database creation masks errors using `|| true`. Replace these with idempotent Ansible modules/templates and fail clearly on unexpected database or configuration errors.
- **Nginx/application integration is not explicit**: The FastAPI service starts on 8000, but the reviewed Nginx plan primarily deploys static sites. Confirm whether proxying to FastAPI is intended before introducing an upstream configuration.
- **Dependency and service ordering**: The application requires PostgreSQL and deployment content; Nginx depends on valid configuration/certificates; hardening can affect remote connectivity. Encode dependencies through play order, handlers, health checks, and staged/serial rollout.
- **Team coordination and acceptance**: Assign owners for platform base/security, web/TLS, cache, and application/database. Maintain a source-to-role traceability matrix, document decisions on target OS and certificate strategy, and make security and application owners approve acceptance tests before cutover.

### Migration Order

1. **Foundation and security baseline** (new shared role derived from `nginx-multisite::security`): Decide target OS, inventory/variable layout, package abstraction, remote-access safety controls, firewall behavior, and VM/CI test process. Deploy first only to disposable hosts and validate SSH continuity.
2. **cache**: Migrate Memcached and Redis packages/services/configuration, replacing the hardcoded Redis secret and the Chef post-processing hack. Verify authentication and any application cache consumers.
3. **fastapi-tutorial**: Provision PostgreSQL, secure database roles/secrets, application checkout at an immutable revision, virtual environment, restricted systemd service, and health checks. Verify database migration/application startup requirements not represented in the source.
4. **nginx-multisite**: Migrate Nginx templates, static assets, virtual hosts, TLS material, and handlers after the target platform and certificate approach are agreed. Validate all three site names, HTTP/HTTPS behavior, permissions, Fail2ban, and Nginx syntax.
5. **Integrated cutover**: Run the combined playbook in the libvirt Vagrant test VM or replacement test environment, execute end-to-end smoke/security tests, compare rendered service/configuration state with Chef intent, then roll out serially with rollback procedures.

### Assumptions

- The three directories under `cookbooks/` are the complete set of local Chef cookbooks; no Puppet, Salt, PowerShell, or existing Ansible modules are present in the supplied tree.
- The Policyfile run list (`nginx-multisite`, `cache`, `fastapi-tutorial`) represents the intended complete node configuration.
- Ubuntu/Debian is the intended managed OS despite the Fedora 42 Vagrant box; this must be confirmed before role implementation.
- The referenced Chef Supermarket cookbook versions in `Policyfile.lock.json` are dependency records, not local source modules to migrate individually.
- The self-signed certificates and cluster-local DNS names are development/test constructs, not approved production TLS/DNS requirements.
- `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local` need DNS/hosts resolution outside the supplied configuration; the Vagrant host-entry provisioner is commented out.
- The FastAPI Git repository, its `main` branch contents, dependency file, database schema/migrations, and health endpoint are external to this repository and require application-owner validation.
- PostgreSQL is intended to be local to the FastAPI VM, based on `localhost` in the database URL; high availability, backup, restore, and lifecycle policies are not configured in the reviewed source.
- Memcached and Redis exposure/bind addresses, persistence, TLS, monitoring, and consumer configuration are not defined in the reviewed local recipes and need explicit target-state decisions.
- Production secrets must not reuse values exposed in the Chef source; credentials should be rotated before or during migration.
- The exact contents of templates and static HTML files were not independently audited for functional or security equivalence; convert and test their rendered output as part of implementation.
