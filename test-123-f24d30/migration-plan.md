# MIGRATION FROM CHEF TO ANSIBLE

This is a small Chef Solo/Policyfile repository containing three local Chef cookbooks, orchestrated as one host build: a hardened multi-site Nginx frontend, Redis/Memcached caching, and a FastAPI tutorial application backed by local PostgreSQL. The migration is moderate in complexity rather than large in scale: the individual resource mappings are conventional, but the source has operating-system inconsistencies, unpinned application dependencies, imperative shell workarounds, generated TLS material, and exposed credentials that must be corrected rather than copied.

A practical delivery estimate is **2–3 engineer-weeks** for role implementation, integration testing, security remediation, documentation, and a staged cutover. This assumes access to a compatible test VM and a decision on the supported Linux distribution. Assign one owner for platform/security and one for application/database validation; review role interfaces and variable/secrets contracts before implementation.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **cache**:
  - Description: Installs and enables Memcached plus a Redis server on port 6379; creates the Redis log directory, configures Redis authentication, and applies an imperative post-install configuration cleanup.
  - Path: `cookbooks/cache`
  - Technology: Chef
  - Key Features: `memcached` and `redisio` cookbook inclusion, Redis service enablement, `/var/log/redis` ownership, Redis password configuration, legacy configuration-line removal workaround.

- **fastapi-tutorial**:
  - Description: Deploys the Git-hosted `dibanez/fastapi_tutorial` Python application, creates a virtual environment, installs its requirements, provisions a local PostgreSQL database/user, writes application environment configuration, and runs Uvicorn as a systemd service.
  - Path: `cookbooks/fastapi-tutorial`
  - Technology: Chef
  - Key Features: Python 3 and PostgreSQL packages, Git checkout of the `main` branch, virtualenv/pip installation, PostgreSQL database provisioning, `.env` configuration, systemd service on port 8000.

- **nginx-multisite**:
  - Description: Configures a hardened Nginx static multi-site server for `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`; installs site content, generates development self-signed TLS certificates, and applies host/network hardening.
  - Path: `cookbooks/nginx-multisite`
  - Technology: Chef
  - Key Features: Nginx configuration and virtual-host templates, HTTP-to-HTTPS redirect, TLS 1.2/1.3 and security headers, static content deployment, Fail2ban, UFW allow-list/default deny policy, sysctl hardening, SSH root/password-login disablement, and per-site self-signed certificates.

**CRITICAL PATH VERIFICATION:** All module paths above were present in the supplied repository tree. The inventory intentionally lists the three local cookbooks separately; Supermarket cookbooks are dependencies, not repository modules.

### Infrastructure Files

- `Berksfile`: Declares the three local cookbooks and Supermarket sources for Nginx, Memcached, and Redis. Replace Berkshelf resolution with an Ansible collection/role dependency policy and pinned Python collections where needed.
- `Policyfile.rb`: Defines the effective Chef run list (`nginx-multisite`, `cache`, `fastapi-tutorial`) and requests external cookbook versions. Convert this orchestration into a top-level Ansible playbook with ordered role inclusion.
- `Policyfile.lock.json`: Records resolved versions including Nginx 12.3.1, Memcached 6.1.0, Redisio 7.2.4, SSL Certificate 2.1.0, and transitive SELinux 6.2.4. Use it as the dependency baseline and document intentional changes; it also shows the local cookbook lock was generated from a dirty working tree.
- `solo.json`: Chef Solo run list and deployment variables for the three virtual hosts, TLS paths, and security booleans. Rehome as role defaults plus environment-specific `group_vars`; reconcile its document roots with cookbook defaults before migration.
- `solo.rb`: Chef Solo cache, cookbook-path, and logging configuration. No direct Ansible equivalent is required beyond inventory, `ansible.cfg`, and CI logging conventions.
- `Vagrantfile`: Local test environment definition using `generic/fedora42`, libvirt, 2 GiB RAM, 2 CPUs, private IP `192.168.121.10`, and forwarded HTTP/HTTPS ports. Retain or replace with Molecule/libvirt testing; verify the target OS decision first.
- `vagrant-provision.sh`: Bootstrap script that uses `apt-get`, installs Chef from an unauthenticated curl pipe, resolves Berkshelf dependencies, vendors cookbooks, and runs Chef Solo. Replace with an Ansible control-node/test workflow; do not carry forward the curl-to-shell installation pattern.
- `cookbooks/nginx-multisite/templates/default/*.erb`: Nginx, site, Fail2ban, and sysctl templates. Translate to Jinja2 templates and validate rendered Nginx syntax before service reload.
- `cookbooks/nginx-multisite/files/default/{test,ci,status}/index.html`: Static site assets that should be copied by the Nginx role.
- `cookbooks/nginx-multisite/resources/lineinfile.rb`: Custom Chef resource present in the cookbook. It is not invoked by the reviewed primary recipes; evaluate it only if later scope discovers use. Ansible has a built-in `ansible.builtin.lineinfile` equivalent.
- `project-plan.md`: Tool/project specification documentation, not source infrastructure configuration; retain as project context only.
- `x2a-rules/d5872732-f37d-4221-8ddd-af1d68455083.md`: Migration-tool rule/documentation artifact; it is not a deployable Chef module and should be reviewed by the migration tooling owner if that tool remains in scope.

