# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/Policyfile environment comprising three local cookbooks, with Supermarket dependencies for Nginx, Memcached, Redis, SELinux, and certificate handling. It provisions a development-oriented, multi-site Nginx host, local caching services, and a FastAPI application backed by a local PostgreSQL instance. The source is operationally compact but has moderate migration risk because it mixes Ubuntu-oriented implementation details, a Fedora 42 Vagrant base box, direct shell mutation, externally sourced application code, self-signed TLS, and plaintext credentials. A phased migration, test environment, and remediation of secrets and OS inconsistencies should take approximately **2–4 engineer-weeks**, including functional/security validation and team handover.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
  - Description: Configures an Nginx web host serving three SSL-enabled static virtual hosts: `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`. Its default recipe orchestrates OS/network hardening, Nginx installation/configuration, self-signed certificate generation, site configuration, static content deployment, and removal of the default enabled site.
  - Path: `cookbooks/nginx-multisite`
  - Technology: Chef
  - Key Features: Nginx service management; `/etc/nginx` configuration and per-site templates; static site files; UFW default-deny policy with SSH/HTTP/HTTPS allowed; Fail2ban; SSH root/password-login restrictions; sysctl hardening template; one certificate/key pair per site under `/etc/ssl`.

- **cache**:
  - Description: Installs and enables Memcached and Redis caching services. It defines one Redis server on port 6379 with password authentication, creates the Redis log directory, and applies a post-convergence Ruby edit to remove several replication-related Redis configuration directives.
  - Path: `cookbooks/cache`
  - Technology: Chef
  - Key Features: Memcached include; Redis server configuration and enablement through `redisio`; Redis log-directory ownership; Redis authentication; imperative compatibility workaround modifying `/etc/redis/6379.conf`.

- **fastapi-tutorial**:
  - Description: Deploys a FastAPI tutorial application from a public Git repository, creates a Python virtual environment, installs application requirements, installs and initializes a local PostgreSQL database/user, writes application database environment configuration, and manages a systemd Uvicorn service on port 8000.
  - Path: `cookbooks/fastapi-tutorial`
  - Technology: Chef
  - Key Features: Python/Git/PostgreSQL package installation; Git checkout of `dibanez/fastapi_tutorial` at `main`; virtualenv and pip dependency installation; PostgreSQL database and role provisioning; `.env` generation; systemd unit enablement/startup.

**CRITICAL PATH VERIFICATION:** All cookbook paths above are present in the supplied repository tree. No Puppet modules, Salt states, PowerShell module manifests, or PowerShell DSC configurations were identified.

### Infrastructure Files

- `Berksfile`: Defines the Chef Supermarket source, local cookbooks, and external cookbook constraints. It omits the `ssl_certificate` dependency as a commented entry, unlike the Policyfile.
- `Policyfile.rb`: Primary Chef policy/run-list definition. Applies `nginx-multisite::default`, `cache::default`, and `fastapi-tutorial::default`; declares Nginx, SSL certificate, Memcached, and Redis cookbook dependencies.
- `Policyfile.lock.json`: Locks the resolved Chef dependency set: Memcached 6.1.0, Nginx 12.3.1, Redisio 7.2.4, SELinux 6.2.4, and SSL Certificate 2.1.0. Use it as the authoritative record of resolved Chef dependencies, while validating whether all are actually used by local recipes.
- `solo.rb`: Chef Solo cache, cookbook path, and logging configuration. Replace with Ansible project configuration, inventories, and playbook entrypoints.
- `solo.json`: Runtime attributes for the three virtual hosts, TLS file locations, and security settings. Convert into role defaults plus environment/group variables; do not preserve secrets in plaintext variables.
- `Vagrantfile`: Development VM definition using `generic/fedora42`, libvirt, a private IP, and HTTP/HTTPS port forwards. Retain or replace as an Ansible test target; reconcile its Fedora base image with the Ubuntu-specific provisioning implementation.
- `vagrant-provision.sh`: Bootstraps Chef via `apt-get`, Omnitruck, and Berkshelf, then runs Chef Solo. Replace with an Ansible bootstrap/test command. Its `apt-get` use conflicts with the Fedora 42 Vagrant box and is an immediate test-environment defect.
- `cookbooks/nginx-multisite/attributes/default.rb`: Default virtual-host, TLS-path, and hardening attributes. Translate to version-controlled Ansible role defaults, overridden only through reviewed inventory/group variables.
- `cookbooks/nginx-multisite/templates/`: Nginx, per-site, security, Fail2ban, and sysctl templates. Convert ERB templates to Jinja2 after comparing rendered Chef output with desired Ansible output.
- `cookbooks/nginx-multisite/files/default/`: Static index pages for the three virtual hosts. Copy through an Ansible role using `copy` or `template` as appropriate.
- `cookbooks/nginx-multisite/resources/lineinfile.rb`: A custom Chef resource exists but is not referenced by the reviewed primary recipes. Assess its actual use before deciding whether an Ansible `lineinfile` equivalent is required.

