---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook installs and configures Nginx as a multi-site HTTPS web server on Ubuntu 18.04+ or CentOS 7+, serving `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`. It creates site document roots and index files, generates locally created self-signed 2048-bit RSA certificates valid for 365 days, configures HTTP-to-HTTPS redirects, security headers, rate limits, and site-specific logging, and applies host security controls using Fail2ban, UFW, SSH hardening, and sysctl settings.

## Service Type and Instances

**Service Type**: Web Server

**Supported platforms**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

**Configured Instances**:

- **test.cluster.local**: Static HTTPS site
  - Location/Path: `/opt/server/test`
  - HTTP endpoint: port `80`
  - HTTPS endpoint: port `443`
  - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
  - Private key: `/etc/ssl/private/test.cluster.local.key`
  - Source index file: `test/index.html`
  - Access log: `/var/log/nginx/test.cluster.local_access.log`
  - Error log: `/var/log/nginx/test.cluster.local_error.log`
  - Key Config: HTTP redirects to HTTPS; HTTPS serves static content from `/opt/server/test`

- **ci.cluster.local**: Static HTTPS site
  - Location/Path: `/opt/server/ci`
  - HTTP endpoint: port `80`
  - HTTPS endpoint: port `443`
  - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
  - Private key: `/etc/ssl/private/ci.cluster.local.key`
  - Source index file: `ci/index.html`
  - Access log: `/var/log/nginx/ci.cluster.local_access.log`
  - Error log: `/var/log/nginx/ci.cluster.local_error.log`
  - Key Config: HTTP redirects to HTTPS; HTTPS serves static content from `/opt/server/ci`

- **status.cluster.local**: Static HTTPS site
  - Location/Path: `/opt/server/status`
  - HTTP endpoint: port `80`
  - HTTPS endpoint: port `443`
  - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
  - Private key: `/etc/ssl/private/status.cluster.local.key`
  - Source index file: `status/index.html`
  - Access log: `/var/log/nginx/status.cluster.local_access.log`
  - Error log: `/var/log/nginx/status.cluster.local_error.log`
  - Key Config: HTTP redirects to HTTPS; HTTPS serves static content from `/opt/server/status`

**Security components**:

- **fail2ban**: Installed, enabled, started, and configured at `/etc/fail2ban/jail.local`
- **ufw**: Installed with default-deny incoming policy; allows SSH, HTTP, and HTTPS
- **ssh**: Root login disabled and password authentication disabled; restarted only when SSH configuration changes

## File Structure

The following files are used by the selected cookbook's reachable execution flow.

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

No provider is used by the reachable execution flow. The analyzed `resources/lineinfile.rb` custom resource is not invoked by these recipes.

**Templates:**
```text
cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb
cookbooks/nginx-multisite/templates/default/nginx.conf.erb
cookbooks/nginx-multisite/templates/default/security.conf.erb
cookbooks/nginx-multisite/templates/default/site.conf.erb
cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb
```

**Attributes:**
```text
cookbooks/nginx-multisite/attributes/default.rb
```

**Files:**
```text
```

No static file is listed in the supplied cookbook directory listing. The recipes reference `test/index.html`, `ci/index.html`, and `status/index.html`; verify that these source files are supplied separately before implementing the Ansible role.

## Module Explanation

The cookbook performs operations in this order:

1. `default`
2. `security`
3. `nginx`
4. `ssl`
5. `sites`

### 1. Default recipe (`cookbooks/nginx-multisite/recipes/default.rb`)

- Includes `cookbooks/nginx-multisite/recipes/security.rb`
- Includes `cookbooks/nginx-multisite/recipes/nginx.rb`
- Includes `cookbooks/nginx-multisite/recipes/ssl.rb`
- Includes `cookbooks/nginx-multisite/recipes/sites.rb`
- Ansible execution must preserve this dependency order.

### 2. Security recipe (`cookbooks/nginx-multisite/recipes/security.rb`)

