---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: `nginx-multisite` is a web-server cookbook that applies a host-security baseline, installs Nginx, creates three static-site document roots, generates host-local self-signed TLS private keys and certificates, and configures virtual hosts for `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`. The Chef execution order is security, Nginx, TLS, then sites. Template behavior, Chef notification timing, static-file source paths, metadata declarations, and site-template TLS consumption require source verification before an Ansible implementation is considered behaviorally identical.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:
- **test.cluster.local**: Static-site virtual host.
  - Location/Path: `/opt/server/test`
  - Port/Socket: TCP `80` and TCP `443`
  - Key Config: `ssl_enabled: true`; certificate path `/etc/ssl/certs/test.cluster.local.crt`; private-key path `/etc/ssl/private/test.cluster.local.key`.

- **ci.cluster.local**: Static-site virtual host.
  - Location/Path: `/opt/server/ci`
  - Port/Socket: TCP `80` and TCP `443`
  - Key Config: `ssl_enabled: true`; certificate path `/etc/ssl/certs/ci.cluster.local.crt`; private-key path `/etc/ssl/private/ci.cluster.local.key`.

- **status.cluster.local**: Static-site virtual host.
  - Location/Path: `/opt/server/status`
  - Port/Socket: TCP `80` and TCP `443`
  - Key Config: `ssl_enabled: true`; certificate path `/etc/ssl/certs/status.cluster.local.crt`; private-key path `/etc/ssl/private/status.cluster.local.key`.

Additional configured security attributes:
- `node['security']['fail2ban']['enabled'] = true`
- `node['security']['ufw']['enabled'] = true`
- `node['security']['ssh']['disable_root'] = true`
- `node['security']['ssh']['password_auth'] = false`

