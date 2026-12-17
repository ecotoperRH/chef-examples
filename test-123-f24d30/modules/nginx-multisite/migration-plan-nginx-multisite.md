---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: `nginx-multisite` is an NGINX web-server cookbook that configures host security, installs and enables NGINX, creates locally generated self-signed TLS certificates, deploys static landing-page content, and configures three HTTPS virtual hosts: `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`. Each site uses a distinct `/opt/server/...` document root, listens on HTTP port 80 and HTTPS port 443, and has dedicated certificate, private-key, and NGINX log paths. Detailed rendered-template behavior requires confirmation by inspecting the listed template files.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **test.cluster.local**: Static HTTPS virtual host.
  - Location/Path: `/opt/server/test`
  - Port/Socket: HTTP port `80`; HTTPS port `443`
  - Key Config:
    - SSL enabled: `true`
    - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
    - Private key: `/etc/ssl/private/test.cluster.local.key`
    - NGINX access log path requires template verification: `/var/log/nginx/test.cluster.local_access.log`
    - NGINX error log path requires template verification: `/var/log/nginx/test.cluster.local_error.log`

- **ci.cluster.local**: Static HTTPS virtual host.
  - Location/Path: `/opt/server/ci`
  - Port/Socket: HTTP port `80`; HTTPS port `443`
  - Key Config:
    - SSL enabled: `true`
    - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
    - Private key: `/etc/ssl/private/ci.cluster.local.key`
    - NGINX access log path requires template verification: `/var/log/nginx/ci.cluster.local_access.log`
    - NGINX error log path requires template verification: `/var/log/nginx/ci.cluster.local_error.log`

- **status.cluster.local**: Static HTTPS virtual host.
  - Location/Path: `/opt/server/status`
  - Port/Socket: HTTP port `80`; HTTPS port `443`
  - Key Config:
    - SSL enabled: `true`
    - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
    - Private key: `/etc/ssl/private/status.cluster.local.key`
    - NGINX access log path requires template verification: `/var/log/nginx/status.cluster.local_access.log`
    - NGINX error log path requires template verification: `/var/log/nginx/status.cluster.local_error.log`

Additional attributes from `cookbooks/nginx-multisite/attributes/default.rb`:

- Certificate directory: `/etc/ssl/certs`
- Private-key directory: `/etc/ssl/private`
- `node['security']['fail2ban']['enabled']`: `true`; defined as an attribute, but the reachable recipe flow installs and enables Fail2ban without using this attribute as a condition.
- `node['security']['ufw']['enabled']`: `true`; defined as an attribute, but the reachable recipe flow runs UFW commands subject to their idempotence guards without using this attribute as a condition.
- `node['security']['ssh']['disable_root']`: `true`
- `node['security']['ssh']['password_auth']`: `false`

## File Structure

**Recipes:**
```text
cookbooks/nginx-multisite/recipes/default.rb
cookbooks/nginx-multisite/recipes/security.rb
cookbooks/nginx-multisite/recipes/nginx.rb
cookbooks/nginx-multisite/recipes/ssl.rb
cookbooks/nginx-multisite/recipes/sites.rb
```

**Providers:**
```text
```

No custom resource provider is used by the reachable recipe execution flow.

**Templates:**
```text
cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb
cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb
cookbooks/nginx-multisite/templates/default/nginx.conf.erb
cookbooks/nginx-multisite/templates/default/security.conf.erb
cookbooks/nginx-multisite/templates/default/site.conf.erb
```

**Attributes:**
```text
cookbooks/nginx-multisite/attributes/default.rb
```

**Files:**
```text
```

`cookbooks/nginx-multisite/recipes/nginx.rb` declares three `cookbook_file` resources for site landing pages. The corresponding Chef source artifacts must be verified in the cookbook source inventory or replaced during migration:

