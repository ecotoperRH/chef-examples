---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: `nginx-multisite` is a web-server cookbook that installs and enables Nginx, applies host hardening with UFW, Fail2ban, SSH restrictions, and sysctl settings, generates self-signed TLS certificates, and configures SSL-enabled static virtual hosts for `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`. Each site redirects HTTP on TCP/80 to HTTPS on TCP/443 and serves content from its own `/opt/server/*` document root.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:
- **test.cluster.local**: SSL-enabled static Nginx virtual host.
  - Location/Path: `/opt/server/test`
  - Port/Socket: TCP/80 redirects to TCP/443; no Unix socket
  - Key Config: `ssl_enabled: true`; HTTP returns a `301` redirect to HTTPS; certificate `/etc/ssl/certs/test.cluster.local.crt`; private key `/etc/ssl/private/test.cluster.local.key`; site file `/etc/nginx/sites-available/test.cluster.local`; enabled symlink `/etc/nginx/sites-enabled/test.cluster.local`; logs `/var/log/nginx/test.cluster.local_access.log` and `/var/log/nginx/test.cluster.local_error.log`.

- **ci.cluster.local**: SSL-enabled static Nginx virtual host.
  - Location/Path: `/opt/server/ci`
  - Port/Socket: TCP/80 redirects to TCP/443; no Unix socket
  - Key Config: `ssl_enabled: true`; HTTP returns a `301` redirect to HTTPS; certificate `/etc/ssl/certs/ci.cluster.local.crt`; private key `/etc/ssl/private/ci.cluster.local.key`; site file `/etc/nginx/sites-available/ci.cluster.local`; enabled symlink `/etc/nginx/sites-enabled/ci.cluster.local`; logs `/var/log/nginx/ci.cluster.local_access.log` and `/var/log/nginx/ci.cluster.local_error.log`.

- **status.cluster.local**: SSL-enabled static Nginx virtual host.
  - Location/Path: `/opt/server/status`
  - Port/Socket: TCP/80 redirects to TCP/443; no Unix socket
  - Key Config: `ssl_enabled: true`; HTTP returns a `301` redirect to HTTPS; certificate `/etc/ssl/certs/status.cluster.local.crt`; private key `/etc/ssl/private/status.cluster.local.key`; site file `/etc/nginx/sites-available/status.cluster.local`; enabled symlink `/etc/nginx/sites-enabled/status.cluster.local`; logs `/var/log/nginx/status.cluster.local_access.log` and `/var/log/nginx/status.cluster.local_error.log`.

Host security configuration:
- **Fail2ban**: Enabled; installs and starts `fail2ban`.
- **UFW**: Enabled; default-deny policy with SSH, HTTP, and HTTPS allowed.
- **SSH**: Root login disabled and password authentication disabled.
- **Nginx**: Listens using normal wildcard bind behavior; IPv6 is disabled by sysctl configuration.

## File Structure

