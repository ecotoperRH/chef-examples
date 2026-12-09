# MIGRATION FROM CHEF TO ANSIBLE

This is a small Chef Solo repository with three local cookbooks and a Vagrant/libvirt development environment. The migration scope is modest in component count but security-sensitive: it includes an Nginx multi-site HTTPS edge, host hardening, Redis and Memcached, and a FastAPI/PostgreSQL application. A realistic delivery estimate is **2–4 weeks for one engineer**, or **1–2 weeks with two engineers plus focused application/security testing**, assuming the target OS and certificate strategy are resolved first. The estimate includes Ansible role creation, idempotency fixes, molecule/integration tests, and validation against the current Vagrant behavior; it excludes production cutover and redesign of the application.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Installs and configures Nginx for three SSL-enabled virtual hosts (`test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`), serves static site content, and applies host and web-server security controls.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Key Features: Nginx service lifecycle, generated per-site configuration, HTTP-to-HTTPS redirects, self-signed certificates for development, TLS 1.2/1.3 settings, security headers, gzip, Fail2ban, UFW rules, SSH hardening, sysctl hardening, and static `index.html` files.
    - Migration notes: Split into an Ansible role (or coordinated roles) for Nginx, TLS, and host security. Preserve the site list and make paths, certificates, firewall policy, and hardening settings variables rather than embedding them in tasks.

- **cache**:
    - Description: Installs Memcached and Redis, creates the Redis log directory, configures one Redis server on port 6379, enables the Redis service, and applies a post-generation configuration workaround.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Key Features: External `memcached` cookbook, external `redisio` cookbook, Redis authentication, service enablement, and removal of selected replication-related directives from the generated Redis configuration.
    - Migration notes: Replace cookbook behavior with explicit Ansible package/service/configuration tasks or vetted Ansible Galaxy roles. The current Ruby block is a fragile text-edit workaround and should become a controlled template or `blockinfile`/`lineinfile` implementation with a documented Redis version target.

- **fastapi-tutorial**:
    - Description: Provisions a FastAPI tutorial application from GitHub, installs Python and PostgreSQL prerequisites, creates a virtual environment, writes application configuration, and runs the application under systemd.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Key Features: Python 3/pip/venv, Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, local PostgreSQL, database and user creation, `.env` generation, and Uvicorn on `0.0.0.0:8000`.
    - Migration notes: Use Ansible modules for packages, Git, virtualenv, PostgreSQL database/user, templates, and systemd. Pin the application revision and dependencies before production migration; do not reproduce the current shell commands with `|| true` without adding explicit idempotent database checks.

