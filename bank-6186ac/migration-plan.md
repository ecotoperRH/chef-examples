# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/Policyfile deployment composed of three local cookbooks, with externally resolved Chef Supermarket cookbooks for Nginx, Memcached, Redis, SELinux, and SSL support. It provisions a development-style, single-node web/application stack: three Nginx SSL virtual hosts, host hardening, Memcached and password-protected Redis, PostgreSQL, and a FastAPI application deployed from Git.

Migration complexity is **moderate** despite the small cookbook count. Most configuration maps directly to Ansible roles, but the current implementation combines Debian/Ubuntu-specific commands and services with a Fedora 42 Vagrant base box, relies on legacy/external Chef cookbook behavior, and contains embedded credentials and self-signed certificate generation. Plan approximately **2–3 engineer-weeks** for discovery, role implementation, platform decisions, automated tests, and a staged cutover; allow additional time if production-grade certificate, database, application-release, or OS-standardization requirements emerge.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **cache**:
  - Description: Installs and enables Memcached and Redis caching services. Defines a Redis server on port 6379, configures Redis authentication, creates its log directory, and applies a post-convergence Ruby edit to remove several replication-related Redis configuration directives before enabling Redis.
  - Path: `cookbooks/cache`
  - Technology: Chef
  - Key Features: Memcached recipe inclusion; Redis server configuration and service enablement; `/var/log/redis` ownership; Redis configuration workaround.

- **fastapi-tutorial**:
  - Description: Deploys the FastAPI tutorial application from its public Git repository with a Python virtual environment, PostgreSQL server, database/user provisioning, a database connection environment file, and a systemd Uvicorn service listening on port 8000.
  - Path: `cookbooks/fastapi-tutorial`
  - Technology: Chef
  - Key Features: Python and PostgreSQL package installation; Git checkout of `dibanez/fastapi_tutorial` at `main`; pip requirements installation; PostgreSQL database and privileges; systemd application service.

- **nginx-multisite**:
  - Description: Configures Nginx for three SSL-enabled static sites (`test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`), installs site content, creates self-signed certificates, applies Nginx and kernel hardening, configures Fail2ban and UFW, and disables SSH root and password authentication.
  - Path: `cookbooks/nginx-multisite`
  - Technology: Chef
  - Key Features: Nginx configuration/templates and per-site files; SSL virtual hosts; self-signed RSA certificates; Fail2ban; default-deny UFW rules permitting SSH/HTTP/HTTPS; sysctl hardening; SSH access hardening.

**CRITICAL PATH VERIFICATION:**
All module paths above are present in the supplied repository tree. External Chef Supermarket cookbooks are dependencies, not additional local modules.

### Infrastructure Files

- `Policyfile.rb`: Defines the `nginx-multisite-policy` run list and declared local/external cookbook constraints; translate its ordered convergence intent into an Ansible site playbook and role dependencies.
- `Policyfile.lock.json`: Locks resolved external versions, including Memcached 6.1.0, Nginx 12.3.1, Redisio 7.2.4, SELinux 6.2.4, and SSL Certificate 2.1.0. Use it as a behavioral/dependency reference, not as an Ansible dependency file.
- `Berksfile`: Chef Supermarket source and cookbook constraints. It differs from `Policyfile.rb` by commenting out `ssl_certificate`; reconcile the authoritative dependency policy before cutover.
- `solo.rb`: Chef Solo cookbook-path and logging configuration. Replace with Ansible inventory, `ansible.cfg`, and role paths as appropriate.
- `solo.json`: Chef run list and operational attributes for sites, SSL paths, and security toggles. Convert these values to version-controlled role defaults and inventory/group variables; protect sensitive values with Ansible Vault.
- `Vagrantfile`: Development VM definition using `generic/fedora42`, libvirt, 2 GB RAM, two CPUs, static private IP `192.168.121.10`, and host port forwards 8080/8443. Rework provisioning to invoke `ansible_local` or the host Ansible provisioner.
- `vagrant-provision.sh`: Installs Chef/Berkshelf using APT, vendors cookbooks, and invokes Chef Solo. It is inconsistent with the Fedora box and should be retired/replaced by Ansible bootstrap/provisioning.
- `cookbooks/nginx-multisite/attributes/default.rb`: Default site map, TLS directories, and security feature flags. Convert to role defaults with environment-specific override support.
- `cookbooks/nginx-multisite/templates/`: Nginx, virtual-host, security, Fail2ban, and sysctl templates. Port the templates after validating package layout and syntax on the selected target OS.
- `cookbooks/nginx-multisite/files/default/`: Static `index.html` content for the three sites; copy through the Nginx role using a loop.
- `cookbooks/nginx-multisite/resources/lineinfile.rb`: Custom Chef resource present in the cookbook but not invoked by the reviewed entrypoint flow. Assess whether it is unused or required by unreviewed changes; use `ansible.builtin.lineinfile` if its behavior must be retained.

