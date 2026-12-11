# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/Policyfile estate comprising three local Chef cookbooks, provisioned in a Vagrant development VM. It configures an SSL-enabled Nginx multi-site front end with host hardening, Redis and Memcached caching, and a FastAPI tutorial application backed by a locally installed PostgreSQL service. The migration is moderate in complexity: most resources map directly to idempotent Ansible modules, but the OS assumptions are inconsistent, credentials are embedded in source, TLS is development-grade, and application/database provisioning must be made repeatable. A practical delivery estimate is **2–3 engineer-weeks** including role implementation, CI linting, and Vagrant-based functional/security validation; allow additional time if production certificates, OS standardization, or application ownership changes are required.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **cache**:
  - Description: Installs and enables Memcached plus Redis, configures Redis on port 6379 with password authentication, creates the Redis log directory, and applies a post-convergence workaround that removes several replication-related Redis configuration lines.
  - Path: `cookbooks/cache`
  - Technology: Chef
  - Key Features: Memcached recipe inclusion; Redis server configuration and enablement; Redis log directory; imperative Redis configuration cleanup.

- **fastapi-tutorial**:
  - Description: Deploys the `dibanez/fastapi_tutorial` Git application, creates a Python virtual environment, installs Python dependencies, installs and starts PostgreSQL, creates a local application database/user, and runs Uvicorn under a systemd service.
  - Path: `cookbooks/fastapi-tutorial`
  - Technology: Chef
  - Key Features: Python 3 and PostgreSQL package installation; Git checkout at `main`; virtualenv and requirements installation; local PostgreSQL database provisioning; `.env` creation; root-run systemd service on TCP 8000.

- **nginx-multisite**:
  - Description: Configures Nginx to serve three SSL-enabled static sites (`test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`), with self-signed certificates, Nginx hardening templates, Fail2ban/UFW/sysctl security settings, and SSH root/password-login restrictions.
  - Path: `cookbooks/nginx-multisite`
  - Technology: Chef
  - Key Features: Nginx configuration and virtual-host templates; per-site document roots and packaged HTML; self-signed RSA certificates; Fail2ban; UFW default-deny firewall with SSH/HTTP/HTTPS allowances; SSH daemon hardening; security sysctl settings.

**CRITICAL PATH VERIFICATION:** All module paths above are present in the supplied repository tree. No external cookbook has been represented as a local module.

### Infrastructure Files

- `Berksfile`: Berkshelf dependency source and local cookbook paths. It declares Supermarket dependencies for `nginx`, `memcached`, and `redisio`; its `ssl_certificate` declaration is commented out, creating a difference from the Policyfile.
- `Policyfile.rb`: Chef policy named `nginx-multisite-policy`; declares the intended run list in this order: Nginx/security, cache, then FastAPI. It pins the external cookbook dependency constraints.
- `Policyfile.lock.json`: Resolved dependency lock. It records `memcached` 6.1.0, `nginx` 12.3.1, `redisio` 7.2.4, `ssl_certificate` 2.1.0, and the transitive `selinux` 6.2.4. Preserve functional behavior rather than carrying Chef cookbook dependencies into Ansible.
- `solo.json`: Chef Solo run list and deployment attributes. Overrides the cookbook’s default Nginx document roots with `/var/www/...`; defines certificate/key paths and enables the security settings.
- `solo.rb`: Chef Solo cache, cookbook path, and console logging configuration. It has no direct Ansible runtime equivalent; replace with an Ansible inventory, `ansible.cfg`, and role collection paths as needed.
- `Vagrantfile`: Development topology: `generic/fedora42`, hostname `chef-nginx`, libvirt provider with 2 vCPU/2 GB RAM, private address `192.168.121.10`, and forwarded ports 8080/8443. It syncs this repository into the guest and invokes the shell provisioner.
- `vagrant-provision.sh`: Bootstrap script that uses APT, installs Chef from Omnitruck and Berkshelf, vendors cookbooks, and executes Chef Solo. Replace with an Ansible controller/bootstrap workflow or Vagrant Ansible provisioner. Its APT usage conflicts with the Fedora Vagrant box.
- `cookbooks/nginx-multisite/attributes/default.rb`: Default site, TLS-path, and security settings. Convert to role defaults; resolve precedence against `solo.json` group/host variables.
- `cookbooks/nginx-multisite/templates/default/`: Nginx, site, security, Fail2ban, and sysctl ERB templates that must be translated to Jinja2 and rendered with equivalent variables.
- `cookbooks/nginx-multisite/files/default/`: Static per-site `index.html` content. Copy through the Nginx role or manage as application/site assets.
- `cookbooks/nginx-multisite/resources/lineinfile.rb`: Custom Chef resource present in the cookbook tree. It is not invoked by the reviewed entrypoint recipe; assess it before removing it, with Ansible `ansible.builtin.lineinfile` as the likely equivalent if it is later found to be used.

### Target Details

