---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures Nginx with three SSL-enabled virtual hosts: `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`. It installs Nginx, OpenSSL, CA certificates, Fail2ban, and UFW; generates locally created self-signed certificates; deploys static web roots and index files; configures HTTP-to-HTTPS redirects, security headers, TLS settings, rate limiting, firewall rules, SSH hardening, and kernel network-security parameters. No external Chef cookbook dependencies or application credentials were detected.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **test.cluster.local**: Static HTTPS virtual host
  - Location/Path: `/opt/server/test`
  - HTTP Port: `80`, redirected to HTTPS
  - HTTPS Port: `443`
  - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
  - Private key: `/etc/ssl/private/test.cluster.local.key`
  - SSL enabled: `true`
  - Source file: `test/index.html`
  - Deployed file: `/opt/server/test/index.html`

- **ci.cluster.local**: Static HTTPS virtual host
  - Location/Path: `/opt/server/ci`
  - HTTP Port: `80`, redirected to HTTPS
  - HTTPS Port: `443`
  - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
  - Private key: `/etc/ssl/private/ci.cluster.local.key`
  - SSL enabled: `true`
  - Source file: `ci/index.html`
  - Deployed file: `/opt/server/ci/index.html`

- **status.cluster.local**: Static HTTPS virtual host
  - Location/Path: `/opt/server/status`
  - HTTP Port: `80`, redirected to HTTPS
  - HTTPS Port: `443`
  - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
  - Private key: `/etc/ssl/private/status.cluster.local.key`
  - SSL enabled: `true`
  - Source file: `status/index.html`
  - Deployed file: `/opt/server/status/index.html`

- **fail2ban**: Host intrusion-prevention service
  - Enabled: `true`
  - Package: `fail2ban`
  - Service: `fail2ban`
  - Configuration: `/etc/fail2ban/jail.local`

- **ufw**: Host firewall
  - Enabled: `true`
  - Package: `ufw`
  - Allowed rules: SSH, HTTP, and HTTPS
  - Default incoming policy: deny

- **ssh**: SSH hardening target
  - Root login disabled: `true`
  - Password authentication disabled: `true`
  - Configuration: `/etc/ssh/sshd_config`
  - Service resource: `ssh`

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

No custom-resource provider is used by the reachable execution flow.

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

No static files are present in the supplied directory listing. The recipes reference these `cookbook_file` sources, which must be supplied separately during the Ansible migration:

- `test/index.html`
- `ci/index.html`
- `status/index.html`