### Target Details

- **Operating System**: The source cookbooks explicitly support Ubuntu 18.04+ and CentOS 7+, while the Vagrant VM is Fedora 42. The actual provisioning script and Nginx hardening are Debian/Ubuntu-oriented (`apt-get`, `ufw`, `www-data`, `/etc/nginx/sites-available`, SSH service named `ssh`). The initial Ansible target should therefore be **Ubuntu 22.04/24.04 or another agreed Debian-family version**, unless the roles are deliberately ported and tested for Fedora/RHEL. Fedora 42 as currently declared is incompatible with the bootstrap script and several assumptions.
- **Virtual Machine Technology**: Vagrant with the **libvirt** provider; a private network and host port forwarding are configured.
- **Cloud Platform**: Not specified. No cloud provider configuration or metadata integration was found.

## Migration Approach

Build a version-controlled Ansible project with a top-level playbook and roles such as `nginx_multisite`, `cache`, and `fastapi_tutorial`. Put environment values in inventory/group variables, use role defaults for safe non-secret settings, use handlers for daemon reload/restart, and add CI checks (`ansible-lint`, YAML lint, `--check`, template syntax validation, and an ephemeral VM integration test). Preserve the Chef run-list ordering initially, then split application and infrastructure inventory groups if the components are later placed on separate hosts.

### Key Dependencies to Address

- **Chef Infra Client >=16 / Chef Solo, Berkshelf, and Policyfile**: Retire Chef bootstrap and dependency resolution. Use an Ansible project with explicit `collections/requirements.yml`, `ansible-galaxy collection install`, inventories, and CI-pinned execution environments.
- **Nginx Supermarket cookbook 12.3.1**: The local recipe installs/configures Nginx directly rather than visibly including this dependency. Use `ansible.builtin.apt`/`dnf`, templates, `ansible.builtin.file`, and handlers; do not introduce a third-party role without a security and compatibility review.
- **Memcached Supermarket cookbook 6.1.0**: Replace with package/service tasks (`memcached`) and explicit configuration only if required by the application.
- **Redisio Supermarket cookbook 7.2.4**: Replace with OS packages and a managed Redis configuration/service, or a vetted collection if an OS-native package cannot meet the required Redis version. Explicitly model port, bind/interface, authentication, persistence, and service account rather than retaining the Chef cookbook’s opaque defaults.
- **SSL Certificate Supermarket cookbook 2.1.0**: Listed by Policyfile but not used by the reviewed local recipes, which generate certificates via OpenSSL. Replace development certificates with Ansible `community.crypto` resources only for non-production, or integrate the organization’s CA/ACME process for production.
- **SELinux Supermarket cookbook 6.2.4**: Present transitively in the lockfile. It is not directly used by local recipes. Determine whether a RHEL-family target is truly required; if so, add SELinux ports, labels, and firewall tasks explicitly rather than assuming UFW behavior.
- **Python/FastAPI application requirements**: The cookbook installs from the cloned repository’s `requirements.txt`, which is outside this repository and unreviewed. Pin the application Git commit/tag and Python dependency hashes/versions before production migration. Use `ansible.builtin.pip` with a virtual environment and, where appropriate, `become_user` rather than raw shell commands.
- **PostgreSQL**: Replace raw `psql` commands with `community.postgresql.postgresql_user`, `community.postgresql.postgresql_db`, and privilege tasks. Pin/install the matching `community.postgresql` collection and ensure the required PostgreSQL Python driver is installed on managed hosts.

