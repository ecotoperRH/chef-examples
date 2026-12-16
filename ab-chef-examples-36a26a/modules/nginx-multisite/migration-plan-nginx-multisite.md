---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: `nginx-multisite` configures an NGINX web server hosting three SSL-enabled static virtual hosts: `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`. It installs and configures NGINX, deploys static content, generates self-signed TLS certificates, redirects HTTP to HTTPS, applies NGINX and kernel hardening, enables UFW for SSH/HTTP/HTTPS, configures Fail2ban, and disables SSH root and password authentication.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:
- **test.cluster.local**: SSL-enabled static website.
  - Location/Path: `/opt/server/test`; static file `/opt/server/test/index.html`
  - Port/Socket: HTTP `80` redirects to HTTPS; HTTPS `443`
  - Key Config: Certificate `/etc/ssl/certs/test.cluster.local.crt`; key `/etc/ssl/private/test.cluster.local.key`; logs `/var/log/nginx/test.cluster.local_access.log` and `/var/log/nginx/test.cluster.local_error.log`; `ssl_enabled: true`.

- **ci.cluster.local**: SSL-enabled static website.
  - Location/Path: `/opt/server/ci`; static file `/opt/server/ci/index.html`
  - Port/Socket: HTTP `80` redirects to HTTPS; HTTPS `443`
  - Key Config: Certificate `/etc/ssl/certs/ci.cluster.local.crt`; key `/etc/ssl/private/ci.cluster.local.key`; logs `/var/log/nginx/ci.cluster.local_access.log` and `/var/log/nginx/ci.cluster.local_error.log`; `ssl_enabled: true`.

- **status.cluster.local**: SSL-enabled static website.
  - Location/Path: `/opt/server/status`; static file `/opt/server/status/index.html`
  - Port/Socket: HTTP `80` redirects to HTTPS; HTTPS `443`
  - Key Config: Certificate `/etc/ssl/certs/status.cluster.local.crt`; key `/etc/ssl/private/status.cluster.local.key`; logs `/var/log/nginx/status.cluster.local_access.log` and `/var/log/nginx/status.cluster.local_error.log`; `ssl_enabled: true`.

- **Fail2ban**: Enabled and started; protects `sshd`, NGINX HTTP authentication, request-rate, and bot-search filters.
  - Location/Path: `/etc/fail2ban/jail.local`
  - Port/Socket: Monitors SSH and NGINX log files.
  - Key Config: `bantime 3600`, `findtime 600`, default `maxretry 3`.

- **UFW**: Enabled default-deny firewall.
  - Location/Path: UFW ruleset.
  - Port/Socket: Allows TCP `22`, `80`, and `443`.
  - Key Config: Default incoming policy is deny.

## File Structure

**Recipes:**
```text
recipes/default.rb
recipes/security.rb
recipes/nginx.rb
recipes/ssl.rb
recipes/sites.rb
```

**Providers:**
```text
```

**Templates:**
```text
templates/default/fail2ban.jail.local.erb
templates/default/nginx.conf.erb
templates/default/security.conf.erb
templates/default/sysctl-security.conf.erb
templates/default/site.conf.erb
```