- `/opt/server/test/index.html` from Chef source expression `#{site_folder}/index.html`, expected site folder `test`
- `/opt/server/ci/index.html` from Chef source expression `#{site_folder}/index.html`, expected site folder `ci`
- `/opt/server/status/index.html` from Chef source expression `#{site_folder}/index.html`, expected site folder `status`

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes the reachable recipes in this exact order:
     1. `nginx-multisite::security`
     2. `nginx-multisite::nginx`
     3. `nginx-multisite::ssl`
     4. `nginx-multisite::sites`
   - The migration must preserve this order so that NGINX is installed before TLS generation and virtual-host configuration.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs the `fail2ban` and `ufw` packages.
   - Enables and starts the `fail2ban` service.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`.
   - Runs idempotence-guarded UFW commands:
     - `ufw --force default deny`
     - `ufw allow ssh`
     - `ufw allow http`
     - `ufw allow https`
     - `ufw --force enable`
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`.
   - Runs `sysctl -p /etc/sysctl.d/99-security.conf` when the sysctl template changes.
   - Updates `/etc/ssh/sshd_config` with `PermitRootLogin no` because `node['security']['ssh']['disable_root']` is `true`.
   - Updates `/etc/ssh/sshd_config` with `PasswordAuthentication no` because `node['security']['ssh']['password_auth']` is `false`.
   - Restarts the Chef service named `ssh` when SSH configuration changes; verify whether the target platform instead uses `sshd`.
   - Detailed Fail2ban jail settings, sysctl values, and firewall-policy effects require inspection of the referenced templates and recipe guards.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`.
   - Enables and starts the `nginx` service.
   - Deploys site document roots and landing pages:
     - **test.cluster.local**
       - Creates `/opt/server/test` recursively with owner/group `www-data:www-data` and mode `0755`.
       - Deploys `/opt/server/test/index.html` with owner/group `www-data:www-data` and mode `0644`.
       - Uses Chef cookbook-file source expression `#{site_folder}/index.html`, with site folder `test`.
     - **ci.cluster.local**
       - Creates `/opt/server/ci` recursively with owner/group `www-data:www-data` and mode `0755`.
       - Deploys `/opt/server/ci/index.html` with owner/group `www-data:www-data` and mode `0644`.
       - Uses Chef cookbook-file source expression `#{site_folder}/index.html`, with site folder `ci`.
     - **status.cluster.local**
       - Creates `/opt/server/status` recursively with owner/group `www-data:www-data` and mode `0755`.
       - Deploys `/opt/server/status/index.html` with owner/group `www-data:www-data` and mode `0644`.
       - Uses Chef cookbook-file source expression `#{site_folder}/index.html`, with site folder `status`.
   - Global NGINX settings, rate limits, TLS settings, logging settings, and security controls require verification from `nginx.conf.erb` and `security.conf.erb`.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs the `openssl` and `ca-certificates` packages.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` with owner/group `root:root` and mode `0755`.
   - Creates `/etc/ssl/private` with owner/group `root:ssl-cert` and mode `0710`.
   - Generates locally managed self-signed X.509 certificates using `openssl req -x509 -nodes -days 365 -newkey rsa:2048`:
     - **test.cluster.local**
       - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
       - Private key: `/etc/ssl/private/test.cluster.local.key`
       - Certificate subject CN: `test.cluster.local`
       - Private-key owner/group: `root:ssl-cert`
       - Private-key mode: `0640`
     - **ci.cluster.local**
       - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
       - Private key: `/etc/ssl/private/ci.cluster.local.key`
       - Certificate subject CN: `ci.cluster.local`
       - Private-key owner/group: `root:ssl-cert`
       - Private-key mode: `0640`
     - **status.cluster.local**
       - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
       - Private key: `/etc/ssl/private/status.cluster.local.key`
       - Certificate subject CN: `status.cluster.local`
       - Private-key owner/group: `root:ssl-cert`
       - Private-key mode: `0640`
   - The exact certificate-generation guard semantics and NGINX notification timing require verification from `cookbooks/nginx-multisite/recipes/ssl.rb`.
   - Generated private keys are sensitive artifacts. They are generated locally on the managed host and do not require operator-supplied secret values.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Renders and enables NGINX virtual-host configurations:
     - **test.cluster.local**
       - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/test.cluster.local` with mode `0644`.
       - Creates `/etc/nginx/sites-enabled/test.cluster.local` as a symbolic link to `/etc/nginx/sites-available/test.cluster.local`.
       - Supplies the template with `server_name` `test.cluster.local`, `document_root` `/opt/server/test`, `ssl_enabled` `true`, `cert_file` `/etc/ssl/certs/test.cluster.local.crt`, and `key_file` `/etc/ssl/private/test.cluster.local.key`.
     - **ci.cluster.local**
       - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/ci.cluster.local` with mode `0644`.
       - Creates `/etc/nginx/sites-enabled/ci.cluster.local` as a symbolic link to `/etc/nginx/sites-available/ci.cluster.local`.
       - Supplies the template with `server_name` `ci.cluster.local`, `document_root` `/opt/server/ci`, `ssl_enabled` `true`, `cert_file` `/etc/ssl/certs/ci.cluster.local.crt`, and `key_file` `/etc/ssl/private/ci.cluster.local.key`.
     - **status.cluster.local**
       - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/status.cluster.local` with mode `0644`.
       - Creates `/etc/nginx/sites-enabled/status.cluster.local` as a symbolic link to `/etc/nginx/sites-available/status.cluster.local`.
       - Supplies the template with `server_name` `status.cluster.local`, `document_root` `/opt/server/status`, `ssl_enabled` `true`, `cert_file` `/etc/ssl/certs/status.cluster.local.crt`, and `key_file` `/etc/ssl/private/status.cluster.local.key`.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - HTTP-to-HTTPS redirect behavior, `ssl http2`, static-file behavior, TLS protocol selection, response headers, gzip settings, denied-path settings, and per-site log directives require verification from `cookbooks/nginx-multisite/templates/default/site.conf.erb`.