### Security Considerations

- **Hardcoded Redis password**: `cache` embeds `redis_secure_password_123` in its default recipe. Move it to Ansible Vault or an approved external secrets manager, rotate it during migration, set restrictive Redis configuration permissions, and ensure Redis is bound/firewalled to required clients only.
- **Hardcoded PostgreSQL/application password**: `fastapi-tutorial` embeds `fastapi_password` in database commands and writes it into `/opt/fastapi-tutorial/.env` with mode `0644`. Store the database credential in Vault/external secrets, rotate it, render the environment file as a dedicated unprivileged service user with mode `0600`, and avoid exposing the value in task output (`no_log: true`).
- **TLS private keys and certificates**: `nginx-multisite` creates self-signed 2048-bit RSA private keys in `/etc/ssl/private` (directory mode `0710`, files mode `0640`, group `ssl-cert`). Self-signed certificates are suitable only for development and currently cause client warnings. Define production certificate issuance/renewal, private-key ownership, and least-privilege Nginx access; do not commit key material.
- **SSH lockout risk**: The Nginx cookbook disables root SSH login and password authentication by direct `sed` edits to `sshd_config`. Migrate using a validated `sshd_config.d` drop-in when supported, require a tested key-based administrative account and console recovery path, validate with `sshd -t`, and restart only after validation.
- **Firewall and host hardening**: UFW defaults to deny and opens SSH/HTTP/HTTPS; Fail2ban and sysctl hardening are enabled. Implement idempotently using `community.general.ufw` on Ubuntu, or the appropriate RHEL firewall module if that platform is selected. Confirm monitoring, management, DNS, package-repository, and application egress requirements before enforcing default deny.
- **Web security controls**: Preserve Nginx TLS protocol/cipher policy, HSTS, frame/content-type/referrer/CSP headers, hidden-file restrictions, and rate-limit zones after a compatibility review. The configured CSP permits `'unsafe-inline'`; security owners should determine whether it can be removed. The very small client/header buffers and 1 KiB maximum request body may be intentional hardening but can break legitimate uploads/API traffic.
- **Privilege model**: The FastAPI systemd service runs as `root`, and the Git checkout is root-owned. Create a non-login application account, grant only needed filesystem/database access, and run Uvicorn with that account.
- **Bootstrap supply-chain exposure**: `vagrant-provision.sh` pipes the Chef installer fetched by curl directly to Bash and installs gems dynamically. Replace with vetted, pinned Ansible execution images/packages and controlled artifact sources.

### Technical Challenges

