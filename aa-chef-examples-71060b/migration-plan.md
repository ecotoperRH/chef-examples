# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/Policyfile configuration consisting of three local cookbooks executed in a fixed order: Nginx multi-site/security setup, caching services, and a FastAPI tutorial application backed by PostgreSQL. It also includes a Vagrant/libvirt development VM. The migration is moderate in complexity: core package, service, file, Git, and certificate tasks map directly to Ansible, but operating-system inconsistencies, insecure embedded credentials, self-signed TLS, and imperative Chef shell/Ruby workarounds require deliberate remediation rather than literal conversion.

A two-person team can reasonably complete an initial, tested Ansible implementation in **2–3 weeks**: one engineer builds roles and CI checks while another validates platform behavior, security controls, and application/database deployment. Allow additional time for production certificate, secret-management, and target-OS decisions.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **cache**:
  - Description: Installs and enables Memcached and Redis; configures a Redis listener on port 6379 with authentication, creates the Redis log directory, and applies a Ruby-based post-processing workaround to remove selected replication directives from Redis configuration.
  - Path: `cookbooks/cache`
  - Technology: Chef
  - Key Features: Memcached inclusion, Redis service enablement, Redis password configuration, log directory ownership, imperative Redis configuration cleanup.

- **fastapi-tutorial**:
  - Description: Deploys the `dibanez/fastapi_tutorial` Git application, creates a Python virtual environment, installs its requirements, installs and starts PostgreSQL, creates a `fastapi` database/user, writes the application environment file, and runs Uvicorn as a systemd service.
  - Path: `cookbooks/fastapi-tutorial`
  - Technology: Chef
  - Key Features: Python 3/venv/pip setup, Git checkout of the `main` branch, local PostgreSQL provisioning, application `.env`, systemd-managed Uvicorn on port 8000.

- **nginx-multisite**:
  - Description: Configures Nginx to serve three SSL-enabled sites (`test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`), deploys static index files, creates per-site self-signed certificates, and applies host security controls.
  - Path: `cookbooks/nginx-multisite`
  - Technology: Chef
  - Key Features: Nginx configuration/templates and site enablement, static document roots, self-signed TLS certificates, Fail2ban, UFW default-deny policy with SSH/HTTP/HTTPS access, sysctl hardening template, and SSH root/password-login disablement.

**CRITICAL PATH VERIFICATION:** All module paths above were present in the supplied repository tree and their `recipes/default.rb` entrypoints were reviewed. No Puppet, Salt, or PowerShell modules were identified.

### Infrastructure Files

- `Berksfile`: Defines the Chef Supermarket source, all three local cookbooks, and external cookbook constraints. Retire from runtime use after Ansible dependency equivalents are captured in `requirements.yml`/collections documentation where applicable.
- `Policyfile.rb`: Defines the `nginx-multisite-policy` run list and pinned dependency intent. Translate its ordered run list into an Ansible site playbook and document role ordering.
- `Policyfile.lock.json`: Records resolved versions, including Memcached 6.1.0, Nginx 12.3.1, Redisio 7.2.4, SSL Certificate 2.1.0, and transitive SELinux 6.2.4. Preserve it as an evidence artifact for behavior validation; it is not an Ansible runtime input.
- `solo.rb`: Chef Solo paths and logging configuration. Replace with Ansible inventory, `ansible.cfg`, playbook entrypoints, and CI invocation conventions.
- `solo.json`: Chef run list plus site, TLS path, and security attributes. Convert to version-controlled role defaults/group variables; keep secret values out of this file and store them in Ansible Vault or an external secret manager.
- `Vagrantfile`: Defines a `generic/fedora42` VM, libvirt resources, private address `192.168.121.10`, and forwarded HTTP/HTTPS ports. Reuse or replace it as the Ansible integration-test target; it indicates libvirt/Vagrant for development testing.
- `vagrant-provision.sh`: Bootstraps Chef using `apt-get`, Chef Omnitruck, Berkshelf, and Chef Solo. Replace with an Ansible local/SSH provisioner or a CI test invocation. Its Debian package commands conflict with the Fedora Vagrant box and must not be copied as-is.
- `cookbooks/nginx-multisite/attributes/default.rb`: Defines default virtual hosts, document roots, TLS directories, and security booleans. Recast as role defaults with environment-specific overrides.
- `cookbooks/nginx-multisite/templates/`: Contains Nginx, site, security, Fail2ban, and sysctl templates. Translate to Jinja2 templates and validate rendered syntax before rollout.
- `cookbooks/nginx-multisite/files/default/`: Static HTML content for the three Nginx sites; migrate using `ansible.builtin.copy` or an equivalent role files directory.
- `x2a-rules/d5872732-f37d-4221-8ddd-af1d68455083.md`: Tooling/rule documentation rather than deployed infrastructure; review only if it governs the migration automation process.

### Target Details