- **Operating System**: The declared cookbook support is Ubuntu 18.04+ and CentOS 7+. The provisioning script and web/security implementation specifically rely on Debian/Ubuntu conventions: `apt-get`, UFW, `www-data`, `/etc/nginx/sites-available`, `/etc/nginx/sites-enabled`, and an `ssh` service name. Conversely, the Vagrant box is Fedora 42 and the resolved Chef dependencies include SELinux support. This target must be standardized before migration. For initial parity testing, use an Ubuntu image compatible with the existing paths; create a separately tested RHEL/Fedora implementation if required.
- **Virtual Machine Technology**: Vagrant using the libvirt provider; no production VM platform is specified.
- **Cloud Platform**: Not specified. No cloud SDK, metadata endpoint, or provider-specific resource appears in the reviewed configuration.

## Migration Approach

Implement an Ansible repository with composable roles—`baseline_security`, `nginx_multisite`, `cache`, `postgresql`, and `fastapi_tutorial`—and a top-level playbook that preserves the Policyfile order where material. Put environment-specific sites, certificate strategy, database settings, and package/service mappings into inventory `group_vars`/`host_vars`. Use handlers for Nginx, SSH, Fail2ban, sysctl, and systemd reloads. Establish Molecule or Vagrant/libvirt tests plus `ansible-lint` and syntax checks before cutover. Assign clear ownership: platform/security owns baseline and TLS decisions; web/application owners validate Nginx/FastAPI behavior; data owners validate PostgreSQL and cache behavior; release engineering owns CI, inventory, and rollback documentation.

### Key Dependencies to Address

- **Chef Infra Client / Chef Solo (>= 16.0)**: Retire after Ansible roles and inventories replace `solo.rb`, `solo.json`, Berkshelf vendoring, and Chef convergence.
- **Berkshelf and Chef Supermarket**: Do not reproduce cookbook fetching. Vendor or declare tested Ansible collections only where needed, and lock collection versions in `collections/requirements.yml`.
- **memcached Chef cookbook (~> 6.0; locked 6.1.0)**: Replace with OS package installation, service enablement, and explicit Memcached configuration only after identifying any implicit cookbook defaults that production relies on.
- **redisio Chef cookbook (~> 7.2.4; locked 7.2.4)**: Replace with package/service tasks and a managed Redis configuration using `ansible.builtin.template` or `community.general.redis` only where appropriate. Implement authentication and configuration validation explicitly rather than retaining the Chef Ruby cleanup hack.
- **nginx Chef cookbook (~> 12.0; locked 12.3.1)**: The local cookbook installs Nginx directly rather than visibly including this dependency. Replace with `ansible.builtin.package`, Jinja2 templates, `file`/`copy`, and Nginx configuration testing (`nginx -t`) before reload.
- **ssl_certificate cookbook (~> 2.1; locked 2.1.0)**: Policyfile resolves it although the local recipe generates certificates with OpenSSL and Berksfile comments it out. Confirm whether it is required; use an approved CA/ACME workflow or Ansible crypto modules for non-production certificates.
- **PostgreSQL, Python, pip, Git, OpenSSL, Fail2ban, UFW**: Map to distribution-specific package variables and Ansible package/service modules. Use `community.postgresql` modules for database role/database/grants, executed with the PostgreSQL administrative account.
- **External FastAPI Git repository (`https://github.com/dibanez/fastapi_tutorial.git`, branch `main`)**: Pin to an immutable commit/tag, validate dependency supply-chain controls, and use `ansible.builtin.git` plus a virtualenv-aware pip task.

### Security Considerations

- **Hardcoded Redis credential**: `cache` embeds `redis_secure_password_123` in the Chef recipe. Move this value to Ansible Vault or an external secret manager, rotate it during migration, set restrictive Redis configuration permissions, and ensure application consumers receive the rotated secret securely.
- **Hardcoded PostgreSQL/FastAPI credential**: `fastapi-tutorial` embeds `fastapi_password` in SQL commands and writes it in `DATABASE_URL` to `/opt/fastapi-tutorial/.env` with mode `0644`. Store the database password in Vault/external secrets, rotate it, use `no_log: true` for database tasks, and restrict the environment file to the runtime service account (normally `0600`).
- **TLS certificates and keys**: `nginx-multisite` creates self-signed 2048-bit RSA certificates for one year with `-nodes`; private keys are placed under `/etc/ssl/private`, mode `0640`, group `ssl-cert`. Retain secure permissions but replace development self-signed issuance with organizational PKI or ACME for production, protect key material in the secret system, and verify certificate renewal/reload automation.
- **SSH hardening**: The source disables root login and password authentication by in-place `sed` operations. Use a managed drop-in file and validate `sshd -t` before handler-driven restart. Preserve a tested key-based break-glass/console access path to avoid lockout.
- **Firewall and intrusion prevention**: The source sets UFW default deny and permits SSH/HTTP/HTTPS, and enables Fail2ban. Make rules inventory-driven, confirm management network access before enforcement, and use `community.general.ufw` only on Ubuntu; implement firewalld equivalents for RHEL/Fedora.
- **Privilege minimization**: FastAPI runs as `root`, and its application directory is root-owned. Create a dedicated non-login service user, restrict writable paths, and run systemd with hardening controls after application compatibility testing.
- **Supply chain and bootstrap**: The existing script pipes a remote Chef installer into Bash and installs a Git branch plus unpinned Python requirements. Remove Chef bootstrap from the target path; pin and verify application revision and Python package hashes/versions where the application supports it.
- **Secrets inventory by module**: `cache` has a visible Redis password; `fastapi-tutorial` has a PostgreSQL password and database URL in a world-readable file; `nginx-multisite` generates private TLS keys but does not contain a pre-existing certificate secret. No Chef Vault, encrypted data bags, or environment-variable secret integration was found in the reviewed files.