### Target Details

- **Operating System**: The declared cookbook support is Ubuntu 18.04+ and CentOS 7+, while `Vagrantfile` selects Fedora 42. The provisioning shell script uses `apt-get`, and the Nginx recipe expects Debian-style `www-data`, `/etc/nginx/sites-available`, `/etc/nginx/sites-enabled`, and service name `ssh`. Therefore the effective intended configuration is Debian/Ubuntu-like, but it is currently incompatible or unverified on the supplied Fedora base box. Select and test a single supported OS baseline before migration; default to **Red Hat Enterprise Linux 9** only if no organizational standard is established, with role variables/tasks adapted for the different Nginx, firewall, SSH, PostgreSQL, and service conventions.
- **Virtual Machine Technology**: Vagrant with the **libvirt** provider; the Vagrant box is Fedora 42.
- **Cloud Platform**: Not specified. No cloud-provider tooling, metadata endpoints, or cloud-specific configuration was identified.

## Migration Approach

Implement an Ansible repository with a top-level site playbook and independently testable roles: `baseline_security`, `nginx_multisite`, `cache`, `postgresql`, and `fastapi_tutorial`. Put non-secret site definitions in `group_vars`, put credentials/certificates in Ansible Vault or an external secret manager, and use handlers for Nginx, SSH, sysctl, database, and application service reloads. Establish Molecule/Vagrant or CI test instances for the selected OS before production use.

### Key Dependencies to Address

- **Chef Client/Solo (Chef >= 16.0)**: Eliminate Chef bootstrap, Berkshelf vendoring, Solo JSON, and Policyfile convergence; replace with Ansible inventory, collections requirements, role defaults, and CI lint/syntax/idempotence testing.
- **memcached Chef cookbook (locked 6.1.0)**: Replace with `ansible.builtin.package` and `ansible.builtin.service` tasks, plus explicit Memcached configuration only if needed; the local recipe only includes the external cookbook and declares no custom Memcached parameters.
- **redisio Chef cookbook (locked 7.2.4)**: Replace with OS Redis packages and templated Redis configuration/service management. Preserve port 6379 and authentication, but explicitly decide whether replication directives are required rather than replicating the Chef Ruby text-edit workaround.
- **nginx Chef cookbook (locked 12.3.1)**: The local implementation installs/configures Nginx directly and does not visibly call the dependency. Consolidate on native packages plus `ansible.builtin.template`, file, and service modules; do not assume the external Chef cookbook’s behavior is required without validation.
- **ssl_certificate Chef cookbook (locked 2.1.0)**: `Policyfile.rb` includes it, while `Berksfile` comments it out, and the local recipe uses OpenSSL directly. Replace development certificate creation with `community.crypto.openssl_*` modules or, preferably, an approved PKI/ACME workflow.
- **selinux Chef cookbook (transitive lock dependency, 6.2.4)**: Verify whether it is needed on the chosen OS. If RHEL-family is selected, explicitly model SELinux state, contexts, ports, and booleans with Ansible rather than relying on a transitive Chef cookbook.
- **Python/FastAPI source dependencies**: Use `ansible.builtin.git`, `ansible.builtin.pip` with a virtual environment, and a pinned Git commit/tag or internal release artifact. Capture application Python requirements as an application dependency with supply-chain review.
- **PostgreSQL**: Replace shell `psql` calls with PostgreSQL collections/modules (for example `community.postgresql.postgresql_user`, `postgresql_db`, and `postgresql_privs`) executed as the database superuser. Install required Python database driver on the managed host/control context as dictated by the selected module and execution model.
- **UFW / Fail2ban / OpenSSH**: On Ubuntu use `community.general.ufw`, package/service management, and a validated `sshd_config` drop-in. On RHEL 9, use `ansible.posix.firewalld`/firewalld rather than UFW and map equivalent controls.