- **Operating System**: The cookbooks declare Ubuntu 18.04+ and CentOS 7+ support. UFW, the `www-data` ownership, Debian-style Nginx site directories, and `apt-get` bootstrap indicate an Ubuntu/Debian-oriented intended configuration. The Vagrant box is explicitly Fedora 42, creating an unverified cross-platform mismatch. Select and test a single supported target platform before implementation; Ubuntu LTS is the closest match to the current configuration.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; configured with 2 vCPUs and 2 GB RAM.
- **Cloud Platform**: Not specified. No cloud-provider tooling or metadata integration was found.

## Migration Approach

Create one Ansible collection/repository with a site playbook and three roles: `nginx_multisite`, `cache`, and `fastapi_tutorial`. Use role defaults for non-secret settings, `group_vars`/environment inventories for host-specific site definitions, handlers for service reloads, and idempotent Ansible modules instead of shell commands wherever possible. Implement Molecule or Vagrant-based integration tests on the selected operating system, run `ansible-lint`, and use `--check` plus a second real run to demonstrate idempotence. Maintain a Chef-versus-Ansible acceptance checklist covering packages, listening services, web content, TLS, firewall rules, SSH access policy, Redis authentication, database access, and FastAPI availability.

Team coordination: assign a platform/security owner to establish the OS, firewall/SELinux policy, SSH recovery procedure, certificates, and secrets; assign application/data ownership for FastAPI source pinning, Python dependencies, PostgreSQL lifecycle, schema expectations, and database credentials. Review rendered configuration and run cutover tests jointly before removing Chef provisioning.

### Key Dependencies to Address

- **Chef client/Solo and Berkshelf**: Eliminate the Chef bootstrap and vendoring flow. Use Ansible Core plus documented, version-pinned collections only where needed; most tasks can use `ansible.builtin` modules.
- **Chef Supermarket `memcached` cookbook (resolved 6.1.0; constraint `~> 6.0`)**: Replace with native package management, service enablement, and explicit Memcached configuration if the external cookbook provided behavior beyond this repository's recipe. Confirm operational settings because no local Memcached configuration is supplied.
- **Chef Supermarket `redisio` cookbook (resolved 7.2.4)**: Replace with OS Redis packages, a managed Redis configuration template, `redis-server` service tasks, and a handler. Model the intended `requirepass` and remove the Chef Ruby post-processing hack by producing a valid target-version configuration directly.
- **Chef Supermarket `nginx` cookbook (resolved 12.3.1)**: The local recipe installs the Nginx package directly and does not visibly include the external cookbook. Confirm whether it is actually required before adding an Ansible dependency; migrate the local Nginx configuration and service behavior directly.
- **Chef Supermarket `ssl_certificate` cookbook (resolved 2.1.0)**: Listed in the Policyfile and lock but commented out in `Berksfile` and not used by the reviewed local recipes. Do not migrate it without confirming intended use; replace development self-signed generation with managed PKI/ACME or organization-issued certificates for non-development environments.
- **Transitive `selinux` cookbook (resolved 6.2.4)**: Present in the lock but no local SELinux policy is configured. If Fedora/RHEL remains a target, explicitly define SELinux mode, file contexts, and ports; otherwise omit it after validation.
- **GitHub source `https://github.com/dibanez/fastapi_tutorial.git`, branch `main`**: Use `ansible.builtin.git` with a commit/tag pinned and verified rather than a moving branch. Obtain and manage Python dependencies from its `requirements.txt`; dependency versions were not present in this repository.
- **PostgreSQL, Python/Uvicorn, OpenSSL, Nginx, Fail2ban, UFW**: Use OS-family-specific package variables and Ansible modules/handlers. Confirm package and service names on the selected platform.

### Security Considerations

- **Hardcoded Redis credential (`cache`)**: `redis_secure_password_123` is placed in Chef node attributes and likely becomes Redis configuration. Replace it with a generated, rotated secret from Ansible Vault or an external secret manager; set restrictive file permissions and avoid logging it.
- **Hardcoded PostgreSQL/application credential (`fastapi-tutorial`)**: `fastapi_password` appears in SQL commands and a plaintext `.env` database URL. Store a dedicated least-privilege database password in Vault/external secrets, template `.env` with owner/mode suitable for the service account (not world-readable `0644`), and rotate the existing credential.
- **TLS (`nginx-multisite`)**: The cookbook generates 2048-bit RSA self-signed certificates valid for 365 days and writes private keys under `/etc/ssl/private` with `root:ssl-cert` and `0640`. This is suitable only for development. Use approved CA/ACME certificates, secure private-key retrieval and renewal, validate Nginx TLS policy/ciphers from the supplied templates, and restrict key readers to the Nginx service identity.
- **SSH hardening (`nginx-multisite`)**: Root login and password authentication are disabled by direct `sed` edits. Use a dedicated managed sshd drop-in/template with syntax validation and a handler; ensure authorized keys, a break-glass procedure, and console access exist before enforcement to prevent lockout.
- **Firewall and host hardening (`nginx-multisite`)**: UFW sets default deny and allows SSH/HTTP/HTTPS; Fail2ban and sysctl settings are templated. Translate to idempotent firewall, Fail2ban, and sysctl tasks after confirming the actual target firewall framework (UFW versus firewalld) and required ports, including whether FastAPI port 8000 must remain localhost-only.
- **Service privilege (`fastapi-tutorial`)**: The FastAPI systemd unit runs Uvicorn as `root`. Create a dedicated non-login application account, grant only needed paths, and apply systemd hardening options after compatibility testing.
- **Supply chain and bootstrap**: The Vagrant script downloads and executes Chef's remote installer and installs dependencies at provisioning time. The Ansible workflow should use controlled execution environments, pinned packages/collections, verified Git revisions, and CI scanning rather than unaudited bootstrap downloads.