## Dependencies

**External cookbook dependencies**: No external cookbook dependency declaration was analyzed. Verify `metadata.rb` before migration.

**System package dependencies**:
- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:
- `nginx` — enabled and started by `cookbooks/nginx-multisite/recipes/nginx.rb`; configuration-change notification behavior requires recipe-property verification.
- `fail2ban` — enabled and started by `cookbooks/nginx-multisite/recipes/security.rb`.
- `ssh` — restarted after SSH directive changes in the Chef recipe; confirm whether the target platform uses `ssh` or `sshd`.

Platform support claims require verification from `metadata.rb`, which was not included in the analyzed files.

## Credentials

**Detection Summary**: 0 externally supplied credentials detected across 6 analyzed recipe and attribute files. Three TLS private-key artifacts are generated locally, one for each configured NGINX site. Template-based secret interpolation has not been assessed.

**Source**:
  - **Provider**: None detected in the analyzed recipes and attributes
  - **URL**: None detected
  - **Path**: No data bag, encrypted data bag, Chef Vault, external secret manager, or externally supplied credential path was identified in the analyzed recipes and attributes. Inspect the listed templates to confirm whether template-based environment-variable or lookup-derived secrets exist.

### Generated TLS Private Keys

- **Variable(s)**:
  - `key_file`
  - `cert_file`
  - `node['nginx']['ssl']['private_key_path']`
  - `node['nginx']['ssl']['certificate_path']`
- **Inputs**:
  - `node['nginx']['ssl']['private_key_path']`: `/etc/ssl/private`
  - `node['nginx']['ssl']['certificate_path']`: `/etc/ssl/certs`
  - Site-name inputs: `test.cluster.local`, `ci.cluster.local`, `status.cluster.local`
  - Certificate validity input: `365` days
  - Key algorithm and size input: RSA `2048`