Per the supplied execution-tree rule, this section lists only executed `.rb` files.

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
None. No custom resource provider is used in the supplied execution flow.
```

**Attributes:**
```text
attributes/default.rb
```

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes recipes in this exact order: `nginx-multisite::security`, `nginx-multisite::nginx`, `nginx-multisite::ssl`, then `nginx-multisite::sites`.
   - Uses four `include_recipe` resources.
   - Ensures firewall and SSH hardening are applied before Nginx, certificates are generated before site configuration, and Nginx reloads occur after configuration changes.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs packages `fail2ban` and `ufw`.
   - Enables and starts the `fail2ban` service.
   - Renders `fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`, mode `0644`, once.
   - Configures Fail2ban jails for `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch`; changes restart Fail2ban.
   - Configures UFW with default deny, allows SSH/TCP 22, HTTP/TCP 80, and HTTPS/TCP 443, then enables UFW.
   - Renders `sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`, mode `0644`, once.
   - Applies reverse-path filtering, ICMP and source-route restrictions, martian logging, IPv6 disablement, and TCP SYN flood protection; changes run `sysctl -p /etc/sysctl.d/99-security.conf`.
   - Sets `PermitRootLogin no` in `/etc/ssh/sshd_config` because `node['security']['ssh']['disable_root']` is `true`.
   - Sets `PasswordAuthentication no` in `/etc/ssh/sshd_config` because `node['security']['ssh']['password_auth']` is `false`.
   - SSH configuration changes trigger a delayed restart of the `ssh` service.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs package `nginx`.
   - Renders `nginx.conf.erb` to `/etc/nginx/nginx.conf`, mode `0644`, once.
   - Configures Nginx with user `www-data`, `worker_processes auto`, PID `/run/nginx.pid`, `worker_connections 768`, global logs `/var/log/nginx/access.log` and `/var/log/nginx/error.log`, and includes for `/etc/nginx/conf.d/*.conf` and `/etc/nginx/sites-enabled/*`.
   - Renders `security.conf.erb` to `/etc/nginx/conf.d/security.conf`, mode `0644`, once.
   - Configures `server_tokens off`, login and API request limits, `client_max_body_size 1k`, 10-second client/request timeouts, `TLSv1.2 TLSv1.3`, and `shared:SSL:10m` TLS session cache.
   - Enables and starts the `nginx` service.
   - Iterations:
     - **test.cluster.local**: Creates `/opt/server/test` recursively with owner/group `www-data:www-data` and mode `0755`; deploys `test/index.html` to `/opt/server/test/index.html` with owner/group `www-data:www-data` and mode `0644`.
     - **ci.cluster.local**: Creates `/opt/server/ci` recursively with owner/group `www-data:www-data` and mode `0755`; deploys `ci/index.html` to `/opt/server/ci/index.html` with owner/group `www-data:www-data` and mode `0644`.
     - **status.cluster.local**: Creates `/opt/server/status` recursively with owner/group `www-data:www-data` and mode `0755`; deploys `status/index.html` to `/opt/server/status/index.html` with owner/group `www-data:www-data` and mode `0644`.
   - Changes to global Nginx templates queue a delayed Nginx reload.
   - The supplied directory listing contains no static `files/` entries for `test/index.html`, `ci/index.html`, or `status/index.html`; obtain or recreate these files before migration.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs packages `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` as `root:root`, mode `0755`.
   - Creates `/etc/ssl/private` as `root:ssl-cert`, mode `0710`.
   - Iterations:
     - **test.cluster.local**: When both files do not already exist, generates a 365-day self-signed X.509 certificate with an RSA 2048-bit private key; certificate `/etc/ssl/certs/test.cluster.local.crt`, key `/etc/ssl/private/test.cluster.local.key`, CN `test.cluster.local`, key ownership `root:ssl-cert`, and key mode `0640`.
     - **ci.cluster.local**: When both files do not already exist, generates a 365-day self-signed X.509 certificate with an RSA 2048-bit private key; certificate `/etc/ssl/certs/ci.cluster.local.crt`, key `/etc/ssl/private/ci.cluster.local.key`, CN `ci.cluster.local`, key ownership `root:ssl-cert`, and key mode `0640`.
     - **status.cluster.local**: When both files do not already exist, generates a 365-day self-signed X.509 certificate with an RSA 2048-bit private key; certificate `/etc/ssl/certs/status.cluster.local.crt`, key `/etc/ssl/private/status.cluster.local.key`, CN `status.cluster.local`, key ownership `root:ssl-cert`, and key mode `0640`.
   - Generated certificates queue a delayed Nginx reload.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Iterations:
     - **test.cluster.local**: Renders `site.conf.erb` once to `/etc/nginx/sites-available/test.cluster.local`, mode `0644`, using server name `test.cluster.local`, document root `/opt/server/test`, certificate `/etc/ssl/certs/test.cluster.local.crt`, and key `/etc/ssl/private/test.cluster.local.key`; creates `/etc/nginx/sites-enabled/test.cluster.local` linked to the available-site file.
     - **ci.cluster.local**: Renders `site.conf.erb` once to `/etc/nginx/sites-available/ci.cluster.local`, mode `0644`, using server name `ci.cluster.local`, document root `/opt/server/ci`, certificate `/etc/ssl/certs/ci.cluster.local.crt`, and key `/etc/ssl/private/ci.cluster.local.key`; creates `/etc/nginx/sites-enabled/ci.cluster.local` linked to the available-site file.
     - **status.cluster.local**: Renders `site.conf.erb` once to `/etc/nginx/sites-available/status.cluster.local`, mode `0644`, using server name `status.cluster.local`, document root `/opt/server/status`, certificate `/etc/ssl/certs/status.cluster.local.crt`, and key `/etc/ssl/private/status.cluster.local.key`; creates `/etc/nginx/sites-enabled/status.cluster.local` linked to the available-site file.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - Each site listens on TCP/80 and returns a `301` HTTPS redirect, then serves HTTPS on TCP/443 with `ssl http2`.
   - Site configuration enables HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, Content Security Policy, gzip, and denial of `.htaccess`, `.git`, and `.svn` files.
   - Site templates and symlink changes queue a delayed Nginx reload.

## Dependencies

**External cookbook dependencies**: None declared in the supplied `metadata.rb`. Supported operating systems are Ubuntu `>= 18.04` and CentOS `>= 7.0`.

**System package dependencies**: `nginx`, `fail2ban`, `ufw`, `openssl`, `ca-certificates`.

**Service dependencies**:
- `nginx`: Enabled and started; reload when global configuration, site templates, enabled-site links, or generated certificates change.
- `fail2ban`: Enabled and started; restart when `/etc/fail2ban/jail.local` changes.
- `ssh`: Restart only when `PermitRootLogin` or `PasswordAuthentication` changes.
- `ufw`: Enabled with default deny and TCP/22, TCP/80, and TCP/443 permitted.

## Credentials

**Detection Summary**: 1 sensitive credential artifact detected across 1 recipe file. No data bags, encrypted data bags, Chef Vault, CyberArk, Conjur, AWS Secrets Manager, environment-variable secrets, database credentials, API tokens, or hardcoded passwords were detected.

**Source**:
  - **Provider**: Internally generated self-signed TLS material
  - **URL**: None
  - **Path**: `/etc/ssl/private/` for private keys and `/etc/ssl/certs/` for certificates

### TLS Private Keys
- **Variable(s)**: `key_file`, `/etc/ssl/private/test.cluster.local.key`, `/etc/ssl/private/ci.cluster.local.key`, `/etc/ssl/private/status.cluster.local.key`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/ssl.rb`; referenced by `cookbooks/nginx-multisite/templates/default/site.conf.erb`
- **Current storage**: Generated locally with `openssl req -x509 -nodes -days 365 -newkey rsa:2048`.
- **Usage context**: Nginx TLS private keys for `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`.
- **Access controls**: `/etc/ssl/private` is `root:ssl-cert` mode `0710`; each private key is `root:ssl-cert` mode `0640`.
- **Migration guidance**: Do not store production private-key material in plaintext playbooks, Git, inventory, or job-template extra variables. Retrieve production-issued certificates and keys from the approved secret manager or AAP credential type at runtime and deploy using `no_log: true`.

`admin@example.com` is used only in certificate subject or cookbook metadata and is not a credential.

## Checks for the Migration

**Files to verify**:
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/opt/server/test`
- `/opt/server/test/index.html`
- `/opt/server/ci`
- `/opt/server/ci/index.html`
- `/opt/server/status`
- `/opt/server/status/index.html`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-enabled/default` must be absent.
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/status.cluster.local.key`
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
- TCP/22: SSH; permitted by UFW, with root login and password authentication disabled.
- TCP/80: Nginx HTTP listener; redirects `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local` to HTTPS.
- TCP/443: Nginx HTTPS listener serving `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`.
- Unix sockets: None configured.

**Templates rendered**:
- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: 1 time
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: 1 time
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: 1 time
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: 1 time
- `site.conf.erb` → `/etc/nginx/sites-available/test.cluster.local`: 1 time
- `site.conf.erb` → `/etc/nginx/sites-available/ci.cluster.local`: 1 time
- `site.conf.erb` → `/etc/nginx/sites-available/status.cluster.local`: 1 time

## Pre-flight checks:
```bash
# Package and service state
systemctl status nginx --no-pager
systemctl status fail2ban --no-pager
systemctl is-enabled nginx
systemctl is-enabled fail2ban

# Validate Nginx before reload or restart.
nginx -t

# Confirm global Nginx security settings.
grep -E 'server_tokens off|client_max_body_size 1k|ssl_protocols TLSv1.2 TLSv1.3' \
  /etc/nginx/conf.d/security.conf

# Confirm site files and enabled-site symlinks.
test -f /etc/nginx/sites-available/test.cluster.local
readlink -f /etc/nginx/sites-enabled/test.cluster.local
test -f /etc/nginx/sites-available/ci.cluster.local
readlink -f /etc/nginx/sites-enabled/ci.cluster.local
test -f /etc/nginx/sites-available/status.cluster.local
readlink -f /etc/nginx/sites-enabled/status.cluster.local
test ! -e /etc/nginx/sites-enabled/default && echo "default site is absent"

# Confirm document roots and landing pages.
stat -c '%A %U:%G %n' /opt/server/test /opt/server/test/index.html
stat -c '%A %U:%G %n' /opt/server/ci /opt/server/ci/index.html
stat -c '%A %U:%G %n' /opt/server/status /opt/server/status/index.html

# Confirm certificate and private-key ownership and modes.
stat -c '%A %U:%G %n' /etc/ssl/certs/test.cluster.local.crt /etc/ssl/private/test.cluster.local.key
stat -c '%A %U:%G %n' /etc/ssl/certs/ci.cluster.local.crt /etc/ssl/private/ci.cluster.local.key
stat -c '%A %U:%G %n' /etc/ssl/certs/status.cluster.local.crt /etc/ssl/private/status.cluster.local.key

# Verify each certificate CN and validity.
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates \
  | grep -E 'CN = test.cluster.local|notBefore|notAfter'
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates \
  | grep -E 'CN = ci.cluster.local|notBefore|notAfter'
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates \
  | grep -E 'CN = status.cluster.local|notBefore|notAfter'

# Verify firewall and SSH hardening.
ufw status verbose
ufw status | grep -F '22/tcp'
ufw status | grep -F '80/tcp'
ufw status | grep -F '443/tcp'
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config

# Verify sysctl values.
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.icmp_echo_ignore_all
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv6.conf.all.disable_ipv6

# Verify Nginx listeners.
ss -tlnp | grep -E ':(80|443)\b'
lsof -nP -iTCP:80 -sTCP:LISTEN
lsof -nP -iTCP:443 -sTCP:LISTEN

# test.cluster.local: HTTP redirect, HTTPS response, and logs.
curl --resolve test.cluster.local:80:127.0.0.1 \
  -sSI http://test.cluster.local/ \
  | grep -E 'HTTP/.* 301|^Location: https://test.cluster.local/'
curl --resolve test.cluster.local:443:127.0.0.1 \
  -k -sSI https://test.cluster.local/ | grep -E 'HTTP/.* 200'
tail -n 20 /var/log/nginx/test.cluster.local_access.log
tail -n 20 /var/log/nginx/test.cluster.local_error.log

# ci.cluster.local: HTTP redirect, HTTPS response, and logs.
curl --resolve ci.cluster.local:80:127.0.0.1 \
  -sSI http://ci.cluster.local/ \
  | grep -E 'HTTP/.* 301|^Location: https://ci.cluster.local/'
curl --resolve ci.cluster.local:443:127.0.0.1 \
  -k -sSI https://ci.cluster.local/ | grep -E 'HTTP/.* 200'
tail -n 20 /var/log/nginx/ci.cluster.local_access.log
tail -n 20 /var/log/nginx/ci.cluster.local_error.log

# status.cluster.local: HTTP redirect, HTTPS response, and logs.
curl --resolve status.cluster.local:80:127.0.0.1 \
  -sSI http://status.cluster.local/ \
  | grep -E 'HTTP/.* 301|^Location: https://status.cluster.local/'
curl --resolve status.cluster.local:443:127.0.0.1 \
  -k -sSI https://status.cluster.local/ | grep -E 'HTTP/.* 200'
tail -n 20 /var/log/nginx/status.cluster.local_access.log
tail -n 20 /var/log/nginx/status.cluster.local_error.log

# Verify Fail2ban configuration and jails.
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# Review service logs.
journalctl -u nginx -n 100 --no-pager
journalctl -u fail2ban -n 100 --no-pager
tail -n 100 /var/log/nginx/error.log
tail -n 100 /var/log/auth.log
```