# MIGRATION FROM CHEF TO ANSIBLE

The repository is a small Chef Solo/Policyfile deployment with three local cookbooks: an Nginx multi-site/security stack, caching services, and a FastAPI/PostgreSQL application. The migration is modest in module count but high in security and integration sensitivity because it provisions TLS, firewall/SSH hardening, Redis authentication, PostgreSQL credentials, an application service, and several system services. A realistic first implementation is approximately 2–4 engineer-weeks, including validation on the target operating system; production hardening, certificate integration, and application ownership decisions may extend this to 4–6 weeks.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx web hosting for three SSL-enabled virtual hosts (`test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`), with static site content, security headers, HTTP-to-HTTPS redirects, TLS configuration, fail2ban, UFW, SSH hardening, and kernel network hardening.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx configuration and service management; per-site templates and symlinks; self-signed RSA certificates; TLS 1.2/1.3; rate limiting and security headers; fail2ban; UFW default deny; SSH root/password-login restrictions; sysctl hardening.

- **cache**:
    - Description: Caching service setup that includes the external Memcached cookbook and Redis via `redisio`, including a Redis server on port 6379 with password authentication and a log directory.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Memcached inclusion; Redis server configuration; Redis password; Redis service enablement; post-generation configuration cleanup through a Ruby block.