### Target Details

- **Operating System**: The effective configuration is primarily **Ubuntu/Debian-family**: it uses `apt-get`, UFW, `www-data`, `/etc/nginx/sites-available`, `/etc/nginx/sites-enabled`, and an `ssh` service name. Cookbook metadata also declares Ubuntu 18.04+ and CentOS 7+ support. However, the Vagrant box is `generic/fedora42`, which is inconsistent with the provisioning script and Debian-specific paths. Select and test a supported target explicitly; Ubuntu LTS is the closest source implementation.
- **Virtual Machine Technology**: Vagrant with the **libvirt** provider; the private network is `192.168.121.10`, with guest ports 80/443 forwarded to host 8080/8443.
- **Cloud Platform**: Not specified. No cloud-provider tooling, metadata endpoints, or cloud-specific configuration was identified.

## Migration Approach

Create an Ansible repository with a top-level site playbook and roles such as `nginx_multisite`, `cache`, and `fastapi_tutorial`. Put environment-specific site definitions in inventory/group variables; retain templates and static content inside the relevant roles. Use native Ansible modules and handlers rather than shell commands wherever possible, implement idempotence, and validate parity in a disposable Vagrant/libvirt VM before production use. Assign role owners, require peer review for security/database changes, and document the expected host OS and operational runbook.

### Key Dependencies to Address

- **Chef Infra Client / Chef Solo (>= 16.0)**: Retire Chef client, Solo configuration, Berkshelf, Policyfile execution, and cookbook vendoring. Replace with `ansible-core`, inventories, roles, collections, and an execution workflow (for example, CI plus Ansible Runner/AWX if required by operations).
- **nginx cookbook (locked 12.3.1; requested ~> 12.0)**: Replace with OS packages and Ansible `package`, `template`, `file`, and `service` modules. Preserve Nginx configuration validation (`nginx -t`) before handler reloads.
- **memcached cookbook (locked 6.1.0; requested ~> 6.0)**: Replace with installation/configuration using native package/service tasks. Confirm whether defaults suffice, since the reviewed local cookbook only includes the external recipe.
- **redisio cookbook (locked 7.2.4)**: Replace with Redis packages, a managed `redis.conf`, appropriate directory permissions, and `systemd` service tasks. Model required server settings explicitly rather than reproducing the Chef post-processing hack.
- **selinux cookbook (locked 6.2.4, transitive from Redisio)**: It is locked but no local recipe directly invokes it. Include SELinux configuration only when the selected OS requires it; for Ubuntu it is normally not applicable.
- **ssl_certificate cookbook (locked 2.1.0)**: The local Nginx cookbook generates certificates directly with OpenSSL and does not include this cookbook in reviewed recipes. Remove it unless a separately verified use requires it; use `community.crypto` modules for development certificates or an approved PKI/ACME integration for real environments.
- **PostgreSQL and Python application dependencies**: Use Ansible package modules plus `community.postgresql` for role/database/grants and `ansible.builtin.pip`/virtualenv support for Python dependencies. Pin the FastAPI Git revision to an immutable tag or commit rather than tracking `main`.
- **Fail2ban, UFW, OpenSSL, CA certificates**: Manage using packages and purpose-built Ansible modules/managed configuration. Validate package/service names on the selected distribution.

### Security Considerations

- **Plaintext Redis password in `cache`**: `redis_secure_password_123` is hardcoded in the Chef recipe. Store a newly generated Redis secret in Ansible Vault or an approved external secret manager; restrict Redis to localhost/private networks, protect the managed configuration, and rotate the exposed value.
- **Plaintext PostgreSQL/application password in `fastapi-tutorial`**: `fastapi_password` appears both in SQL and in `/opt/fastapi-tutorial/.env`; the `.env` file is mode `0644`, exposing the database URI/password to all local users. Move credentials to Vault/external secrets, use a dedicated service account, make the environment file readable only by that account, and rotate the existing password.
- **TLS certificate management in `nginx-multisite`**: The cookbook produces 365-day, RSA-2048 self-signed certificates with `-nodes`, intended only for development and expected to cause browser warnings. Use organization-issued certificates or ACME for non-development deployments; store private keys as root-owned, minimally readable files and use `no_log: true` for sensitive crypto tasks where appropriate.
- **SSH hardening**: Root login and password authentication are disabled by direct `sed` edits. Use a validated drop-in or managed SSH configuration with `validate` and a safe rollout plan that confirms key-based administrator access before restarting SSH to avoid lockout.
- **Firewall enforcement**: UFW default deny and only ports 22/80/443 are allowed. Preserve this through `community.general.ufw` on Ubuntu, but confirm required management, monitoring, and application port access first. FastAPI listens on `0.0.0.0:8000`, yet port 8000 is not opened; retain internal-only access only if Nginx reverse proxying is explicitly added and validated.
- **Hardening templates**: Fail2ban, Nginx security, and sysctl policy are template-driven. Review the actual rendered policy with security engineering before migration rather than assuming template defaults meet current baselines.
- **Supply-chain controls**: Chef downloads Chef and cookbooks from public endpoints, and the application is cloned from a public Git branch. In Ansible, pin collection versions, use approved package mirrors, verify source/release provenance, and pin application source to a reviewed immutable revision.
- **Vault/secrets management by module**:
  - `nginx-multisite`: TLS private keys/certificates are generated locally; no external credential is visible, but private-key lifecycle and production certificate material require secret handling.
  - `cache`: A hardcoded Redis authentication password is visible.
  - `fastapi-tutorial`: A hardcoded PostgreSQL role password and database URL are visible in commands and `.env` content.