- Installs `fail2ban` and `ufw`.
- Enables and starts `fail2ban`.
- Renders `/etc/fail2ban/jail.local` from `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb`.
- Configures:
  - Default ban time: `3600` seconds
  - Default find time: `600` seconds
  - Maximum retries: `3`
  - Backend: `auto`
  - Enabled jails: `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch`
  - SSH log: `/var/log/auth.log`
  - SSH port: `ssh`
  - HTTP authentication and rate-limit ports: `http`, `https`
- Sets UFW default incoming policy to deny.
- Allows SSH `22/tcp`, HTTP `80/tcp`, and HTTPS `443/tcp`.
- Enables UFW.
- Renders `/etc/sysctl.d/99-security.conf` from `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb`.
- Applies reverse-path filtering, redirect and source-route protections, martian logging, ICMP protections, IPv6 disabling, TCP SYN-cookie settings, and backlog settings.
- Reloads sysctl only when the sysctl template changes.
- When enabled by `security.ssh.disable_root: true`, sets `PermitRootLogin no`.
- When `security.ssh.password_auth: false`, sets `PasswordAuthentication no`.
- Restarts SSH only when either SSH setting changes.
- Ansible resources should use package, template, UFW, replace or lineinfile, and handlers for Fail2ban restart, sysctl reload, and SSH restart.

### 3. Nginx recipe (`cookbooks/nginx-multisite/recipes/nginx.rb`)

- Installs the `nginx` package.
- Renders `/etc/nginx/nginx.conf` from `cookbooks/nginx-multisite/templates/default/nginx.conf.erb`.
- Configures:
  - Worker user: `www-data`
  - Worker processes: `auto`
  - PID file: `/run/nginx.pid`
  - Worker connections: `768`
  - `sendfile on`
  - `tcp_nopush on`
  - `tcp_nodelay on`
  - Keepalive timeout: `65`
  - Global access and error logs
  - Gzip
  - Includes for `/etc/nginx/conf.d/*.conf` and `/etc/nginx/sites-enabled/*`
- Renders `/etc/nginx/conf.d/security.conf` from `cookbooks/nginx-multisite/templates/default/security.conf.erb`.
- Configures hidden Nginx version information, `login` and `api` rate-limit zones, a `1k` request-body limit, ten-second client and send timeouts, TLS 1.2 and 1.3, SSL session caching, an explicit RSA cipher list, and server cipher preference.
- Enables and starts the `nginx` service.
- Reloads Nginx after configuration changes.

**Expanded site resources**:

- **test.cluster.local**
  - Creates `/opt/server/test` owned by `www-data:www-data`, mode `0755`.
  - Installs `test/index.html` at `/opt/server/test/index.html`, owned by `www-data:www-data`, mode `0644`.

- **ci.cluster.local**
  - Creates `/opt/server/ci` owned by `www-data:www-data`, mode `0755`.
  - Installs `ci/index.html` at `/opt/server/ci/index.html`, owned by `www-data:www-data`, mode `0644`.

- **status.cluster.local**
  - Creates `/opt/server/status` owned by `www-data:www-data`, mode `0755`.
  - Installs `status/index.html` at `/opt/server/status/index.html`, owned by `www-data:www-data`, mode `0644`.

### 4. SSL recipe (`cookbooks/nginx-multisite/recipes/ssl.rb`)

- Installs `openssl` and `ca-certificates`.
- Creates the `ssl-cert` group.
- Creates `/etc/ssl/certs` owned by `root:root`, mode `0755`.
- Creates `/etc/ssl/private` owned by `root:ssl-cert`, mode `0710`.
- Generates locally created self-signed RSA 2048-bit certificates valid for 365 days.
- Generated private keys are not operator-supplied credentials and do not require external secret retrieval.
- Generated key files are owned by `root:ssl-cert` with mode `0640`.
- Certificate metadata uses the site hostname as the common name and `admin@example.com` as the email subject value.

**Expanded certificate resources**:

- **test.cluster.local**
  - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
  - Private key: `/etc/ssl/private/test.cluster.local.key`
  - Resource: `execute[generate-ssl-cert-test.cluster.local]`

- **ci.cluster.local**
  - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
  - Private key: `/etc/ssl/private/ci.cluster.local.key`
  - Resource: `execute[generate-ssl-cert-ci.cluster.local]`