- **OS mismatch and package/service assumptions**: Fedora 42 is declared in Vagrant, but `apt-get`, UFW, `www-data`, Debian Nginx site directories, and `ssh` service naming are used. Decide the canonical OS before coding. Maintain separate Debian/RHEL variable/task paths only if multi-platform support is a stated requirement.
- **Conflicting site document roots**: Cookbook attributes use `/opt/server/<site>`, whereas `solo.json` overrides sites to `/var/www/<site>`. Establish one environment-variable schema and acceptance-test the rendered sites/content paths.
- **Imperative/non-idempotent source behavior**: The Redis recipe modifies configuration using Ruby regexes after an external cookbook run; FastAPI database provisioning relies on shell SQL with `|| true`; SSH changes use `sed`. Replace these with declarative templates/modules, explicit desired state, validation, and handlers. This is essential for reliable repeated Ansible runs.
- **Application reproducibility and service readiness**: The app follows the moving `main` branch and executes pip installation on every Chef convergence. Pin release artifacts, decide package index/proxy policy, and add a systemd health/readiness and rollback approach. Confirm whether FastAPI needs Nginx proxying: reviewed Nginx virtual hosts serve static content only and do not proxy port 8000.
- **Database/caching topology ambiguity**: PostgreSQL and Redis are provisioned locally, but no reviewed source defines network binding, persistence/backup, retention, replication, or production sizing. Treat the current design as a development/single-node baseline until architecture owners confirm production topology.
- **Template validation and reload safety**: Nginx configuration is spread across base, security, and site templates. Use `nginx -t` before a handler reload and test all generated virtual hosts. Ensure the required package creates `sites-available`/`sites-enabled`, or create these directories explicitly.
- **Team coordination**: Platform engineers should own OS, service, firewall, and systemd roles; application/DB engineers should own FastAPI release, PostgreSQL schema/access, and health checks; security should approve SSH, certificate, CSP/TLS, secret, and hardening policies. Agree variable contracts and test acceptance criteria before parallel role implementation.

### Migration Order

1. **Foundation and decision gate**: Confirm the target OS and supported versions; establish inventory, Vault/external secret integration, Ansible collections, CI, and a libvirt/Vagrant or Molecule test target. Document canonical site variables and administrative SSH access before applying hardening.
2. **nginx-multisite**: Migrate Nginx/static-site and templating logic first in a test VM, then add TLS, security headers, Fail2ban, firewall, sysctl, and SSH hardening with explicit lockout tests. This provides the externally visible platform baseline and validates the operating-system choice.
3. **cache**: Implement Memcached and Redis declaratively after secrets management is available. Replace the Redis workaround with a reviewed complete configuration and validate authentication/connectivity from the application host.
4. **fastapi-tutorial**: Pin and deploy the application artifact, create a non-root service account, provision PostgreSQL via collection modules, inject Vault-managed credentials, and validate the systemd service/application health. Complete integration testing with the caching and frontend layers.
5. **Cutover and retirement**: Run Chef-versus-Ansible configuration comparisons in staging, capture rollback steps, deploy incrementally, monitor logs/services/firewall behavior, then retire Chef Solo, Berkshelf vendoring, and the insecure bootstrap script.

### Assumptions

- The three local cookbook directories are the complete in-scope deployable Chef modules; no Puppet, Salt, PowerShell, or BladeLogic module indicators appear in the supplied tree.
- The Policyfile run list reflects the intended all-in-one node deployment order, though production host grouping is not defined.
- Ubuntu/Debian is treated as the likely initial target because the provisioning implementation is Debian-specific; Fedora 42 in Vagrant is a contradictory development declaration, not sufficient evidence of Fedora support.
- The Vagrant/libvirt VM is a development/test environment, not proof of a production virtualization standard.
- `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local` are placeholder/internal DNS names unless infrastructure owners confirm otherwise.
- Self-signed certificates are intended for development, based on the provisioning-script warning; no production CA, ACME account, or certificate lifecycle is defined.
- The application repository, its dependency manifest, database migrations, FastAPI configuration expectations, and health endpoint were not included here. Their compatibility and release pinning must be verified before migration.
- The reviewed Nginx sites are static and do not visibly reverse-proxy to FastAPI; any desired frontend-to-API routing is outside the demonstrated Chef configuration and requires an explicit design decision.
- No cloud provider, DNS automation, load balancer, backup/restore strategy, monitoring, centralized logging, CI/CD platform, or secret manager is specified.
- The lockfile includes `ssl_certificate` and transitive `selinux` despite no direct use in reviewed local recipes. Their operational necessity must be validated rather than assumed during Ansible implementation.