- **fastapi-tutorial**:
    - Description: Installs and runs the FastAPI tutorial application from GitHub, creates a Python virtual environment, installs its requirements, provisions local PostgreSQL, and creates a systemd service listening on all interfaces at port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Python 3/pip/venv; Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`; PostgreSQL database and user; `.env` generation; systemd service; automatic restart.

**CRITICAL PATH VERIFICATION:**
Only the three cookbook paths above are included because their directories and primary `recipes/default.rb` files were present in the repository tree. The `nginx-multisite` sub-recipes are implementation components of that cookbook, not separate cookbooks.

### Infrastructure Files

- `Berksfile`: Chef Supermarket source, local cookbook paths, and external cookbook constraints for Nginx, Memcached, Redis, and a commented SSL cookbook.
- `Policyfile.rb`: Chef policy run list and dependency declarations. The run list is `nginx-multisite::default`, `cache::default`, and `fastapi-tutorial::default`.
- `Policyfile.lock.json`: Resolved dependency and version lock. It records Nginx 12.3.1, Memcached 6.1.0, Redisio 7.2.4, Selinux 6.2.4, and SSL certificate 2.1.0, alongside the three local cookbooks.
- `Vagrantfile`: Local test environment using `generic/fedora42` under libvirt, 2 GB RAM, 2 CPUs, private IP `192.168.121.10`, and forwarded ports 8080/8443. It rsyncs the repository to `/chef-repo` and invokes `vagrant-provision.sh`.
- `vagrant-provision.sh`: Installs dependencies using `apt-get`, installs Chef and Berkshelf from remote sources, vendors cookbooks, and runs Chef Solo. It contains a platform mismatch with the Fedora Vagrant box and downloads/install scripts without an explicit checksum or version pin.
- `solo.rb`: Chef Solo cache, cookbook paths, and logging configuration.
- `solo.json`: Chef Solo run list plus Nginx sites, certificate directories, and security settings. It conflicts with some cookbook defaults (for example, document roots).
- `project-plan.md`: Describes the X2Ansible tool and its intended analysis, migration, and validation workflow; it is planning context rather than runtime configuration.
- `cookbooks/nginx-multisite/files/default/`: Static `index.html` content for the three sites (`ci`, `status`, and `test`).
- `cookbooks/nginx-multisite/templates/default/`: Nginx, virtual-host, fail2ban, and sysctl templates to port to Jinja2.

### Target Details

- **Operating System**: The cookbook metadata supports Ubuntu >=18.04 and CentOS >=7. The actual test box is Fedora 42, while `vagrant-provision.sh` uses Debian/Ubuntu-specific `apt-get`, package names, and `/var/log/auth.log`. Treat the target OS as unresolved. The first Ansible implementation should explicitly choose a supported OS, preferably current Ubuntu or a RHEL-compatible distribution, and use OS-family variables rather than assuming Debian paths. If no decision is available, use the requested default of Red Hat Enterprise Linux 9 and validate package/service names.
- **Virtual Machine Technology**: libvirt via Vagrant is explicitly specified for local testing. The production virtualization platform is not specified.
- **Cloud Platform**: Not specified; no cloud provider integration is present.

## Migration Approach

Create an Ansible collection or repository with a top-level site playbook and three roles: `nginx_multisite`, `cache`, and `fastapi_tutorial`. Use inventories and group variables for host/site data, handlers for service reloads/restarts, Jinja2 templates for the existing ERB templates, `ansible.builtin.package`/`service`/`template`/`file`/`systemd` modules, and `community.general.ufw` only where Ubuntu is selected. Keep application, cache, and web/security roles independently runnable, while the site playbook preserves the existing order and service dependencies.

### Key Dependencies to Address

- **nginx 12.3.1 Chef cookbook**: Replace with an Ansible Nginx role or directly managed package, configuration templates, virtual-host files, symlinks, validation via `nginx -t`, and a reload handler. Preserve the three site definitions as variables.
- **memcached 6.1.0 Chef cookbook**: Replace with distribution packages and an Ansible service task; decide bind address, memory, and authentication policy explicitly because the current cookbook only includes the dependency.
- **redisio 7.2.4 Chef cookbook**: Replace with distribution Redis packages or a vetted Ansible Redis role. Reproduce port 6379, service enablement, logging, and configuration, but move the password to Ansible Vault and avoid post-hoc text mutation where possible.
- **selinux 6.2.4 dependency**: Determine whether SELinux is enforcing on the chosen target. Add explicit SELinux package/state/context tasks or document a supported policy; do not silently disable it.
- **ssl_certificate 2.1.0**: It is locked by the Policyfile but not used by the reviewed local recipes. Replace it only if the intended production certificate workflow requires it. For production, use an enterprise certificate/ACME process rather than the current self-signed generation.
- **Python and application requirements**: The Git repository's `requirements.txt` is fetched at deployment time. Pin the application revision and preferably lock/hash Python dependencies; use `ansible.builtin.pip` inside the virtual environment.
- **PostgreSQL**: Use the appropriate Ansible PostgreSQL modules/role, create the database and login idempotently, and define local authentication and password policy. Do not retain shell commands with `|| true`.
- **systemd**: Replace inline service-file creation and manual daemon reload with a managed systemd unit template and a handler, running the application as a dedicated non-root account.
- **Chef execution stack**: Chef Solo, Berkshelf, Policyfile resolution, and the Chef license bootstrap are removed from runtime. Replace cookbook lock validation with `ansible-galaxy` dependency locking and CI checks.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Generate/rotate it and store it in Ansible Vault or an external secret manager; restrict Redis binding and verify it is not exposed beyond trusted hosts.
- **Hardcoded PostgreSQL credential**: `cookbooks/fastapi-tutorial/recipes/default.rb` embeds `fastapi_password` in SQL and the generated `.env`, with mode `0644`. Replace it with a vaulted variable, use a narrowly permissioned environment file (for example mode `0600`), and avoid exposing secrets in task output.
- **TLS private keys and certificates**: The Nginx role creates self-signed certificates under `/etc/ssl/certs` and `/etc/ssl/private`, with private-key mode 0640 and group `ssl-cert`. This is acceptable only for development. Production migration must define certificate issuance, renewal, ownership, SANs, backup, and secret distribution. Verify that certificates exist before enabling Nginx.
- **Nginx security controls**: Preserve TLS 1.2/1.3, security headers, HSTS, rate limiting, request-size/timeouts, hidden-file blocking, and per-site logging, but test compatibility—especially the 1 KB body/header limits and CSP containing `unsafe-inline`.
- **Firewall and SSH hardening**: The source enables UFW default deny and permits SSH/HTTP/HTTPS, disables root login, and disables password authentication. Implement these with idempotent Ansible modules and a carefully staged rescue/console access plan to avoid locking out operators. Ensure RHEL targets use firewalld rather than UFW unless UFW is intentionally installed.
- **fail2ban**: Preserve SSH and Nginx jails, but make log paths OS-specific (`/var/log/auth.log` versus RHEL secure/auth logs), validate filters, and ensure the firewall backend works with the selected OS.
- **Kernel hardening**: Port the sysctl template through `ansible.posix.sysctl`, review the intentional disabling of IPv6 and ICMP responses with network/security owners, and test container, monitoring, and dual-stack implications.
- **Application privilege**: The current systemd unit runs Uvicorn as `root` and binds `0.0.0.0:8000`. Use a dedicated service account, bind locally behind Nginx where appropriate, and explicitly firewall or proxy port 8000.
- **Supply-chain exposure**: The provisioning script installs Chef via `curl | bash`, clones an unpinned `main` branch, and installs dependencies from a live requirements file. Pin versions/commits, verify artifacts, and add CI/SCA scanning during migration.
- **Credential patterns by module**: `cache` has a visible Redis password; `fastapi-tutorial` has PostgreSQL credentials in SQL and `.env`; `nginx-multisite` has certificate/private-key paths and generates self-signed keys but no visible external secret store. No encrypted data bags or Chef Vault usage were found in the reviewed files.

### Technical Challenges

- **OS inconsistency**: Fedora 42 is the Vagrant box, but the bootstrap uses `apt-get`, Debian service/log conventions, and Ubuntu-oriented UFW assumptions. Resolve the supported OS before implementation and test both package and security behavior.
- **Chef attribute precedence and drift**: `solo.json` overrides site document roots to `/var/www/...`, while `attributes/default.rb` defaults to `/opt/server/...`; static files are sourced by hostname prefix. Establish one canonical Ansible variable model and verify intended content paths.
- **TLS migration semantics**: The source generates self-signed certificates only when files are absent, while the Nginx templates require them for all three sites. Build certificate readiness checks and a production certificate lifecycle rather than mechanically translating shell commands.
- **Non-idempotent source operations**: PostgreSQL creation relies on shell commands and `|| true`; Redis edits generated config with a Ruby block; application dependency installation runs on every Chef convergence. Replace with idempotent Ansible modules and explicit change handlers.
- **Incomplete application lifecycle**: The source does not run migrations, define a dedicated user, pin the Git revision, or expose a health check. Confirm the FastAPI deployment contract with application owners before declaring equivalence.
- **Dependency and service coupling**: Nginx, Redis, PostgreSQL, fail2ban, UFW, and the application all converge in one run list. Separate roles but define ordering and smoke tests for service availability, TLS, database connectivity, and port exposure.
- **Unverified external behavior**: The actual Nginx cookbook behavior and the fetched FastAPI repository are external. Capture current-state outputs from a working Chef VM before migration and use them as acceptance fixtures.

### Migration Order

1. **Foundation and test harness**: Decide Ubuntu versus RHEL-compatible production OS, repair/replace the Vagrant test bootstrap, create inventory/group variables, and capture current package, service, port, file, and rendered-configuration baselines.
2. **cache**: Migrate Memcached and Redis with vaulted credentials and idempotent service/configuration tasks. Validate local connectivity, authentication, persistence/logging expectations, and network binding.
3. **fastapi-tutorial**: Migrate packages, PostgreSQL, application checkout/venv, secret file, and systemd unit. Use a dedicated account and test database connectivity and application health.
4. **nginx-multisite**: Migrate Nginx templates, static content, sites, TLS, security headers, fail2ban, firewall, SSH, and sysctl hardening. This is the highest-risk role because it can cause lockout or traffic outage.
5. **Integrated cutover and hardening**: Run the complete playbook in an isolated VM, compare rendered files and service behavior with Chef, execute security scans, validate rollback, then perform staged production rollout with monitoring.

Estimated delivery for the three roles is 2–4 engineer-weeks for a competent team, or 4–6 weeks including production certificate integration, OS remediation, security review, test automation, documentation, and staged rollout. Assign separate owners for platform/security, web edge, caching, and application/database concerns, with one integration owner maintaining the inventory and acceptance checklist.

### Assumptions

- The repository is Chef-based; no Puppet, Salt, or PowerShell modules are present in the supplied tree.
- The three local cookbook directories are the complete migration module inventory.
- `Policyfile.lock.json` is authoritative for resolved external versions, although `Berksfile` and `Policyfile.rb` differ in that the Policyfile includes `ssl_certificate` while Berksfile comments it out.
- `solo.json` is intended to override cookbook defaults, but the document-root discrepancy must be confirmed.
- The target production OS and deployment platform are not specified; Fedora 42/libvirt is only a local test configuration and currently conflicts with the provisioning script.
- The three DNS names and certificate naming convention are intentional and will be supplied through Ansible inventory or group variables.
- Self-signed certificates are for development only; production certificate ownership and issuance are to be decided.
- The FastAPI GitHub repository is trusted, its `main` branch is currently intended, and its application contract can be changed to support a non-root service account.
- PostgreSQL is local to the application host unless architecture owners specify an external database.
- Memcached and Redis are intended to run on the same host and their network exposure requirements are not yet defined.
- The desired behavior of the Redis configuration cleanup hack must be confirmed before replacing it with explicit supported settings.
- The firewall/SSH hardening is desired in production and operators have console or out-of-band recovery access.
- Existing data, certificates, Redis persistence, PostgreSQL data, and rollback requirements have not been documented; migration planning must include backup and cutover decisions.
- No encrypted data bags, Chef Vault, external secret manager, CI pipeline, monitoring integration, or production inventory was visible in the reviewed files.