**CRITICAL PATH VERIFICATION:**
Only the three cookbook paths above are included because they were present in the supplied repository tree and their primary entrypoints were reviewed. External cookbooks listed below are dependencies, not local modules and are intentionally not listed in the module inventory.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency declarations. The active declarations include local `nginx-multisite`, `cache`, and `fastapi-tutorial`, plus `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; the `ssl_certificate` declaration is commented out here.
- `Policyfile.rb`: Defines the Chef policy named `nginx-multisite-policy`, its run list, and dependencies. It does include `ssl_certificate ~> 2.1`, unlike the Berksfile.
- `Policyfile.lock.json`: Resolved versions include Nginx 12.3.1, Memcached 6.1.0, Redisio 7.2.4, SSL Certificate 2.1.0, and Selinux 6.2.4, along with the three local cookbooks. The lock records a dirty local working tree, so it is useful evidence of versions but not a clean reproducibility guarantee.
- `solo.rb`: Chef Solo cache and cookbook paths and logging configuration.
- `solo.json`: Chef run list, three virtual hosts, SSL directories, and security flags. It contains a document-root configuration that differs from the cookbook attribute defaults and should be reconciled.
- `Vagrantfile`: Fedora 42 Vagrant box, hostname `chef-nginx`, libvirt provider, 2 GB RAM, 2 CPUs, private IP `192.168.121.10`, and forwarded ports 8080/8443 to guest ports 80/443. It rsyncs the repository to `/chef-repo`.
- `vagrant-provision.sh`: Installs packages with `apt-get`, installs Chef and Berkshelf from the network, vendors dependencies, and runs Chef Solo. It therefore conflicts with the Fedora base box and must be replaced by an Ansible provisioner/bootstrap path.
- `project-plan.md`: Describes the X2Ansible tool and its analysis/migration workflow; it is project documentation rather than a deployed configuration module.
- `cookbooks/nginx-multisite/files/default/*`: Static test, CI, and status landing pages that must be retained or deliberately replaced.
- `cookbooks/nginx-multisite/resources/lineinfile.rb`: Custom Chef resource for line edits and timestamped backups. Search for actual use during implementation; the reviewed entrypoints do not show it being invoked.

### Target Details

- **Operating System**: The cookbooks declare support for Ubuntu >=18.04 and CentOS >=7. The Vagrant box is `generic/fedora42`, while `vagrant-provision.sh` uses Debian/Ubuntu `apt-get`. The effective target is therefore unresolved. Select and test a supported target before implementation; Ubuntu/Debian is the closest fit to the current provisioning script, while Fedora requires package, service, firewall, and log-path changes. Do not default silently to RHEL 9 until this is decided.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 vCPUs and 2 GB memory are specified.
- **Cloud Platform**: Not specified. No cloud provider configuration or metadata integration was found.

## Migration Approach

### Key Dependencies to Address

- **Chef Supermarket cookbooks**: Replace `nginx` 12.3.1 behavior with native Ansible Nginx tasks/templates or a vetted role; replace `memcached` 6.1.0 with package/service tasks or a maintained role; replace `redisio` 7.2.4 with explicit Redis installation/configuration or a maintained role; and replace `selinux` 6.2.4 with Ansible SELinux modules where the selected OS requires them.
- **`ssl_certificate` 2.1.0**: It is locked by Policyfile but not explicitly included in the active local run list, and the local cookbook generates self-signed certificates directly. Decide whether development self-signed certificates remain or production uses an organization/ACME certificate workflow; do not migrate this dependency blindly.
- **FastAPI Git repository**: Pin a commit or release instead of tracking `main`. Capture Python dependency versions in a lock file and use an Ansible virtual environment strategy.
- **PostgreSQL**: Use Ansible PostgreSQL modules/collection and a database role. Define authentication, ownership, and privilege behavior explicitly.
- **System services**: Translate Chef service notifications into handlers for Nginx, Fail2ban, Redis, PostgreSQL, and the FastAPI systemd unit.
- **Vagrant/bootstrap**: Replace Chef installation, Berkshelf, and Chef Solo execution with `ansible_local` or host-run Ansible. Align the Vagrant image and package manager with the selected target OS.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123` as `requirepass`. Move it to Ansible Vault or an external secret manager, rotate it, and ensure Redis configuration and application consumers agree.
- **Hardcoded PostgreSQL credentials**: `fastapi-tutorial` creates user `fastapi` with password `fastapi_password` and writes that password into `/opt/fastapi-tutorial/.env` and a PostgreSQL URL. Treat it as compromised, rotate it, store it in Vault, restrict `.env` to mode 0600, and avoid exposing it in task output.
- **TLS private keys and certificates**: Keys are generated under `/etc/ssl/private` with root/`ssl-cert` ownership and mode 0640. Preserve restrictive permissions, use Ansible Vault or a certificate manager for real certificates, and do not commit private keys. Self-signed certificates are appropriate only for the stated development workflow.
- **TLS and web headers**: Preserve TLS 1.2/1.3, certificate validation, HSTS, CSP, frame/content/referrer protections, and Nginx request limits, but review the cipher list and HSTS behavior before production. HSTS can create operational problems when certificates or HTTPS are not consistently available.
- **Firewall and SSH**: Current UFW rules deny by default and allow SSH/HTTP/HTTPS; SSH disables root login and password authentication. Reimplement with the selected OS firewall abstraction (UFW or firewalld), validate console/break-glass access, and use `ansible.posix.authorized_key`/key-based access before disabling passwords.
- **Kernel/network hardening**: The sysctl template disables redirects, source routing, IPv6, and ICMP responses and enables SYN-cookie-related settings. Validate these choices against monitoring, IPv6 requirements, container networking, and application connectivity before rollout.
- **Fail2ban**: Preserve SSH, Nginx authentication, rate-limit, and bot-search jails, but verify log paths and filters on the selected OS. Test that firewall integration actually bans and unbans safely.
- **Application privilege**: The FastAPI service currently runs as `root`. Create a dedicated non-root service account, restrict the application directory, and review whether binding to port 8000 and file access require elevated privileges (normally they do not).
- **Supply chain and transport**: Chef and Berkshelf are installed via a remote shell script and Ruby gem download; the application is cloned over HTTPS from an unpinned branch. Replace with pinned, verified artifacts and controlled CI dependencies.

### Technical Challenges

- **OS inconsistency**: Fedora 42 is provisioned with `apt-get`, while cookbook support claims Ubuntu/CentOS. Resolve the platform first and build a small compatibility matrix for packages, service names, firewall, SSH logs, and Nginx paths.
- **Configuration precedence drift**: `solo.json` uses `/var/www/...` roots, while cookbook attributes default to `/opt/server/...`; Chef attributes and recipe behavior may not match the intended deployment. Establish a single Ansible variable model and acceptance-test all three sites.
- **Incomplete Nginx template behavior**: The reviewed `site.conf.erb` begins an HTTP server block and conditionally emits HTTPS content; validate rendered syntax and redirects with `nginx -t`, because a literal translation could preserve a malformed or ambiguous template.
- **Redis workaround semantics**: The Ruby block removes several replication directives after `redisio` generates its configuration. Determine why this is required for the intended Redis version and replace it with a supported, version-specific template rather than an ordering-dependent text mutation.
- **Database idempotency**: Current PostgreSQL commands use `|| true`, masking existing-object errors and other failures. Use PostgreSQL modules with explicit ownership, privileges, and password handling.
- **External application variability**: Tracking `main` and installing an unpinned `requirements.txt` makes repeated builds non-deterministic. Pin revision and Python dependencies before comparing Chef and Ansible results.
- **Certificate lifecycle**: The source only generates certificates if files are absent; it does not renew or validate them. Define issuance, renewal, SANs, deployment, and reload behavior for non-development environments.
- **Role boundaries and testing**: Nginx, host security, caching, and application provisioning have different owners and rollback risks. Use separate Ansible roles and converge them in an integration environment before combining them in a site playbook.

### Migration Order

1. **Target platform and test harness**: Decide Ubuntu/Debian versus Fedora/RHEL, update Vagrant, create an Ansible inventory, and establish Molecule or equivalent tests for package/service/configuration convergence.
2. **Security baseline**: Implement SSH, firewall, sysctl, package hygiene, and service-account conventions with a safe rollback path. Validate access before enforcing restrictions.
3. **cache**: Migrate Memcached and Redis with vaulted credentials and explicit configuration. It is relatively isolated but must be stable before application integration.
4. **fastapi-tutorial prerequisites and service**: Migrate Python, Git, PostgreSQL, database provisioning, environment configuration, and systemd. Pin the application revision and use a non-root user.
5. **nginx-multisite**: Migrate Nginx, static content, virtual hosts, TLS, headers, Fail2ban integration, and reverse/front-door validation. Integrate the application only after its health checks are known.
6. **End-to-end cutover and decommissioning**: Compare rendered configuration, ports, TLS behavior, service status, firewall behavior, application health, and reboot persistence; then retire Chef only after rollback and operational documentation are approved.

Estimated effort by area: platform/bootstrap and test harness 2–4 days; security baseline 2–4 days; cache 1–3 days; FastAPI/PostgreSQL 3–5 days; Nginx/TLS/multisite 4–7 days; integration, documentation, and cutover 3–5 days. Parallel work is possible, but platform and secret decisions are prerequisites.

### Assumptions

- The three local cookbooks are the complete migration scope; no additional cookbooks or environment/role files exist outside the supplied tree.
- `Policyfile.lock.json` represents the intended dependency versions, although its local cookbook revisions are marked dirty and the lock is not necessarily a reproducible release artifact.
- `ssl_certificate` is a locked dependency rather than an actively used recipe in the reviewed run path; this must be confirmed before removing or replacing it.
- The desired three DNS names, static content, ports, and application behavior remain unchanged unless the application owner specifies otherwise.
- The target OS has not been selected. The Fedora 42 Vagrant box and Debian-style `apt-get` bootstrap are contradictory, and cookbook support ranges are broad and dated.
- No production certificate authority, secret manager, inventory, DNS management, monitoring, backup, or cloud platform configuration is present in the reviewed repository.
- The self-signed certificate workflow is development-only; production certificate requirements, SANs, renewal, and private-key delivery remain to be defined.
- Redis is intended to be a single local instance; replication-related configuration removal suggests a workaround, but the reason and desired topology are not documented.
- PostgreSQL is intended to run locally on the same host as FastAPI, with a database named `fastapi_db` and user `fastapi`; production HA, backup, and migration requirements are unknown.
- The FastAPI repository, its dependency file, database schema migrations, and health endpoints were not part of this repository and require application-owner review.
- The custom `lineinfile` resource may be unused; confirm with a full recipe search before deciding whether it has an Ansible equivalent.
- Ansible collection versions, inventory topology, privilege escalation policy, CI system, and rollback procedure must be selected by the delivery team.
- Validation will compare effective behavior on a converged test VM, not merely syntactic translation of Chef resources.

Team coordination should assign separate owners for platform/security, caching, application/PostgreSQL, and Nginx/TLS; maintain a shared variable and secret contract; review security changes with operations; and require an end-to-end acceptance checklist before production cutover.