### Technical Challenges

- **Conflicting platform assumptions**: Fedora 42 in Vagrant conflicts with `apt-get`, UFW, Debian site layouts, and `www-data`; cookbook metadata additionally claims Ubuntu and CentOS support. Decide the target OS and use OS-specific variable/task files. Test on that exact release before migration acceptance.
- **Chef attributes versus Ansible precedence**: Defaults in `attributes/default.rb` specify `/opt/server/*`, while `solo.json` overrides document roots with `/var/www/*`. Define an explicit variable precedence model and an inventory/environment source of truth so the deployed paths are intentional.
- **Imperative/non-idempotent source constructs**: Redis uses a Ruby block to mutate generated configuration; PostgreSQL shell statements use `|| true`; SSH uses `sed`; TLS uses an OpenSSL shell command. Replace with templates and idempotent modules such as PostgreSQL collection modules where feasible, `community.crypto` for development certificates, `ansible.posix.sysctl`, and validated configuration handlers. Treat the Redis workaround as a compatibility investigation.
- **Application reproducibility**: The application is pulled from a mutable `main` branch and its Python dependency set is external to this repository. Pin source revision and dependencies, consider offline/package-cache needs, and add health/readiness checks.
- **Database migration boundary**: The recipe only creates a database and user; no schema migration or backup/restore procedure is represented. Confirm application initialization, data retention, backup, and rollback responsibilities with the application owner.
- **Template semantics require validation**: Several important Nginx/security/Fail2ban/sysctl templates were not expanded during this high-level survey. Port them to Jinja2, compare rendered output in a test environment, and run `nginx -t`, SSH validation, and service tests before activation.

### Migration Order

1. **Foundation and security baseline**: Choose the OS, build inventories/role skeletons and CI, then migrate Nginx host prerequisites, managed SSH configuration with a lockout-safe rollout, firewall, Fail2ban, and sysctl controls. Validate remote access and platform firewall behavior first.
2. **Nginx multisite role**: Migrate Nginx package/service, templates, static site content, virtual-host enablement, and development/production certificate strategy. Validate syntax, HTTP/HTTPS routing, key permissions, and reload handlers.
3. **Cache role**: Migrate Memcached and Redis after package/service conventions are established. Replace the Redis mutation hack with an explicit configuration and move the password to managed secrets; verify authentication and application connectivity.
4. **FastAPI/PostgreSQL role**: Migrate application checkout, Python environment, PostgreSQL user/database, secured environment file, non-root systemd service, and health checks. This is highest risk because it depends on secrets, an external Git repository, Python packages, and application/database behavior.
5. **Integrated cutover and decommissioning**: Run the complete site playbook against a disposable Vagrant/libvirt environment and a production-like target, compare with Chef behavior, document rollback, transfer operations knowledge, then remove Chef-only bootstrap and dependency files when acceptance criteria are met.

### Assumptions

- The supplied tree is complete; no additional Chef cookbooks, environments, data bags, roles, encrypted data bags, or external configuration repositories were provided.
- The three local cookbook default recipes comprise the intended deployment because both `Policyfile.rb` and `solo.json` use them in the same order.
- The Nginx templates and static HTML files are deployment inputs, but their precise directive/content behavior has not been audited in this high-level plan.
- No production cloud, DNS, load balancer, external PKI, monitoring, backup, CI/CD, or secret-management platform is specified.
- `ssl_certificate` and the locked `selinux` cookbook may be resolved dependencies rather than active local behavior; actual need must be confirmed before implementation.
- Fedora 42 is the Vagrant development box, not necessarily the intended operating system, because the provisioner and recipes use Debian/Ubuntu-oriented commands and conventions.
- The Redis and PostgreSQL credentials observed in source are assumed non-production examples, but they must be treated as exposed secrets and rotated if ever used outside a disposable environment.
- It is unknown whether the FastAPI repository's `main` branch, requirements, database schema setup, and Uvicorn invocation remain compatible with the target Python/OS versions.
- The current recipe exposes Nginx HTTP/HTTPS but does not configure Nginx as a reverse proxy for Uvicorn in the reviewed source; preserve or intentionally redesign this behavior only after confirming expected application routing.