- **status.cluster.local**
  - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
  - Private key: `/etc/ssl/private/status.cluster.local.key`
  - Resource: `execute[generate-ssl-cert-status.cluster.local]`

Certificate generation is skipped when the corresponding certificate and key already exist. Certificate changes trigger a delayed Nginx reload. Production deployments should replace these development certificates with an approved certificate-management process.

### 5. Sites recipe (`cookbooks/nginx-multisite/recipes/sites.rb`)

- Renders one virtual-host configuration per site from `cookbooks/nginx-multisite/templates/default/site.conf.erb`.
- Creates one enabled-site link per site.
- Removes `/etc/nginx/sites-enabled/default`.
- Reloads Nginx after virtual-host, link, or default-site changes.

**Expanded virtual-host resources**:

- **test.cluster.local**
  - Renders `/etc/nginx/sites-available/test.cluster.local`.
  - Links `/etc/nginx/sites-enabled/test.cluster.local` to `/etc/nginx/sites-available/test.cluster.local`.
  - Uses document root `/opt/server/test`.
  - Uses certificate `/etc/ssl/certs/test.cluster.local.crt`.
  - Uses key `/etc/ssl/private/test.cluster.local.key`.

- **ci.cluster.local**
  - Renders `/etc/nginx/sites-available/ci.cluster.local`.
  - Links `/etc/nginx/sites-enabled/ci.cluster.local` to `/etc/nginx/sites-available/ci.cluster.local`.
  - Uses document root `/opt/server/ci`.
  - Uses certificate `/etc/ssl/certs/ci.cluster.local.crt`.
  - Uses key `/etc/ssl/private/ci.cluster.local.key`.

- **status.cluster.local**
  - Renders `/etc/nginx/sites-available/status.cluster.local`.
  - Links `/etc/nginx/sites-enabled/status.cluster.local` to `/etc/nginx/sites-available/status.cluster.local`.
  - Uses document root `/opt/server/status`.
  - Uses certificate `/etc/ssl/certs/status.cluster.local.crt`.
  - Uses key `/etc/ssl/private/status.cluster.local.key`.

Each virtual host provides:

- HTTP listener on port `80`
- HTTP-to-HTTPS redirect
- HTTPS listener on port `443` with HTTP/2
- TLS versions `TLSv1.2` and `TLSv1.3`
- HSTS with `max-age=31536000` and `includeSubDomains`
- Security headers
- Gzip compression
- `try_files $uri $uri/ =404`
- Denial of `.htaccess`, `.git`, and `.svn` paths
- Site-specific access and error logs

## Dependencies

**External cookbook dependencies**: None declared in the supplied metadata.

**System package dependencies**:

- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `nginx`: enabled and started; reloaded after Nginx, virtual-host, link, or certificate changes
- `fail2ban`: enabled and started; restarted after `/etc/fail2ban/jail.local` changes
- `ssh`: restarted only after SSH hardening changes

**Network dependencies**:

- `22/tcp`: SSH
- `80/tcp`: HTTP
- `443/tcp`: HTTPS

## Credentials

**Detection Summary**: 0 externally supplied credentials detected across the reachable execution flow.

**Source**:
  - **Provider**: None detected
  - **URL**: None detected
  - **Path**: None detected

No application passwords, API tokens, data bags, Chef Vault items, CyberArk references, Conjur references, secret-manager integrations, embedded database credentials, environment-variable secret references, or hardcoded authentication secrets were detected.

### Locally generated SSL private keys