The reachable recipe analysis confirms security resources are present, but source verification is required to confirm whether the `fail2ban.enabled` and `ufw.enabled` attributes control resource execution.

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
None. No custom resource provider is used by the reachable recipe execution flow.
```

**Templates:**
```text
cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb
cookbooks/nginx-multisite/templates/default/nginx.conf.erb
cookbooks/nginx-multisite/templates/default/security.conf.erb
cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb
cookbooks/nginx-multisite/templates/default/site.conf.erb
```

**Attributes:**
```text
cookbooks/nginx-multisite/attributes/default.rb
```

**Files:**
```text
No static file paths are listed in the supplied cookbook directory listing.
```

Chef executes three `cookbook_file` resources for site home pages using a computed source expression:

```text
#{site_folder}/index.html
```

The analyzed resource loop confirms destination files under the three configured document roots, but recipe-source or cookbook-inventory verification is required to confirm the resolved source paths and availability of the three index files.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Entry-point recipe.
   - Includes recipes in this exact order:
     1. `nginx-multisite::security`
     2. `nginx-multisite::nginx`
     3. `nginx-multisite::ssl`
     4. `nginx-multisite::sites`
   - Resources: `include_recipe` (4).

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs system packages:
     - `fail2ban`
     - `ufw`
   - Enables and starts the `fail2ban` service.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`.
   - Configures UFW default-deny behavior and allows SSH, HTTP, and HTTPS through execute resources.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`.
   - Includes a `reload_sysctl` execute resource.
   - Applies SSH hardening based on configured attributes:
     - Sets `PermitRootLogin no` when `node['security']['ssh']['disable_root']` is `true`.
     - Sets `PasswordAuthentication no` when `node['security']['ssh']['password_auth']` is `false`.
   - Includes an `ssh` service resource with `action: nothing`.
   - Resources: package (1), service (2), template (2), execute (8).
   - Requires template and recipe-source verification for Fail2ban jail contents, sysctl values, UFW command guards, and Chef notification relationships/timing.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`.
   - Enables and starts the `nginx` service.
   - Iterations:
     - **test.cluster.local**
       - Creates `/opt/server/test` recursively with owner `www-data`, group `www-data`, and mode `0755`.
       - Deploys a computed `#{site_folder}/index.html` source to `/opt/server/test/index.html` with owner/group `www-data:www-data` and mode `0644`.
     - **ci.cluster.local**
       - Creates `/opt/server/ci` recursively with owner `www-data`, group `www-data`, and mode `0755`.
       - Deploys a computed `#{site_folder}/index.html` source to `/opt/server/ci/index.html` with owner/group `www-data:www-data` and mode `0644`.
     - **status.cluster.local**
       - Creates `/opt/server/status` recursively with owner `www-data`, group `www-data`, and mode `0755`.
       - Deploys a computed `#{site_folder}/index.html` source to `/opt/server/status/index.html` with owner/group `www-data:www-data` and mode `0644`.
   - Resources: package (1), template (2), service (1), directory (3), cookbook_file (3).
   - Requires template-source verification for Nginx global configuration, security configuration, logging, gzip, worker settings, TLS settings, and Chef reload notifications.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs system packages:
     - `openssl`
     - `ca-certificates`
   - Creates the `ssl-cert` group.
   - Creates certificate and private-key directories:
     - `/etc/ssl/certs`
     - `/etc/ssl/private`
   - Directory ownership and modes require recipe-source verification.
   - Iterations:
     - **test.cluster.local**
       - Creates TLS material using an OpenSSL command for certificate `/etc/ssl/certs/test.cluster.local.crt` and private key `/etc/ssl/private/test.cluster.local.key`.
       - The displayed OpenSSL command specifies a self-signed RSA `2048`-bit key, `365`-day validity, subject CN `test.cluster.local`, and `-nodes`.
       - Generated private key is set to owner/group `root:ssl-cert` and mode `0640`.
     - **ci.cluster.local**
       - Creates TLS material using an OpenSSL command for certificate `/etc/ssl/certs/ci.cluster.local.crt` and private key `/etc/ssl/private/ci.cluster.local.key`.
       - The displayed OpenSSL command specifies a self-signed RSA `2048`-bit key, `365`-day validity, subject CN `ci.cluster.local`, and `-nodes`.
       - Generated private key is set to owner/group `root:ssl-cert` and mode `0640`.
     - **status.cluster.local**
       - Creates TLS material using an OpenSSL command for certificate `/etc/ssl/certs/status.cluster.local.crt` and private key `/etc/ssl/private/status.cluster.local.key`.
       - The displayed OpenSSL command specifies a self-signed RSA `2048`-bit key, `365`-day validity, subject CN `status.cluster.local`, and `-nodes`.
       - Generated private key is set to owner/group `root:ssl-cert` and mode `0640`.
   - Resources: package (1), group (1), directory (2), execute (3).
   - Source verification is required to establish whether certificate generation is guarded by missing-file checks and whether generation notifies Nginx.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Iterations:
     - **test.cluster.local**
       - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/test.cluster.local` with mode `0644`.
       - Creates `/etc/nginx/sites-enabled/test.cluster.local` as a symlink to `/etc/nginx/sites-available/test.cluster.local`.
       - Site inputs include server name `test.cluster.local`, document root `/opt/server/test`, `ssl_enabled: true`, certificate path `/etc/ssl/certs/test.cluster.local.crt`, and private-key path `/etc/ssl/private/test.cluster.local.key`.
     - **ci.cluster.local**
       - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/ci.cluster.local` with mode `0644`.
       - Creates `/etc/nginx/sites-enabled/ci.cluster.local` as a symlink to `/etc/nginx/sites-available/ci.cluster.local`.
       - Site inputs include server name `ci.cluster.local`, document root `/opt/server/ci`, `ssl_enabled: true`, certificate path `/etc/ssl/certs/ci.cluster.local.crt`, and private-key path `/etc/ssl/private/ci.cluster.local.key`.
     - **status.cluster.local**
       - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/status.cluster.local` with mode `0644`.
       - Creates `/etc/nginx/sites-enabled/status.cluster.local` as a symlink to `/etc/nginx/sites-available/status.cluster.local`.
       - Site inputs include server name `status.cluster.local`, document root `/opt/server/status`, `ssl_enabled: true`, certificate path `/etc/ssl/certs/status.cluster.local.crt`, and private-key path `/etc/ssl/private/status.cluster.local.key`.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - Resources: template (3), link (3), file (1).
   - Requires `site.conf.erb` source verification for HTTP-to-HTTPS redirects, `listen` directives, TLS key and certificate consumption, headers, HSTS, gzip, logging, static-content behavior, and hidden-file restrictions.
   - The Ansible implementation should validate with `nginx -t` before reloading Nginx.

## Dependencies

**External cookbook dependencies**: Requires `cookbooks/nginx-multisite/metadata.rb` verification. No external cookbook dependency declaration is confirmed by the supplied analysis.

**System package dependencies**:
- `fail2ban`
- `ufw`
- `nginx`
- `openssl`
- `ca-certificates`

**Service dependencies**:
- `fail2ban` — enabled and started by `cookbooks/nginx-multisite/recipes/security.rb`.
- `ssh` — represented by a resource with `action: nothing`; recipe-source verification is required for notification behavior.
- `nginx` — enabled and started by `cookbooks/nginx-multisite/recipes/nginx.rb`; recipe-source verification is required for reload notifications.

**Network and host dependencies**:
- SSH connectivity on TCP port `22` must be retained before enabling firewall restrictions.
- Nginx requires inbound TCP ports `80` and `443`.
- DNS for `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local` must resolve to the target host for external access.
- The exact sysctl configuration, including any IPv6 behavior, requires template-source verification.
- The use of UFW, `www-data`, `/etc/nginx/sites-available`, `/etc/nginx/sites-enabled`, and service name `ssh` is Debian/Ubuntu-oriented. Validate target-platform compatibility before migration.

## Credentials

**Detection Summary**: 3 sensitive TLS private-key artifacts are generated across 1 recipe file. No analyzed data bags, encrypted data bags, Chef Vault items, external secret-store lookups, environment-variable secrets, database credentials, API tokens, or hardcoded passwords were detected in the reachable execution flow.

**Source**:
- **Provider**: Internal / host-generated self-signed TLS material
- **URL**: None
- **Path**: `/etc/ssl/private/`

### test.cluster.local TLS Private Key

- **Variable(s)**: `key_file`, derived as `"#{node['nginx']['ssl']['private_key_path']}/#{site_name}.key"`.
- **Inputs**:
  - `node['nginx']['ssl']['private_key_path']` = `/etc/ssl/private`
  - `site_name` = `test.cluster.local`
  - Certificate path = `/etc/ssl/certs/test.cluster.local.crt`
  - OpenSSL algorithm = RSA `2048`
  - Certificate validity = `365` days
  - Subject CN = `test.cluster.local`
- **Source file(s)**:
  - Defined and generated: `cookbooks/nginx-multisite/recipes/ssl.rb`
  - Passed as a site configuration input: `cookbooks/nginx-multisite/recipes/sites.rb`
  - Potential Nginx consumption requires verification of `cookbooks/nginx-multisite/templates/default/site.conf.erb`.
- **Current storage**: Generated locally on the host during execution; not operator-supplied and not retrieved from an external secret store.
- **Usage context**: Private key associated with TLS material for `test.cluster.local`.
- **Access control**: Generated private key is set to `root:ssl-cert`, mode `0640`.
- **Secret handling**: The key is generated with OpenSSL `-nodes`; no passphrase secret is supplied.

### ci.cluster.local TLS Private Key

- **Variable(s)**: `key_file`, derived as `"#{node['nginx']['ssl']['private_key_path']}/#{site_name}.key"`.
- **Inputs**:
  - `node['nginx']['ssl']['private_key_path']` = `/etc/ssl/private`
  - `site_name` = `ci.cluster.local`
  - Certificate path = `/etc/ssl/certs/ci.cluster.local.crt`
  - OpenSSL algorithm = RSA `2048`
  - Certificate validity = `365` days
  - Subject CN = `ci.cluster.local`
- **Source file(s)**:
  - Defined and generated: `cookbooks/nginx-multisite/recipes/ssl.rb`
  - Passed as a site configuration input: `cookbooks/nginx-multisite/recipes/sites.rb`
  - Potential Nginx consumption requires verification of `cookbooks/nginx-multisite/templates/default/site.conf.erb`.
- **Current storage**: Generated locally on the host during execution; not operator-supplied and not retrieved from an external secret store.
- **Usage context**: Private key associated with TLS material for `ci.cluster.local`.
- **Access control**: Generated private key is set to `root:ssl-cert`, mode `0640`.
- **Secret handling**: The key is generated with OpenSSL `-nodes`; no passphrase secret is supplied.

### status.cluster.local TLS Private Key

- **Variable(s)**: `key_file`, derived as `"#{node['nginx']['ssl']['private_key_path']}/#{site_name}.key"`.
- **Inputs**:
  - `node['nginx']['ssl']['private_key_path']` = `/etc/ssl/private`
  - `site_name` = `status.cluster.local`
  - Certificate path = `/etc/ssl/certs/status.cluster.local.crt`
  - OpenSSL algorithm = RSA `2048`
  - Certificate validity = `365` days
  - Subject CN = `status.cluster.local`
- **Source file(s)**:
  - Defined and generated: `cookbooks/nginx-multisite/recipes/ssl.rb`
  - Passed as a site configuration input: `cookbooks/nginx-multisite/recipes/sites.rb`
  - Potential Nginx consumption requires verification of `cookbooks/nginx-multisite/templates/default/site.conf.erb`.
- **Current storage**: Generated locally on the host during execution; not operator-supplied and not retrieved from an external secret store.
- **Usage context**: Private key associated with TLS material for `status.cluster.local`.
- **Access control**: Generated private key is set to `root:ssl-cert`, mode `0640`.
- **Secret handling**: The key is generated with OpenSSL `-nodes`; no passphrase secret is supplied.

## Checks for the Migration

**Files to verify**:
```text
/etc/fail2ban/jail.local
/etc/sysctl.d/99-security.conf
/etc/nginx/nginx.conf
/etc/nginx/conf.d/security.conf
/etc/nginx/sites-available/test.cluster.local
/etc/nginx/sites-available/ci.cluster.local
/etc/nginx/sites-available/status.cluster.local
/etc/nginx/sites-enabled/test.cluster.local
/etc/nginx/sites-enabled/ci.cluster.local
/etc/nginx/sites-enabled/status.cluster.local
/etc/nginx/sites-enabled/default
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
```

**Service endpoints to check**:
- TCP `22` — SSH.
- TCP `80` — Nginx HTTP listener; redirect behavior requires site-template verification.
- TCP `443` — Nginx HTTPS listener; listener and TLS consumption require site-template verification.
- Unix sockets: None identified in the analyzed recipe flow.

**Templates rendered**:
- `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local` — 1 render.
- `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf` — 1 render.
- `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` → `/etc/nginx/nginx.conf` — 1 render.
- `cookbooks/nginx-multisite/templates/default/security.conf.erb` → `/etc/nginx/conf.d/security.conf` — 1 render.
- `cookbooks/nginx-multisite/templates/default/site.conf.erb` → `/etc/nginx/sites-available/test.cluster.local` — 1 render.
- `cookbooks/nginx-multisite/templates/default/site.conf.erb` → `/etc/nginx/sites-available/ci.cluster.local` — 1 render.
- `cookbooks/nginx-multisite/templates/default/site.conf.erb` → `/etc/nginx/sites-available/status.cluster.local` — 1 render.

## Pre-flight checks:
```bash
# Confirm required package availability and installed state on Debian/Ubuntu targets.
dpkg-query -W -f='${Package} ${Status}\n' nginx fail2ban ufw openssl ca-certificates