### Technical Challenges

- **Conflicting OS model**: Fedora 42 Vagrant configuration conflicts with Ubuntu-specific APT, UFW, Nginx layout, ownership, and service names. Decide the supported OS matrix first; parameterize package names, service names, users, firewall backend, and Nginx vhost layout rather than assuming parity.
- **Configuration precedence mismatch**: Cookbook defaults place site roots under `/opt/server`, while `solo.json` overrides them to `/var/www`. Capture the effective Chef Solo attributes as Ansible inventory variables and test each vhost’s served content.
- **Imperative/non-idempotent source patterns**: `|| true` SQL creation masks real failures, Ruby edits delete Redis lines without semantic validation, and `sed` mutates the main SSH config. Replace them with declarative database, configuration, and `lineinfile`/template tasks with explicit `changed_when`, validation, and failure behavior.
- **Database/application lifecycle**: The recipe assumes package defaults, local PostgreSQL authentication, and an application layout from an unpinned Git `main` branch. Define PostgreSQL version, authentication policy, schema/migration procedure, backup/recovery ownership, and deployment revision before production migration.
- **Nginx integration gap**: The FastAPI service listens on port 8000, but the reviewed Nginx entrypoint describes static sites and does not visibly configure a reverse proxy. Confirm intended application exposure and add an upstream/proxy configuration only if required by the actual service design.
- **Dependency manifest inconsistency**: `nginx` is declared externally but local code directly manages Nginx; `ssl_certificate` is active in the Policyfile/lock but commented in Berksfile; metadata for `nginx-multisite` does not declare its apparent external dependencies. Treat the Policyfile lock as deployment evidence and validate the actual converged host before removing any implicit behavior.

### Migration Order

1. **baseline_security / target-platform decision** (high priority): Agree on Ubuntu versus RHEL/Fedora, build inventory and CI, implement package/service abstraction, then validate firewall, SSH, sysctl, and Fail2ban with a safe console-access rollback plan.
2. **nginx-multisite** (moderate complexity): Convert templates and static content, model the three site variables, manage Nginx handlers/config validation, and establish the production certificate approach before exposing HTTPS.
3. **cache** (moderate complexity): Implement Memcached and Redis roles after choosing supported versions; migrate and rotate Redis credentials; replace the post-convergence Ruby workaround with a known-good tested Redis template.
4. **PostgreSQL and fastapi-tutorial** (highest complexity): Build the database role and secret flow first, then deploy the pinned Python application under a non-root systemd account. Validate database connectivity, service restart behavior, application migrations, and any Nginx proxy requirement.
5. **Integrated cutover and decommissioning**: Run the full playbook against a staging Vagrant/libvirt VM, compare service/network/configuration outcomes to Chef, conduct security review, document rollback, then retire Chef Solo/Berkshelf artifacts after acceptance.

### Assumptions

- This plan treats `cookbooks/cache`, `cookbooks/fastapi-tutorial`, and `cookbooks/nginx-multisite` as the complete set of local Chef cookbooks because they are the only cookbook directories supplied with `metadata.rb` and `recipes/default.rb`.
- No Puppet, Salt, PowerShell/DSC, or existing Ansible implementation is present in the supplied tree.
- The existing configuration is intended primarily for a development/tutorial environment: it uses self-signed certificates, sample-style credentials, local-only PostgreSQL, and Vagrant.
- The final production OS, PostgreSQL/Redis/Memcached versions, application ownership model, and cloud/VM destination are not specified and require architecture decisions.
- The `generic/fedora42` Vagrant box may be erroneous or the provisioning script may be stale, because it invokes APT and configures Ubuntu-oriented services and paths.
- The external FastAPI repository’s dependency file and application-specific database migration mechanism were not reviewed; their precise runtime and migration requirements must be validated during implementation.
- The provided files do not establish DNS, certificate authority integration, backup/restore, monitoring, logging aggregation, PostgreSQL network exposure, or CI/CD deployment requirements; these remain scope decisions.
- The actual behavior of the custom `lineinfile` Chef resource and the full contents of the templates were not assessed because they are not invoked by the reviewed default entrypoint or are implementation detail; preserve and test any behavior that is confirmed to be active.