**Attributes:**
```text
attributes/default.rb
```

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - Resources used: four `include_recipe` resources.
   - Execution order ensures host security is applied first, NGINX is available before certificates and site configuration are managed, certificates exist before vhosts reference them, and sites are enabled last.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs the `fail2ban` and `ufw` packages.
   - Enables and starts the `fail2ban` service.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`; changes notify a delayed Fail2ban restart.
   - Configures Fail2ban global settings: ban time `3600`, find time `600`, and maximum retries `3`.
   - Enables the `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch` jails. The NGINX rate-limit jail uses maximum retries `10`; the bot-search jail uses maximum retries `2`.
   - Sets the UFW default policy with `ufw --force default deny`.
   - Allows SSH with `ufw allow ssh`, HTTP with `ufw allow http`, and HTTPS with `ufw allow https`.
   - Enables UFW with `ufw --force enable`.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`; changes notify delayed execution of `sysctl -p /etc/sysctl.d/99-security.conf`.
   - Applies kernel hardening including reverse-path filtering, disabled ICMP redirects and source routing, martian logging, ignored ICMP echo requests, disabled IPv6, TCP SYN cookies, TCP SYN backlog `2048`, TCP SYN-ACK retries `2`, and TCP SYN retries `5`.
   - Sets `PermitRootLogin no` in `/etc/ssh/sshd_config` because `security.ssh.disable_root` is `true`.
   - Sets `PasswordAuthentication no` in `/etc/ssh/sshd_config` because `security.ssh.password_auth` is `false`.
   - SSH configuration changes notify a delayed restart of the `ssh` service.
   - Resources used: package, service, template, and execute resources.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`; changes notify a delayed NGINX reload.
   - Configures NGINX with user `www-data`, `worker_processes auto`, PID `/run/nginx.pid`, `worker_connections 768`, `keepalive_timeout 65`, gzip, global logs at `/var/log/nginx/access.log` and `/var/log/nginx/error.log`, and includes for `/etc/nginx/conf.d/*.conf` and `/etc/nginx/sites-enabled/*`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`; changes notify a delayed NGINX reload.
   - Configures `server_tokens off`, login and API rate-limit zones, client buffers, `client_max_body_size 1k`, request timeouts of `10` seconds, TLS 1.2/TLS 1.3, a shared TLS session cache, and a TLS session timeout of `10m`.
   - Enables and starts the `nginx` service.
   - Iterations:
     - **test.cluster.local**: Creates `/opt/server/test` as `www-data:www-data`, mode `0755`, recursively; deploys `test/index.html` to `/opt/server/test/index.html` as `www-data:www-data`, mode `0644`.
     - **ci.cluster.local**: Creates `/opt/server/ci` as `www-data:www-data`, mode `0755`, recursively; deploys `ci/index.html` to `/opt/server/ci/index.html` as `www-data:www-data`, mode `0644`.
     - **status.cluster.local**: Creates `/opt/server/status` as `www-data:www-data`, mode `0755`, recursively; deploys `status/index.html` to `/opt/server/status/index.html` as `www-data:www-data`, mode `0644`.
   - Resources used: package, template, service, directory, and cookbook file resources.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs the `openssl` and `ca-certificates` packages.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` as `root:root`, mode `0755`.
   - Creates `/etc/ssl/private` as `root:ssl-cert`, mode `0710`.
   - Iterations:
     - **test.cluster.local**: Generates a self-signed RSA 2048-bit certificate valid for 365 days at `/etc/ssl/certs/test.cluster.local.crt` and private key `/etc/ssl/private/test.cluster.local.key` when they do not exist. Certificate subject is `/C=US/ST=Example/L=Example/O=Example Org/OU=IT/CN=test.cluster.local/emailAddress=admin@example.com`. The key is `root:ssl-cert`, mode `0640`.
     - **ci.cluster.local**: Generates a self-signed RSA 2048-bit certificate valid for 365 days at `/etc/ssl/certs/ci.cluster.local.crt` and private key `/etc/ssl/private/ci.cluster.local.key` when they do not exist. Certificate subject is `/C=US/ST=Example/L=Example/O=Example Org/OU=IT/CN=ci.cluster.local/emailAddress=admin@example.com`. The key is `root:ssl-cert`, mode `0640`.
     - **status.cluster.local**: Generates a self-signed RSA 2048-bit certificate valid for 365 days at `/etc/ssl/certs/status.cluster.local.crt` and private key `/etc/ssl/private/status.cluster.local.key` when they do not exist. Certificate subject is `/C=US/ST=Example/L=Example/O=Example Org/OU=IT/CN=status.cluster.local/emailAddress=admin@example.com`. The key is `root:ssl-cert`, mode `0640`.
   - Certificate or private-key generation notifies a delayed NGINX reload.
   - Resources used: package, group, directory, and execute resources.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Iterations:
     - **test.cluster.local**: Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/test.cluster.local`, mode `0644`, using server name `test.cluster.local`, document root `/opt/server/test`, certificate `/etc/ssl/certs/test.cluster.local.crt`, and key `/etc/ssl/private/test.cluster.local.key`. Creates `/etc/nginx/sites-enabled/test.cluster.local` pointing to `/etc/nginx/sites-available/test.cluster.local`.
     - **ci.cluster.local**: Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/ci.cluster.local`, mode `0644`, using server name `ci.cluster.local`, document root `/opt/server/ci`, certificate `/etc/ssl/certs/ci.cluster.local.crt`, and key `/etc/ssl/private/ci.cluster.local.key`. Creates `/etc/nginx/sites-enabled/ci.cluster.local` pointing to `/etc/nginx/sites-available/ci.cluster.local`.
     - **status.cluster.local**: Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/status.cluster.local`, mode `0644`, using server name `status.cluster.local`, document root `/opt/server/status`, certificate `/etc/ssl/certs/status.cluster.local.crt`, and key `/etc/ssl/private/status.cluster.local.key`. Creates `/etc/nginx/sites-enabled/status.cluster.local` pointing to `/etc/nginx/sites-available/status.cluster.local`.
   - Template and symlink changes notify a delayed NGINX reload.
   - Deletes `/etc/nginx/sites-enabled/default`; deletion notifies a delayed NGINX reload.
   - Each site defines an HTTP virtual host on port `80` returning `301 https://$server_name$request_uri` and an HTTPS virtual host on port `443` using `ssl http2`.
   - Each HTTPS virtual host enables TLS 1.2 and TLS 1.3, HSTS, security headers, static-file handling with `try_files $uri $uri/ =404`, and denial of `.htaccess`, `.git`, and `.svn` files.
   - Resources used: template, link, and file resources.

## Dependencies

**External cookbook dependencies**: None declared in `metadata.rb`.

**System package dependencies**: `nginx`, `fail2ban`, `ufw`, `openssl`, `ca-certificates`.

**Service dependencies**:
- `nginx`: Enabled and started; reload after NGINX configuration, certificates, virtual-host configuration, site symlink, or default-site changes.
- `fail2ban`: Enabled and started; restart after `/etc/fail2ban/jail.local` changes.
- `ssh`: Restart after SSH authentication-policy changes.

The cookbook supports Ubuntu `>= 18.04` and CentOS `>= 7.0`. UFW, the `www-data` account, the NGINX `sites-available` layout, and the `ssh` service name are Debian/Ubuntu conventions; validate equivalent packages, service names, NGINX include paths, web-service accounts, and firewall implementation before migration to CentOS.

## Credentials

**Detection Summary**: Three sensitive TLS private keys are generated locally across two recipe files.

**Source**:
  - **Provider**: Internal / locally generated self-signed TLS material
  - **URL**: None
  - **Path**: `/etc/ssl/private`

### TLS Private Keys for NGINX Sites
- **Variable(s)**: `key_file`, `/etc/ssl/private/test.cluster.local.key`, `/etc/ssl/private/ci.cluster.local.key`, `/etc/ssl/private/status.cluster.local.key`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/ssl.rb`, `cookbooks/nginx-multisite/recipes/sites.rb`
- **Current storage**: Generated locally by `openssl` and stored on the managed node.
- **Usage context**: NGINX TLS private keys for `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`.
- **Protection applied by Chef**: `/etc/ssl/private` is `root:ssl-cert`, mode `0710`; each private key is `root:ssl-cert`, mode `0640`.

No passwords, API keys, tokens, Chef data bags, encrypted data bags, Chef Vault items, external secret-manager references, or environment-sourced secrets were detected. The certificate subject email address `admin@example.com` is informational and not an authentication credential.

## Checks for the Migration

**Files to verify**:
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/opt/server/test/index.html`
- `/opt/server/ci/index.html`
- `/opt/server/status/index.html`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/private/status.cluster.local.key`
- `/var/log/nginx/access.log`
- `/var/log/nginx/error.log`
- `/var/log/nginx/test.cluster.local_access.log`
- `/var/log/nginx/test.cluster.local_error.log`
- `/var/log/nginx/ci.cluster.local_access.log`
- `/var/log/nginx/ci.cluster.local_error.log`
- `/var/log/nginx/status.cluster.local_access.log`
- `/var/log/nginx/status.cluster.local_error.log`

**Service endpoints to check**:
- SSH: TCP `22`, allowed by UFW.
- HTTP: TCP `80`; `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local` must redirect to HTTPS.
- HTTPS: TCP `443`; `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local` must serve their configured content.
- Unix sockets: None configured.
- NGINX listens without configured IP address restrictions.

**Templates rendered**:
- `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`: 1 render.
- `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`: 1 render.
- `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`: 1 render.
- `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`: 1 render.
- `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/test.cluster.local`, `/etc/nginx/sites-available/ci.cluster.local`, and `/etc/nginx/sites-available/status.cluster.local`: 3 renders.

## Pre-flight checks:
```bash
# Installed packages
dpkg -s nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
rpm -q nginx fail2ban openssl ca-certificates

# Services
systemctl status nginx --no-pager
systemctl status fail2ban --no-pager
systemctl status ssh --no-pager
fail2ban-client status
ps aux | grep '[n]ginx'

# NGINX configuration and listening ports
nginx -t
ss -tlnp | grep -E ':(80|443)\b'
grep -E 'worker_processes auto|worker_connections 768|keepalive_timeout 65' \
  /etc/nginx/nginx.conf
grep -E 'server_tokens off|ssl_protocols TLSv1.2 TLSv1.3|client_max_body_size 1k' \
  /etc/nginx/conf.d/security.conf

# UFW policy and permitted ports
ufw status verbose
ufw status | grep -E '22/tcp|80/tcp|443/tcp'

# Fail2ban configuration and jails
grep -E 'bantime = 3600|findtime = 600|maxretry = 3' /etc/fail2ban/jail.local
grep -E '^\[sshd\]|^\[nginx-http-auth\]|^\[nginx-limit-req\]|^\[nginx-botsearch\]' \
  /etc/fail2ban/jail.local
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# Kernel and SSH hardening
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.icmp_echo_ignore_all
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv6.conf.all.disable_ipv6
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config

# test.cluster.local
stat -c '%U:%G %a %n' /opt/server/test /opt/server/test/index.html
stat -c '%U:%G %a %n' /etc/ssl/certs/test.cluster.local.crt \
  /etc/ssl/private/test.cluster.local.key
readlink -f /etc/nginx/sites-enabled/test.cluster.local
grep -E 'server_name test\.cluster\.local|root /opt/server/test|listen 80|listen 443 ssl http2' \
  /etc/nginx/sites-available/test.cluster.local
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject | \
  grep 'CN = test.cluster.local'
curl -sSI -H 'Host: test.cluster.local' http://127.0.0.1/ | \
  grep -E 'HTTP/.* 301|^Location: https://test\.cluster\.local/'
curl -ksSI --resolve test.cluster.local:443:127.0.0.1 \
  https://test.cluster.local/ | grep -E 'HTTP/.* 200'
tail -n 50 /var/log/nginx/test.cluster.local_access.log
tail -n 50 /var/log/nginx/test.cluster.local_error.log

# ci.cluster.local
stat -c '%U:%G %a %n' /opt/server/ci /opt/server/ci/index.html
stat -c '%U:%G %a %n' /etc/ssl/certs/ci.cluster.local.crt \
  /etc/ssl/private/ci.cluster.local.key
readlink -f /etc/nginx/sites-enabled/ci.cluster.local
grep -E 'server_name ci\.cluster\.local|root /opt/server/ci|listen 80|listen 443 ssl http2' \
  /etc/nginx/sites-available/ci.cluster.local
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject | \
  grep 'CN = ci.cluster.local'
curl -sSI -H 'Host: ci.cluster.local' http://127.0.0.1/ | \
  grep -E 'HTTP/.* 301|^Location: https://ci\.cluster\.local/'
curl -ksSI --resolve ci.cluster.local:443:127.0.0.1 \
  https://ci.cluster.local/ | grep -E 'HTTP/.* 200'
tail -n 50 /var/log/nginx/ci.cluster.local_access.log
tail -n 50 /var/log/nginx/ci.cluster.local_error.log

# status.cluster.local
stat -c '%U:%G %a %n' /opt/server/status /opt/server/status/index.html
stat -c '%U:%G %a %n' /etc/ssl/certs/status.cluster.local.crt \
  /etc/ssl/private/status.cluster.local.key
readlink -f /etc/nginx/sites-enabled/status.cluster.local
grep -E 'server_name status\.cluster\.local|root /opt/server/status|listen 80|listen 443 ssl http2' \
  /etc/nginx/sites-available/status.cluster.local
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject | \
  grep 'CN = status.cluster.local'
curl -sSI -H 'Host: status.cluster.local' http://127.0.0.1/ | \
  grep -E 'HTTP/.* 301|^Location: https://status\.cluster\.local/'
curl -ksSI --resolve status.cluster.local:443:127.0.0.1 \
  https://status.cluster.local/ | grep -E 'HTTP/.* 200'
tail -n 50 /var/log/nginx/status.cluster.local_access.log
tail -n 50 /var/log/nginx/status.cluster.local_error.log

# Default-site removal, global logs, and capacity
test ! -e /etc/nginx/sites-enabled/default && echo "default site is absent"
tail -n 50 /var/log/nginx/access.log
tail -n 50 /var/log/nginx/error.log
journalctl -u nginx -n 100 --no-pager
df -h /opt/server/test
df -h /opt/server/ci
df -h /opt/server/status
df -h /etc/ssl/certs
df -h /etc/ssl/private
```