# Confirm required services.
systemctl status nginx --no-pager
systemctl status fail2ban --no-pager
systemctl status ssh --no-pager

# Validate Nginx before any reload.
nginx -t

# Confirm firewall state and preserve SSH access before cutover.
ufw status verbose
ufw status | grep -E '22/tcp|OpenSSH'
ufw status | grep -E '80/tcp|HTTP'
ufw status | grep -E '443/tcp|HTTPS'

# Confirm SSH hardening if the migration implements the configured attributes.
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config

# Confirm rendered security files exist.
test -f /etc/fail2ban/jail.local
test -f /etc/sysctl.d/99-security.conf
test -f /etc/nginx/nginx.conf
test -f /etc/nginx/conf.d/security.conf

# Confirm generated TLS material exists without displaying private-key contents.
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/test.cluster.local.key

test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/ci.cluster.local.key

test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/status.cluster.local.key

# test.cluster.local instance checks.
test -d /opt/server/test
test -f /opt/server/test/index.html
test -f /etc/nginx/sites-available/test.cluster.local
test -L /etc/nginx/sites-enabled/test.cluster.local
readlink -f /etc/nginx/sites-enabled/test.cluster.local
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject | grep -F 'CN = test.cluster.local'
grep -F 'test.cluster.local' /etc/nginx/sites-available/test.cluster.local

# ci.cluster.local instance checks.
test -d /opt/server/ci
test -f /opt/server/ci/index.html
test -f /etc/nginx/sites-available/ci.cluster.local
test -L /etc/nginx/sites-enabled/ci.cluster.local
readlink -f /etc/nginx/sites-enabled/ci.cluster.local
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject | grep -F 'CN = ci.cluster.local'
grep -F 'ci.cluster.local' /etc/nginx/sites-available/ci.cluster.local

# status.cluster.local instance checks.
test -d /opt/server/status
test -f /opt/server/status/index.html
test -f /etc/nginx/sites-available/status.cluster.local
test -L /etc/nginx/sites-enabled/status.cluster.local
readlink -f /etc/nginx/sites-enabled/status.cluster.local
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject | grep -F 'CN = status.cluster.local'
grep -F 'status.cluster.local' /etc/nginx/sites-available/status.cluster.local

# Confirm default-site removal and expected listening ports after site-template verification.
test ! -e /etc/nginx/sites-enabled/default
ss -tlnp | grep -E ':(22|80|443)\b'

# Run endpoint checks only after verifying the rendered site template provides HTTP and HTTPS listeners.
curl -ksSI --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
curl -ksSI --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
curl -ksSI --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
```