- **Variable(s)**: Certificate and key paths are site-derived configuration values.
- **Inputs**: Site names and SSL-enabled flags from the configured site collection; certificate paths and key paths listed in the SSL and sites recipes.
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/ssl.rb`, `cookbooks/nginx-multisite/recipes/sites.rb`, `cookbooks/nginx-multisite/attributes/default.rb`
- **Current storage**: Locally generated files under `/etc/ssl/certs` and `/etc/ssl/private`
- **Usage context**: Nginx HTTPS termination for `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`
- **Origin**: Generated locally during execution; no operator-supplied credential or external secret provider is required.
- **Permissions**: Owner `root`, group `ssl-cert`, mode `0640` for private keys

## Checks for the Migration

**Files to verify**:

- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-enabled/default` should not exist
- `/opt/server/test`
- `/opt/server/test/index.html`
- `/opt/server/ci`
- `/opt/server/ci/index.html`
- `/opt/server/status`
- `/opt/server/status/index.html`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/var/log/nginx/access.log`
- `/var/log/nginx/error.log`
- `/var/log/nginx/test.cluster.local_access.log`
- `/var/log/nginx/test.cluster.local_error.log`
- `/var/log/nginx/ci.cluster.local_access.log`
- `/var/log/nginx/ci.cluster.local_error.log`
- `/var/log/nginx/status.cluster.local_access.log`
- `/var/log/nginx/status.cluster.local_error.log`
- `/var/log/auth.log`

**Service endpoints to check**:

- `test.cluster.local`: HTTP `80`, HTTPS `443`
- `ci.cluster.local`: HTTP `80`, HTTPS `443`
- `status.cluster.local`: HTTP `80`, HTTPS `443`
- SSH: `22/tcp`
- No Unix socket is configured.
- Nginx listens on `80` and `443`.

**Templates rendered**:

- `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb`: 1 render
- `cookbooks/nginx-multisite/templates/default/nginx.conf.erb`: 1 render
- `cookbooks/nginx-multisite/templates/default/security.conf.erb`: 1 render
- `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb`: 1 render
- `cookbooks/nginx-multisite/templates/default/site.conf.erb`: 3 renders
  - `/etc/nginx/sites-available/test.cluster.local`
  - `/etc/nginx/sites-available/ci.cluster.local`
  - `/etc/nginx/sites-available/status.cluster.local`

## Pre-flight checks:

```bash
# Service status
systemctl status nginx
systemctl status fail2ban
systemctl status ssh

# Expected: nginx and fail2ban are enabled and active; ssh is active.

# Configuration validation
nginx -t
nginx -T | grep -E 'test.cluster.local|ci.cluster.local|status.cluster.local'
nginx -T | grep -E 'listen 80|listen 443 ssl http2'

# Site-specific HTTP and HTTPS checks
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
curl -k -s --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/ | grep -E 'test|html'
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates
test -f /opt/server/test/index.html
stat -c '%A %U %G' /etc/ssl/private/test.cluster.local.key

curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
curl -k -s --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/ | grep -E 'ci|html'
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates
test -f /opt/server/ci/index.html
stat -c '%A %U %G' /etc/ssl/private/ci.cluster.local.key

curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
curl -k -s --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/ | grep -E 'status|html'
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates
test -f /opt/server/status/index.html
stat -c '%A %U %G' /etc/ssl/private/status.cluster.local.key

# Expected for each named site:
# HTTP returns 301, HTTPS returns 200, the certificate CN matches the hostname,
# the index file exists, and the private key is root-owned, group ssl-cert,
# with mode 0640.

# Security configuration
ufw status verbose
ufw status | grep '22/tcp'
ufw status | grep '80/tcp'
ufw status | grep '443/tcp'
grep -E 'PermitRootLogin|PasswordAuthentication' /etc/ssh/sshd_config
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv6.conf.all.disable_ipv6
sysctl net.ipv4.tcp_syncookies

# Expected: UFW is active with default deny; ports 22, 80, and 443 are allowed;
# SSH root login and password authentication are disabled; required sysctl
# protections are enabled.

# Fail2ban
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# Network listening checks
ss -tlnp | grep ':22'
ss -tlnp | grep ':80'
ss -tlnp | grep ':443'

# Log checks
tail -n 50 /var/log/nginx/access.log
tail -n 50 /var/log/nginx/error.log
tail -n 50 /var/log/nginx/test.cluster.local_access.log
tail -n 50 /var/log/nginx/test.cluster.local_error.log
tail -n 50 /var/log/nginx/ci.cluster.local_access.log
tail -n 50 /var/log/nginx/ci.cluster.local_error.log
tail -n 50 /var/log/nginx/status.cluster.local_access.log
tail -n 50 /var/log/nginx/status.cluster.local_error.log
tail -n 50 /var/log/auth.log
journalctl -u nginx --no-pager -n 50
journalctl -u fail2ban --no-pager -n 50
```