### Technical Challenges

- **OS and package-manager inconsistency**: The Fedora 42 Vagrant base box conflicts with `apt-get`, UFW, Debian Nginx site paths, `www-data`, and the `ssh` service naming in source recipes. Mitigation: make Ubuntu LTS the initial supported platform or add OS-family-specific Ansible variables/tasks and test each supported distribution independently.
- **Imperative/non-idempotent Chef logic**: The Redis `ruby_block`, shell-based UFW and SSH edits, OpenSSL command, and PostgreSQL `psql ... || true` commands obscure state and error handling. Mitigation: define declarative end state with Ansible modules, explicit `changed_when`/`failed_when` only where needed, and repeat-run idempotence tests.
- **Application deployment reproducibility**: The FastAPI application tracks Git `main` and installs unpinned requirements from that checkout. Mitigation: pin source commit/tag and Python dependencies, establish update/rollback procedures, and add health checks before service promotion.
- **Incomplete web/application integration**: The reviewed Nginx recipes deploy only static sites and do not demonstrate a reverse proxy to the FastAPI service on port 8000. Mitigation: confirm intended traffic architecture with application owners before adding proxy configuration or exposing the application.
- **Redis configuration workaround**: The Chef recipe deletes several replication-related settings after `redisio` renders configuration. Mitigation: determine the intended Redis topology and encode only supported desired settings in a managed configuration; test Redis startup and persistence/replication behavior.
- **Template parity and handler sequencing**: Multiple Chef notifications reload Nginx, restart Fail2ban, reload sysctl, and reload systemd. Mitigation: convert these to Ansible handlers, validate syntax before reload, and test changes both singly and in one complete play run.

### Migration Order

1. **Foundation and target definition**: Choose the supported OS, establish Ansible project conventions, inventory, Vault/secret backend, CI linting, and a Vagrant/libvirt test VM. Resolve the Fedora-versus-Ubuntu mismatch before role development.
2. **nginx-multisite security baseline and web role**: Migrate packages, firewall, Fail2ban, SSH/sysctl policy, Nginx configurations, static content, and development TLS. This establishes ingress controls and the primary host baseline; validate access and prevent SSH lockout.
3. **cache role**: Migrate Memcached and Redis after secret management is operational. Replace the Redis workaround with an explicit configuration and verify local-only/network exposure and authentication.
4. **fastapi-tutorial role**: Migrate database, application checkout, virtual environment, environment file, and systemd unit after PostgreSQL credentials are vaulted and application source/version policy is agreed. Add health checks and, if intended, connect it to Nginx through an explicitly designed reverse-proxy configuration.
5. **Integrated validation and cutover**: Run idempotence tests, service/reboot tests, TLS and firewall checks, application/database smoke tests, and rollback rehearsal. Produce operating documentation and transfer ownership to platform, security, and application teams.

### Assumptions

- The source technology is Chef, specifically local Chef cookbooks run through Chef Solo and described by a Policyfile; no other infrastructure-as-code technology was found in the supplied tree.
- The three local cookbooks listed in the inventory are the complete migration scope visible in this repository.
- Ubuntu/Debian is assumed as the initial target because implementation details are Debian-specific, despite metadata also claiming CentOS support and Vagrant selecting Fedora 42.
- The Vagrant environment is assumed to be a development/test environment, based on private addressing, host port forwarding, self-signed certificates, and tutorial application content.
- The `ssl_certificate` cookbook remains in `Policyfile.rb` and the lockfile but appears unused by reviewed local recipe entrypoints; confirm before removing it.
- The `selinux` cookbook is transitive through `redisio` and appears not to be directly configured by the local source; its Ansible equivalent depends on the final OS choice.
- The custom `lineinfile` Chef resource may be unused; verify all cookbook references before omitting it.
- The desired database backup, PostgreSQL authentication policy, Redis persistence/topology, Nginx-to-FastAPI routing, monitoring, logging retention, DNS, and production certificate authority are not specified by the reviewed source and require stakeholder decisions.
- Existing exposed credentials must be treated as compromised and rotated during migration rather than copied into Ansible variables.
- Timeline estimate assumes one supported OS, access to a disposable test environment, and timely decisions from platform, security, and application owners; multi-distribution support or production PKI integration will increase effort.