Their repository locations are not provided and must not be inferred.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `service[fail2ban]`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`, notifying a delayed Fail2ban restart.
   - Configures Fail2ban jails:
     - `sshd`: port `ssh`, log `/var/log/auth.log`, `bantime=3600`, `maxretry=3`.
     - `nginx-http-auth`: ports `http,https`, log `/var/log/nginx/*error.log`, `bantime=3600`, `maxretry=3`.
     - `nginx-limit-req`: ports `http,https`, log `/var/log/nginx/*error.log`, `bantime=3600`, `maxretry=10`.
     - `nginx-botsearch`: ports `http,https`, log `/var/log/nginx/*access.log`, `bantime=3600`, `maxretry=2`.
   - Sets the UFW default policy to deny.
   - Allows SSH on TCP `22`, HTTP on TCP `80`, and HTTPS on TCP `443`.
   - Enables UFW.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`, notifying delayed `sysctl -p /etc/sysctl.d/99-security.conf`.
   - Configures reverse-path filtering, redirect handling, source-route blocking, martian logging, ICMP behavior, IPv6 disabling, and TCP SYN-flood protection.
   - Sets `PermitRootLogin no` in `/etc/ssh/sshd_config` when `node['security']['ssh']['disable_root']` is `true`.
   - Sets `PasswordAuthentication no` in `/etc/ssh/sshd_config` when `node['security']['ssh']['password_auth']` is `false`.
   - Defines `service[ssh]` with action `nothing`; SSH is restarted only after either hardening change.
   - Resources: one package resource, two services, two templates, and seven execute resources.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`, notifying delayed Nginx reload.
   - Configures worker user `www-data`, worker processes `auto`, PID `/run/nginx.pid`, worker connections `768`, access and error logs, gzip, and includes for `/etc/nginx/conf.d/*.conf` and `/etc/nginx/sites-enabled/*`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`, notifying delayed Nginx reload.
   - Configures `server_tokens off`, rate-limit zones `login` (`10m`, `10r/m`) and `api` (`10m`, `30r/m`), request body limit `1k`, client and send timeouts of `10` seconds, TLS `1.2` and `1.3`, a shared SSL session cache of `10m`, and an SSL session timeout of `10m`.
   - Enables and starts `service[nginx]`; supports restart, reload, and status.
   - Creates `/opt/server/test`, owned by `www-data:www-data`, mode `0755`, and deploys `test/index.html` to `/opt/server/test/index.html`, owned by `www-data:www-data`, mode `0644`.
   - Creates `/opt/server/ci`, owned by `www-data:www-data`, mode `0755`, and deploys `ci/index.html` to `/opt/server/ci/index.html`, owned by `www-data:www-data`, mode `0644`.
   - Creates `/opt/server/status`, owned by `www-data:www-data`, mode `0755`, and deploys `status/index.html` to `/opt/server/status/index.html`, owned by `www-data:www-data`, mode `0644`.
   - Resources: one package, two templates, one service, three directories, and three `cookbook_file` resources.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates group `ssl-cert`.
   - Creates `/etc/ssl/certs` owned by `root:root`, mode `0755`.
   - Creates `/etc/ssl/private` owned by `root:ssl-cert`, mode `0710`.
   - Generates a 2048-bit RSA, 365-day, self-signed certificate and key for `test.cluster.local` when both files are absent:
     - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
     - Key: `/etc/ssl/private/test.cluster.local.key`
     - Subject common name: `test.cluster.local`
     - Key ownership and mode: `root:ssl-cert`, `0640`
   - Generates a 2048-bit RSA, 365-day, self-signed certificate and key for `ci.cluster.local` when both files are absent:
     - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
     - Key: `/etc/ssl/private/ci.cluster.local.key`
     - Subject common name: `ci.cluster.local`
     - Key ownership and mode: `root:ssl-cert`, `0640`
   - Generates a 2048-bit RSA, 365-day, self-signed certificate and key for `status.cluster.local` when both files are absent:
     - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
     - Key: `/etc/ssl/private/status.cluster.local.key`
     - Subject common name: `status.cluster.local`
     - Key ownership and mode: `root:ssl-cert`, `0640`
   - Uses the subject fields `C=US`, `ST=Example`, `L=Example`, `O=Example Org`, `OU=IT`, and the non-secret email address `admin@example.com`.
   - A newly generated certificate triggers a delayed Nginx reload.
   - Resources: one package, one group, two directories, and three certificate-generation execute resources.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/test.cluster.local` with variables `server_name=test.cluster.local`, `document_root=/opt/server/test`, `ssl_enabled=true`, and the test certificate and key paths.
   - Creates `/etc/nginx/sites-enabled/test.cluster.local` pointing to `/etc/nginx/sites-available/test.cluster.local`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/ci.cluster.local` with variables `server_name=ci.cluster.local`, `document_root=/opt/server/ci`, `ssl_enabled=true`, and the CI certificate and key paths.
   - Creates `/etc/nginx/sites-enabled/ci.cluster.local` pointing to `/etc/nginx/sites-available/ci.cluster.local`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/status.cluster.local` with variables `server_name=status.cluster.local`, `document_root=/opt/server/status`, `ssl_enabled=true`, and the status certificate and key paths.
   - Creates `/etc/nginx/sites-enabled/status.cluster.local` pointing to `/etc/nginx/sites-available/status.cluster.local`.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - Site template and link changes, as well as deletion of the default site, trigger delayed Nginx reloads.
   - Each rendered site listens on port `80` and redirects to `https://$server_name$request_uri`.
   - Each rendered site listens on port `443` with SSL and HTTP/2, uses TLS `1.2` and `1.3`, enables HSTS with `max-age=31536000; includeSubDomains`, serves its configured document root, supports `index.html`, `index.htm`, and `index.php`, returns `404` through `try_files $uri $uri/ =404`, and denies `.htaccess`, `.git`, and `.svn` paths.
   - `test.cluster.local` writes `/var/log/nginx/test.cluster.local_access.log` and `/var/log/nginx/test.cluster.local_error.log`.
   - `ci.cluster.local` writes `/var/log/nginx/ci.cluster.local_access.log` and `/var/log/nginx/ci.cluster.local_error.log`.
   - `status.cluster.local` writes `/var/log/nginx/status.cluster.local_access.log` and `/var/log/nginx/status.cluster.local_error.log`.
   - Resources: three templates, three links, and one file deletion.

## Dependencies

**External cookbook dependencies**: None declared in the supplied metadata.

**System package dependencies**: `nginx`, `openssl`, `ca-certificates`, `fail2ban`, `ufw`.

**Service dependencies**:
- `fail2ban`: enabled and started.
- `nginx`: enabled and started.
- `ssh`: restartable through delayed notifications; not started or enabled by this cookbook.

**Chef/platform support**:
- Ubuntu `>= 18.04`
- CentOS `>= 7.0`
- Chef `>= 16.0`

## Credentials

**Detection Summary**: No operator-supplied credentials or secret-store integrations detected. Three TLS private keys are generated locally during execution.

**Source**:
  - **Provider**: None detected
  - **URL**: None detected
  - **Path**: None detected

### Locally Generated TLS Private Keys
- **Variable(s)**: No credential variables; certificate and key paths are site attributes.
- **Inputs**: `ssl_enabled=true`, site names, certificate paths, and key paths. The generated artifacts are not operator-supplied credentials.
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/ssl.rb`; consumed by `cookbooks/nginx-multisite/recipes/sites.rb` and `cookbooks/nginx-multisite/templates/default/site.conf.erb`.
- **Current storage**: Locally generated filesystem keys under `/etc/ssl/private`, owned by `root:ssl-cert` with mode `0640`.
- **Usage context**: Nginx TLS configuration for `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`.

No data bag, encrypted data bag, Chef Vault, CyberArk, Conjur, Vault, secret environment variable, password, API key, database credential, or embedded connection string was detected. The certificate subject email `admin@example.com` is non-secret.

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
- `/etc/nginx/sites-enabled/default` should be absent
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/status.cluster.local.key`
- `/opt/server/test/index.html`
- `/opt/server/ci/index.html`
- `/opt/server/status/index.html`
- `/var/log/nginx/access.log`
- `/var/log/nginx/error.log`
- `/var/log/nginx/test.cluster.local_access.log`
- `/var/log/nginx/test.cluster.local_error.log`
- `/var/log/nginx/ci.cluster.local_access.log`
- `/var/log/nginx/ci.cluster.local_error.log`
- `/var/log/nginx/status.cluster.local_access.log`
- `/var/log/nginx/status.cluster.local_error.log`

**Service endpoints to check**:
- `test.cluster.local`: HTTP TCP `80`, HTTPS TCP `443`
- `ci.cluster.local`: HTTP TCP `80`, HTTPS TCP `443`
- `status.cluster.local`: HTTP TCP `80`, HTTPS TCP `443`
- SSH: TCP `22`
- No Unix socket is configured.
- Nginx uses the default listen behavior on applicable interfaces.

**Templates rendered**:
- `fail2ban.jail.local.erb`: 1 render
- `nginx.conf.erb`: 1 render
- `security.conf.erb`: 1 render
- `sysctl-security.conf.erb`: 1 render
- `site.conf.erb`: 3 renders:
  - `/etc/nginx/sites-available/test.cluster.local`
  - `/etc/nginx/sites-available/ci.cluster.local`
  - `/etc/nginx/sites-available/status.cluster.local`

## Pre-flight checks:
```bash
# Package and service status
dpkg -l nginx openssl ca-certificates fail2ban ufw 2>/dev/null || \
rpm -q nginx openssl ca-certificates fail2ban ufw

systemctl status nginx
systemctl status fail2ban
systemctl status ssh

# Configuration validation
nginx -t
sshd -t
nginx -T | grep -E 'test\.cluster\.local|ci\.cluster\.local|status\.cluster\.local|listen 80|listen 443'

# Main and security configuration
grep -E 'worker_processes|worker_connections|access_log|error_log|gzip on' \
  /etc/nginx/nginx.conf
grep -E 'server_tokens|limit_req_zone|client_max_body_size|ssl_protocols|ssl_session_cache' \
  /etc/nginx/conf.d/security.conf

# test.cluster.local
test -d /opt/server/test
test -f /opt/server/test/index.html
test -f /etc/nginx/sites-available/test.cluster.local
test -L /etc/nginx/sites-enabled/test.cluster.local
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I -H 'Host: test.cluster.local' https://127.0.0.1/
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates
stat -c '%U:%G %a %n' /opt/server/test/index.html \
  /etc/ssl/certs/test.cluster.local.crt /etc/ssl/private/test.cluster.local.key

# ci.cluster.local
test -d /opt/server/ci
test -f /opt/server/ci/index.html
test -f /etc/nginx/sites-available/ci.cluster.local
test -L /etc/nginx/sites-enabled/ci.cluster.local
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I -H 'Host: ci.cluster.local' https://127.0.0.1/
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates
stat -c '%U:%G %a %n' /opt/server/ci/index.html \
  /etc/ssl/certs/ci.cluster.local.crt /etc/ssl/private/ci.cluster.local.key

# status.cluster.local
test -d /opt/server/status
test -f /opt/server/status/index.html
test -f /etc/nginx/sites-available/status.cluster.local
test -L /etc/nginx/sites-enabled/status.cluster.local
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I -H 'Host: status.cluster.local' https://127.0.0.1/
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates
stat -c '%U:%G %a %n' /opt/server/status/index.html \
  /etc/ssl/certs/status.cluster.local.crt /etc/ssl/private/status.cluster.local.key

# Port and TLS checks
ss -tlnp | grep -E ':(80|443)\b'
for site in test.cluster.local ci.cluster.local status.cluster.local; do
  openssl s_client -connect 127.0.0.1:443 -servername "$site" \
    </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
done

# Firewall
ufw status verbose
ufw status | grep '22/tcp'
ufw status | grep '80/tcp'
ufw status | grep '443/tcp'

# Fail2ban
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch
grep -E '^\[(sshd|nginx-http-auth|nginx-limit-req|nginx-botsearch)\]|^enabled|^port|^logpath|^maxretry' \
  /etc/fail2ban/jail.local

# SSH hardening
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config
systemctl is-active ssh

# Kernel security
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv6.conf.all.accept_redirects
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv4.tcp_max_syn_backlog
sysctl net.ipv6.conf.all.disable_ipv6
grep -E 'rp_filter|accept_redirects|send_redirects|accept_source_route|log_martians|icmp_echo_ignore|disable_ipv6|tcp_syncookies|tcp_max_syn_backlog' \
  /etc/sysctl.d/99-security.conf

# Logs
tail -n 50 /var/log/nginx/access.log
tail -n 50 /var/log/nginx/error.log
tail -n 50 /var/log/nginx/test.cluster.local_access.log
tail -n 50 /var/log/nginx/test.cluster.local_error.log
tail -n 50 /var/log/nginx/ci.cluster.local_access.log
tail -n 50 /var/log/nginx/ci.cluster.local_error.log
tail -n 50 /var/log/nginx/status.cluster.local_access.log
tail -n 50 /var/log/nginx/status.cluster.local_error.log
journalctl -u nginx --since '-10 minutes'
journalctl -u fail2ban --since '-10 minutes'
```

Expected site behavior:

- `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local` return an HTTP `301` redirect from port `80` to HTTPS.
- HTTPS serves the corresponding deployed index file.
- Each certificate subject contains its exact site common name.
- Each private key is owned by `root:ssl-cert` with mode `0640`.
- UFW is active with default incoming policy `deny` and allows TCP ports `22`, `80`, and `443`.
- Fail2ban exposes the `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch` jails.
