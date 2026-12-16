---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures a Memcached instance named `memcached` and a source-built Redis instance named `6379`. Memcached listens on TCP and UDP port `11211`. Redis version `3.2.11` is compiled from source, listens on TCP port `6379`, requires authentication, uses RDB persistence, and runs as the systemd service `redis@6379`. The migration must preserve the execution order: configure and start Memcached; install Redis prerequisites, build and install Redis, disable the vendor Redis service, configure Redis, remove five unwanted replication/buffer directives, then enable and start `redis@6379`.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:
- **memcached**: Memcached cache daemon.
  - Location/Path: `/var/log/memcached`
  - Port/Socket: TCP `11211` and UDP `11211`
  - Key Config: Listens on `0.0.0.0`; memory `64` MB; maximum connections `1024`; maximum object size `1m`; file-descriptor ulimit `1024`; enabled and started.

- **6379**: Redis persistent key-value cache.
  - Location/Path: Configuration `/etc/redis/6379.conf`; data `/var/lib/redis`; PID/runtime directory `/var/run/redis/6379`
  - Port/Socket: TCP `6379`; no Unix socket configured
  - Key Config: Redis `3.2.11` installed from source; systemd service `redis@6379`; user/group `redis`; RDB persistence; `16` databases; maximum clients `10000`; TCP backlog `511`; syslog enabled with facility `local0`; `requirepass` configured; no explicit bind address configured; TLS not enabled.
  - Post-configuration directives absent from `/etc/redis/6379.conf`:
    - `replica-serve-stale-data`
    - `replica-read-only`
    - `repl-ping-replica-period`
    - `client-output-buffer-limit`
    - `replica-priority`

## File Structure

```text
Recipes:
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/default.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/_install_prereqs.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/install.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/ulimit.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/disable_os_default.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/configure.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/enable.rb

Providers:
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/providers/install.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/providers/configure.rb

Templates:
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/#{node['redisio']['redis_config']['template_source']}
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/redis@.service.erb

Attributes:
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/attributes/default.rb
```

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached::default`.
   - Defines one Redis server instance: **6379**. Its effective name is derived from its port because no explicit `name` is configured.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Includes `redisio::default`.
   - Runs `ruby_block[fix_redis_config]` after Redis configuration. When `/etc/redis/6379.conf` exists, it removes complete lines beginning with `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority`.
   - Includes `redisio::enable`.
   - Resources: one directory, one ruby block, and three recipe includes.
   - Iterations: Redis server collection contains **6379** only.

2. **memcached::default** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Uses `memcached_instance[memcached]`.
   - Configures instance **memcached** with memory `64`, TCP port `11211`, UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, and ulimit `1024`.
   - Configures empty experimental-options and extra-CLI-options lists.
   - Starts and enables Memcached.
   - The Memcached version attribute is `nil`; no package version is pinned.
   - Resources: one `memcached_instance` custom resource.

3. **redisio::default** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/default.rb`):
   - Runs `apt_update[apt_update]`.
   - Because `package_install` is `false` by default on Ubuntu and CentOS/RHEL, includes `redisio::_install_prereqs` and uses `build_essential[install build deps]`.
   - Because `bypass_setup` is `false`, includes `redisio::install`, `redisio::disable_os_default`, and `redisio::configure`.
   - Resources: one APT update and one build-essential custom resource, with conditional recipe includes.

4. **_install_prereqs** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/_install_prereqs.rb`):
   - Installs package `tar` on Debian, RHEL, and Fedora.
   - Resources: one package resource.
   - Iterations: runs once for package **tar**.

5. **install** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/install.rb`):
   - Uses the source-install branch because `package_install` is `false`.
   - Re-includes `_install_prereqs`; Chef treats it as already visited during this run.
   - Uses `build_essential[install build deps]`.
   - Uses `redisio_install[redis-installation]` from `migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/providers/install.rb`.
   - Downloads `http://download.redis.io/releases/redis-3.2.11.tar.gz`.
   - When `safe_install` is true, safely skips rebuilding an existing Redis installation.
   - Unpacks the source archive, runs `make clean && make`, then runs `make install`.
   - Installs Redis executables under `/usr/local/bin`.
   - Includes `redisio::ulimit`.
   - Resources: one build-essential custom resource, one Redis installation custom resource, and one recipe include.