- **Source file(s)**:
  - Defined: `cookbooks/nginx-multisite/attributes/default.rb`
  - Consumed and generated: `cookbooks/nginx-multisite/recipes/ssl.rb`
  - Referenced by NGINX site configuration: `cookbooks/nginx-multisite/recipes/sites.rb`
- **Current storage**: Locally generated files on the managed host:
  - `/etc/ssl/private/test.cluster.local.key`
  - `/etc/ssl/private/ci.cluster.local.key`
  - `/etc/ssl/private/status.cluster.local.key`
- **Usage context**: Sensitive TLS private keys for the HTTPS virtual hosts. The Chef implementation generates these artifacts locally rather than retrieving them from an external credential provider.
- **Migration handling**: Do not require an operator-supplied credential for equivalent locally generated keys. If replacing the self-signed certificates with organization-issued certificates, retrieve certificate and private-key material from an approved secret manager using Ansible Vault, AAP credentials, or an approved external lookup integration.

## Checks for the Migration

**Files to verify**:

```text
/etc/fail2ban/jail.local
/etc/sysctl.d/99-security.conf
/etc/ssh/sshd_config
/etc/nginx/nginx.conf
/etc/nginx/conf.d/security.conf

/etc/nginx/sites-available/test.cluster.local
/etc/nginx/sites-available/ci.cluster.local
/etc/nginx/sites-available/status.cluster.local

/etc/nginx/sites-enabled/test.cluster.local
/etc/nginx/sites-enabled/ci.cluster.local
/etc/nginx/sites-enabled/status.cluster.local

/opt/server/test/index.html
/opt/server/ci/index.html
/opt/server/status/index.html

/etc/ssl/certs/test.cluster.local.crt
/etc/ssl/certs/ci.cluster.local.crt
/etc/ssl/certs/status.cluster.local.crt

/etc/ssl/private/test.cluster.local.key
/etc/ssl/private/ci.cluster.local.key
/etc/ssl/private/status.cluster.local.key

/var/log/nginx/access.log
/var/log/nginx/error.log
/var/log/nginx/test.cluster.local_access.log
/var/log/nginx/test.cluster.local_error.log
/var/log/nginx/ci.cluster.local_access.log
/var/log/nginx/ci.cluster.local_error.log
/var/log/nginx/status.cluster.local_access.log
/var/log/nginx/status.cluster.local_error.log
```

Per-site NGINX log-file creation and paths require confirmation from the NGINX templates.

**Service endpoints to check**:

- HTTP: port `80`; redirect behavior requires verification from `cookbooks/nginx-multisite/templates/default/site.conf.erb`.
- HTTPS: port `443`; TLS virtual-host behavior requires verification from `cookbooks/nginx-multisite/templates/default/site.conf.erb`.
- SSH: normally port `22`; the recipe runs `ufw allow ssh`.
- No Unix socket or other IPC endpoint is configured by the analyzed recipes.
- No explicit IP-address binding was identified in the analyzed recipes; verify final listen directives in rendered site configurations.

**Templates rendered**:

- `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: **1 time**
- `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: **1 time**
- `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` → `/etc/nginx/nginx.conf`: **1 time**
- `cookbooks/nginx-multisite/templates/default/security.conf.erb` → `/etc/nginx/conf.d/security.conf`: **1 time**
- `cookbooks/nginx-multisite/templates/default/site.conf.erb` → `/etc/nginx/sites-available/test.cluster.local`: **1 time**
- `cookbooks/nginx-multisite/templates/default/site.conf.erb` → `/etc/nginx/sites-available/ci.cluster.local`: **1 time**
- `cookbooks/nginx-multisite/templates/default/site.conf.erb` → `/etc/nginx/sites-available/status.cluster.local`: **1 time**

## Pre-flight checks:

```bash
# Package and service status
systemctl status nginx --no-pager
systemctl status fail2ban --no-pager
systemctl is-enabled nginx
systemctl is-enabled fail2ban

# Validate NGINX configuration.
nginx -t

# Confirm generated security and service configuration files exist.
test -f /etc/fail2ban/jail.local
test -f /etc/sysctl.d/99-security.conf
test -f /etc/ssh/sshd_config
test -f /etc/nginx/nginx.conf
test -f /etc/nginx/conf.d/security.conf

# Confirm SSH hardening. Ensure an existing key-based administrative session is
# available before testing SSH changes.
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config
systemctl status ssh --no-pager || systemctl status sshd --no-pager

# Confirm the firewall is active and permits required services.
ufw status verbose
ufw status | grep -E '22/tcp|80/tcp|443/tcp'

# Confirm Fail2ban is running.
fail2ban-client status

# Confirm sysctl configuration is present and applied.
sysctl -p /etc/sysctl.d/99-security.conf

# Check test.cluster.local configuration, content, TLS artifacts, and endpoint.
test -f /etc/nginx/sites-available/test.cluster.local
test -L /etc/nginx/sites-enabled/test.cluster.local
readlink -f /etc/nginx/sites-enabled/test.cluster.local
test -f /opt/server/test/index.html
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
stat -c '%a %U:%G %n' /etc/ssl/private/test.cluster.local.key
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates
curl -sSI --resolve test.cluster.local:80:127.0.0.1 http://test.cluster.local/
curl -ksSI --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
test -f /var/log/nginx/test.cluster.local_access.log
test -f /var/log/nginx/test.cluster.local_error.log

# Check ci.cluster.local configuration, content, TLS artifacts, and endpoint.
test -f /etc/nginx/sites-available/ci.cluster.local
test -L /etc/nginx/sites-enabled/ci.cluster.local
readlink -f /etc/nginx/sites-enabled/ci.cluster.local
test -f /opt/server/ci/index.html
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
stat -c '%a %U:%G %n' /etc/ssl/private/ci.cluster.local.key
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates
curl -sSI --resolve ci.cluster.local:80:127.0.0.1 http://ci.cluster.local/
curl -ksSI --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
test -f /var/log/nginx/ci.cluster.local_access.log
test -f /var/log/nginx/ci.cluster.local_error.log

# Check status.cluster.local configuration, content, TLS artifacts, and endpoint.
test -f /etc/nginx/sites-available/status.cluster.local
test -L /etc/nginx/sites-enabled/status.cluster.local
readlink -f /etc/nginx/sites-enabled/status.cluster.local
test -f /opt/server/status/index.html
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
stat -c '%a %U:%G %n' /etc/ssl/private/status.cluster.local.key
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates
curl -sSI --resolve status.cluster.local:80:127.0.0.1 http://status.cluster.local/
curl -ksSI --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
test -f /var/log/nginx/status.cluster.local_access.log
test -f /var/log/nginx/status.cluster.local_error.log

# The default NGINX site must be absent.
test ! -e /etc/nginx/sites-enabled/default

# Confirm NGINX listens on the configured ports.
ss -tlnp | grep -E ':(80|443)\b'
lsof -nP -iTCP:80 -sTCP:LISTEN
lsof -nP -iTCP:443 -sTCP:LISTEN

# Review rendered templates to validate template-dependent behavior.
sed -n '1,240p' /etc/fail2ban/jail.local
sed -n '1,240p' /etc/sysctl.d/99-security.conf
sed -n '1,260p' /etc/nginx/nginx.conf
sed -n '1,260p' /etc/nginx/conf.d/security.conf
sed -n '1,260p' /etc/nginx/sites-available/test.cluster.local
sed -n '1,260p' /etc/nginx/sites-available/ci.cluster.local
sed -n '1,260p' /etc/nginx/sites-available/status.cluster.local

# Service and primary logs.
journalctl -u nginx -n 100 --no-pager
journalctl -u fail2ban -n 100 --no-pager
tail -n 100 /var/log/nginx/access.log
tail -n 100 /var/log/nginx/error.log
```