### Security Considerations

- **Hardcoded Redis password**: `cache::default` embeds `redis_secure_password_123`. Move it to Ansible Vault or external secret retrieval; rotate it during migration and restrict Redis bind address, protected mode, firewall exposure, and config-file permissions.
- **Hardcoded PostgreSQL/application password**: `fastapi-tutorial::default` embeds `fastapi_password` both in SQL and in `/opt/fastapi-tutorial/.env`. Store the generated/managed credential in Vault, rotate it, set the environment file to the application account with mode `0600`, and use least-privilege database grants.
- **World-readable application environment file**: The current `.env` includes the database URL and is mode `0644`. Ansible must deploy it as `0600` (or preferably inject secrets through a managed systemd environment/secret mechanism) and run the service as a dedicated non-login application user rather than `root`.
- **Application service runs as root**: The FastAPI systemd unit specifies `User=root`. Create a dedicated `fastapi` service account, restrict writable paths, and apply appropriate systemd sandboxing after compatibility testing.
- **Development TLS**: The Nginx role generates one-year, self-signed RSA-2048 certificates under `/etc/ssl`; private keys are group-readable by `ssl-cert` and directory mode `0710`. Do not carry self-signed certificates into production. Define certificate issuance/renewal, private-key custody, permissions, and deployment through Vault/PKI/ACME. Keep the self-signed flow only as an explicitly marked development option.
- **SSH hardening lockout risk**: Root login and password authentication are disabled via `sed`, while UFW is default-deny. Before applying an Ansible equivalent, validate key-based administrative access, bastion/console recovery, firewall source rules, and a rollback method. Use SSH drop-in configuration plus `sshd -t` validation and handler-based reload.
- **Firewall policy**: The source opens SSH, HTTP, and HTTPS broadly after a default deny. Define approved source CIDRs, management access, IPv4/IPv6 coverage, and the relationship between host firewall and any network security groups.
- **Package and source supply chain**: The source installs Chef via a curl pipe-to-shell and follows the mutable Git branch `main`; remove these practices. Pin supported package versions where required, validate repository/artifact provenance, and pin the application to a reviewed commit/tag.
- **Vault/secrets management by module**:
  - `cache`: hardcoded Redis `requirepass`; no external secret mechanism.
  - `fastapi-tutorial`: hardcoded PostgreSQL role password and `DATABASE_URL` in a world-readable `.env`; Git uses an unauthenticated public URL.
  - `nginx-multisite`: generated TLS private keys and certificates; no embedded password, but private-key handling requires policy controls.

### Technical Challenges