6. **ulimit** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/ulimit.rb`):
   - On Debian-family systems, renders `/etc/pam.d/su`.
   - On Debian-family systems, deploys `/etc/pam.d/sudo` through `cookbook_file`.
   - The `node['ulimit']['users']` collection is empty by default.
   - No named `user_ulimit` instance is configured.
   - Resources on Debian-family systems: one template and one cookbook file.

7. **disable_os_default** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/disable_os_default.rb`):
   - Stops and disables the vendor Redis service to prevent conflicts with the cookbook-managed instance.
   - On Debian-family hosts, stops and disables `redis-server`.
   - On RHEL/Fedora hosts, stops and disables `redis`.
   - Resources: one service resource with `stop` and `disable` actions.

8. **configure** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/configure.rb`):
   - Re-includes `redisio::default` and `redisio::ulimit`; Chef treats previously visited recipes as already included.
   - Uses `redisio_configure[redis-servers]` from `migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/providers/configure.rb`.
   - Iterations: processes Redis instance **6379** once.
   - Creates the `redis` service account.
   - Creates `/etc/redis` with owner `root`, group `redis`, and mode `0775`.
   - Creates `/var/lib/redis` with owner/group `redis` and mode `0775`.
   - Creates `/var/run/redis/6379` with owner/group `redis` and mode `0755`.
   - Renders the default `redis.conf.erb` template to `/etc/redis/6379.conf` with owner/group `redis` and mode `0644`.
   - Creates `/etc/redis/6379.conf.breadcrumb`, which prevents Chef from replacing the configuration file on subsequent runs.
   - On systemd hosts, creates `/etc/tmpfiles.d/redis@6379.conf`.
   - On systemd hosts, renders `redis@.service.erb` to `/lib/systemd/system/redis@6379.service`.
   - The systemd unit starts Redis with `/usr/local/bin/redis-server /etc/redis/6379.conf --daemonize no`.
   - The systemd unit runs as user/group `redis` and sets `LimitNOFILE=10032`.
   - A changed unit file triggers `systemctl daemon-reload`.
   - Creates service resource `redis@6379`.
   - Resources for instance **6379** on systemd: one user, three directories, two templates, two files, one notified daemon-reload command, and one service resource.

9. **fix_redis_config** (`cookbooks/cache/recipes/default.rb`):
   - Runs after `redisio::configure` and before `redisio::enable`.
   - Removes lines beginning with `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority` from `/etc/redis/6379.conf`.
   - Resources: one ruby block.
   - The Ansible configuration template should omit these five directives directly rather than rendering and modifying the configuration file afterward.

10. **enable** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/enable.rb`):
    - Locates `service[redis@6379]` on systemd hosts.
    - Adds `start` and `enable` actions for Redis instance **6379**.
    - Resources: modifies service `redis@6379` to enabled and started.
    - Iterations: runs once for Redis instance **6379**.

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint in `metadata.rb`

**System package dependencies**:
- `tar`
- A compiler and build toolchain supplied by `build_essential[install build deps]`; the supplied execution tree does not enumerate package names, so the Ansible role must define verified target-platform package names.
- Memcached package supplied by the `memcached_instance` custom resource; the supplied execution tree does not expose the package name.
- Redis source archive `redis-3.2.11.tar.gz` from `http://download.redis.io/releases/`
- Conditional vendor Redis package names when package installation is selected instead of source installation:
  - Debian/Ubuntu: `redis-server`
  - RHEL/Fedora: `redis`

**Service dependencies**:
- Memcached service for instance `memcached`
- Vendor Redis service disabled before custom Redis enablement:
  - `redis-server` on Debian-family hosts
  - `redis` on RHEL/Fedora hosts
- `redis@6379` enabled and started on systemd hosts

## Credentials

**Detection Summary**: 1 credential detected across 1 file

**Source**:
  - **Provider**: Hardcoded
  - **URL**: None
  - **Path**: None

### Redis Authentication Password
- **Variable(s)**: `node['redisio']['servers'][0]['requirepass']`
- **Source file(s)**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded Chef attribute value
- **Usage context**: Rendered as the Redis `requirepass` directive in `/etc/redis/6379.conf`; Redis service logic can use it for controlled shutdown behavior.
- **Current value**: `redis_secure_password_123`

The migration must store the Redis password in an AAP credential, Ansible Vault variable, or organization-approved secret manager. Do not store the password in an Ansible playbook, inventory, Git repository, or committed Jinja2 template. Inject it as a protected variable, for example:

```yaml
redis_6379_requirepass: "{{ lookup('env', 'REDIS_6379_REQUIREPASS') }}"
```