- **OS and package-layout contradiction**: Fedora 42/libvirt is declared, but APT, UFW, Debian Nginx directories, `www-data`, and Ubuntu/CentOS support metadata are used. Decide target OS first, then conditionally implement platform-specific tasks or standardize on one OS. Test each role on the actual platform.
- **Chef dependency ambiguity and drift**: Both Berksfile and Policyfile describe dependencies, with an SSL inconsistency; the policy lock includes a transitive SELinux cookbook. Create a source-of-truth behavior matrix from the current test VM before eliminating Chef dependencies.
- **Imperative/non-idempotent shell behavior**: Redis configuration is modified with Ruby regex replacements; database creation is masked by `|| true`; SSH is changed with `sed`; UFW is changed by shell commands. Replace each with declarative Ansible modules/templates, explicit state checks, and handlers. Verify the desired final Redis settings rather than retaining arbitrary removals.
- **Application deployment reproducibility**: Deploying `main` and always running pip installation can produce uncontrolled changes. Pin a release and requirements hashes/versions, define upgrade/rollback behavior, and coordinate application ownership with the development team.
- **Service exposure and reverse proxy integration**: The FastAPI service binds `0.0.0.0:8000`, but the reviewed Nginx site purpose is static content and does not establish a FastAPI proxy. Confirm intended traffic architecture and close port 8000 externally unless direct exposure is expressly required.
- **Configuration precedence**: `solo.json` site document roots (`/var/www/...`) override or conflict with attribute defaults (`/opt/server/...`). Establish Ansible variable precedence and environment-specific values, then validate the selected paths and static content deployment.
- **Team coordination**: Assign platform/security ownership for OS baseline, SSH/firewall, TLS, and secret-store decisions; assign application/DB ownership for FastAPI release, PostgreSQL roles, and schema lifecycle; assign operations ownership for inventory, CI, observability, rollback, and acceptance tests. Maintain a shared source-to-target behavior matrix and require security sign-off before deploying access-control changes.

### Migration Order

1. **Foundation and target decision (priority 1, low-risk/high-value)**: Select Ubuntu or RHEL 9 baseline, build inventory/Vagrant or CI test environment, define collections/Vault/secret-store integration, and create the baseline security role in report/dry-run validation mode. Confirm SSH recovery access before enforcement.
2. **Nginx multisite and TLS (priority 2, moderate complexity)**: Migrate templates, three site definitions, static assets, Nginx service management, firewall rules, Fail2ban, and sysctl settings. Replace self-signed certificate handling with the approved development/production certificate workflow; perform HTTP/HTTPS and TLS tests.
3. **Cache services (priority 3, moderate complexity)**: Migrate Memcached and Redis using native packages/configuration. Import the Redis credential from Vault, test service health and authentication, and resolve the Chef replication-directive workaround with a reviewed configuration.
4. **PostgreSQL and FastAPI application (priority 4, highest application risk)**: Provision a dedicated application account, PostgreSQL database/user/privileges, protected environment configuration, pinned application revision, Python virtual environment, and hardened systemd service. Validate migration/upgrade behavior, API health, and database connectivity.
5. **Integrated cutover and decommissioning (priority 5)**: Run Ansible check/diff and idempotence tests, compare the Chef and Ansible configuration behavior, execute staged deployment and rollback tests, document operational runbooks, then remove Chef/Berkshelf/Solo provisioning after acceptance.

### Assumptions

- The repository contains Chef only; no Puppet manifests, Salt states, PowerShell modules, or BladeLogic exports are present in the supplied tree.
- The three local cookbooks and the Policyfile run list represent the intended deployable scope.
- The external Chef cookbooks are available only as declared/locked dependencies; their internal behavior was not audited and must be validated from a current Chef convergence or vendor cache if behavior parity is required.
- The supplied configuration appears development/tutorial oriented, based on self-signed certificates, placeholder identity values, public Git source, simple static sites, and hardcoded credentials; production requirements have not been provided.
- The intended target OS is unresolved because Vagrant specifies Fedora 42 while configuration relies heavily on Debian/Ubuntu conventions. The organization must select the baseline before implementation.
- No cloud platform, external load balancer, DNS automation, certificate authority, centralized secret manager, monitoring stack, backup policy, or database schema migration process is specified.
- Domain names may require DNS or local host mapping outside this repository; their ownership and production routing are unspecified.
- The `ssl_certificate` dependency discrepancy between `Policyfile.rb` and `Berksfile`, and the unused-looking custom `lineinfile` resource, require confirmation during detailed design.
- FastAPI’s actual application configuration, Python requirements, database schema initialization, and whether Nginx should proxy to port 8000 are outside the reviewed Chef entrypoint and must be confirmed with application owners.