No Chef data bag, encrypted data bag, Chef Vault, HashiCorp Vault, CyberArk, Conjur, or AWS Secrets Manager integration is active in the supplied configuration. Redis TLS attributes exist in dependency defaults, but all configured TLS paths and passwords are `nil`; no active certificate, key, or TLS secret is configured.

## Checks for the Migration

**Files to verify**:
- `/var/log/redis`
- `/etc/redis`
- `/etc/redis/6379.conf`
- `/etc/redis/6379.conf.breadcrumb` — Chef-specific marker; omit from Ansible unless exact Chef behavior is required
- `/var/lib/redis`
- `/var/run/redis/6379`
- `/etc/tmpfiles.d/redis@6379.conf`
- `/lib/systemd/system/redis@6379.service`
- `/var/log/memcached`

**Service endpoints to check**:
- **memcached**:
  - TCP `0.0.0.0:11211`
  - UDP `0.0.0.0:11211`
- **6379**:
  - TCP `:6379`
  - No Unix socket configured
  - No explicit bind interface configured

**Templates rendered**:
- Redis configuration template `redis.conf.erb` → `/etc/redis/6379.conf`: 1 render for instance `6379`
- `redis@.service.erb` → `/lib/systemd/system/redis@6379.service`: 1 render on systemd hosts for instance `6379`

## Pre-flight checks:
```bash
# ---------------------------------------------------------------------------
# Memcached instance: memcached
# ---------------------------------------------------------------------------

systemctl status memcached --no-pager
pgrep -a memcached

# TCP port 11211
ss -ltnp | grep ':11211'
lsof -nP -iTCP:11211 -sTCP:LISTEN

# UDP port 11211
ss -lunp | grep ':11211'

# Memcached functional check
printf 'stats\r\n' | nc -w 3 127.0.0.1 11211 | grep '^STAT pid '

# Verify configured limits
printf 'stats settings\r\n' | nc -w 3 127.0.0.1 11211 | \
  grep -E 'STAT (maxconns|item_size_max) '

# Verify active listening arguments
ps -ef | grep '[m]emcached'

# ---------------------------------------------------------------------------
# Redis instance: 6379
# ---------------------------------------------------------------------------

systemctl status redis@6379 --no-pager
pgrep -a redis-server

# Expected source-installed version: 3.2.11
/usr/local/bin/redis-server -v | grep 'v=3.2.11'

# TCP port 6379
ss -ltnp | grep ':6379'
lsof -nP -iTCP:6379 -sTCP:LISTEN

# Verify unit configuration
systemctl cat redis@6379
systemctl show redis@6379 \
  --property=User,Group,LimitNOFILE,ExecStart

# Verify Redis configuration and removed directives
grep -E '^(port|databases|tcp-backlog|maxclients|requirepass|syslog-enabled|syslog-facility)' \
  /etc/redis/6379.conf

if grep -nE '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf; then
  echo 'ERROR: directives that Chef removes are still present'
  exit 1
else
  echo 'OK: post-processed directives are absent'
fi

# Verify ownership, modes, and directories
stat -c '%U:%G %a %n' \
  /etc/redis \
  /etc/redis/6379.conf \
  /var/lib/redis \
  /var/run/redis/6379 \
  /etc/tmpfiles.d/redis@6379.conf \
  /lib/systemd/system/redis@6379.service

# Redis authentication and health check
export REDISCLI_AUTH='<secure Redis password>'
redis-cli -h 127.0.0.1 -p 6379 PING
redis-cli -h 127.0.0.1 -p 6379 INFO server | grep '^redis_version:3.2.11'
redis-cli -h 127.0.0.1 -p 6379 INFO keyspace
unset REDISCLI_AUTH

# Expected descriptor limit: 10032
systemctl show redis@6379 --property=LimitNOFILE
cat /proc/"$(pgrep -o redis-server)"/limits | grep 'open files'

# Redis logging
journalctl -u redis@6379 -n 100 --no-pager

# ---------------------------------------------------------------------------
# OS Redis service conflict checks
# ---------------------------------------------------------------------------

# Debian/Ubuntu vendor service must not be enabled or active
systemctl is-enabled redis-server || true
systemctl is-active redis-server || true

# RHEL/Fedora vendor service must not be enabled or active
systemctl is-enabled redis || true
systemctl is-active redis || true

# Intended Redis instance must be enabled and active
systemctl is-enabled redis@6379
systemctl is-active redis@6379
```