---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook deploys two cache services: a Memcached instance named **memcached** and a Redis instance named **6379**. Memcached is installed from the operating-system package, listens on TCP and UDP port `11211`, and is managed as `memcached.service`. Redis `3.2.11` is built from source by default, configured at `/etc/redis/6379.conf`, uses RDB persistence in `/var/lib/redis`, requires Redis client authentication through `requirepass`, and is managed as `redis@6379.service` on systemd hosts.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service.
  - Location/Path:
    - Log directory: `/var/log/memcached`
    - Runtime directory: `/var/run/memcached`
    - Service unit: `memcached.service`, generated inline by the Memcached custom resource.
  - Port/Socket:
    - TCP port: `11211`
    - UDP port: `11211`
    - Listen address: `0.0.0.0`
    - No Unix socket is configured.
  - Key Config:
    - Memory allocation: `64` MB.
    - Maximum client connections: `1024`.
    - Maximum object size: `1m`.
    - File-descriptor limit: `1024`.
    - Runs as the cookbook-derived Memcached service user and group.
    - Service is enabled and started.
    - The distribution-provided Memcached service and default configuration are disabled or removed to prevent duplicate listeners.

- **6379**: Redis cache service.
  - Location/Path:
    - Configuration: `/etc/redis/6379.conf`
    - Chef configuration breadcrumb: `/etc/redis/6379.conf.breadcrumb`
    - Data directory: `/var/lib/redis`
    - Runtime directory: `/var/run/redis/6379`
    - Log directory: `/var/log/redis`
    - systemd tmpfiles definition: `/etc/tmpfiles.d/redis@6379.conf`
    - systemd unit: `/lib/systemd/system/redis@6379.service`
  - Port/Socket:
    - TCP port: `6379`
    - No explicit bind address is configured.
    - No Unix socket is configured.
    - No TLS port is configured.
  - Key Config:
    - Redis version: `3.2.11`.
    - Redis is built from source by default because `node['redisio']['package_install']` is `false` on Ubuntu and CentOS.
    - RDB persistence is enabled with default save points:
      - `save 900 1`
      - `save 300 10`
      - `save 60 10000`
    - AOF persistence is disabled.
    - Databases: `16`.
    - Maximum clients: `10000`.
    - TCP backlog: `511`.
    - Syslog is enabled with facility `local0`; no explicit Redis logfile is configured.
    - Runs as user and group `redis`.
    - Redis client authentication is configured through `requirepass`.
    - The wrapper removes these directives after initial configuration rendering:
      - `replica-serve-stale-data`
      - `replica-read-only`
      - `repl-ping-replica-period`
      - `client-output-buffer-limit`
      - `replica-priority`

## File Structure

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/default.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/_install_prereqs.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/install.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/ulimit.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/disable_os_default.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/configure.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/enable.rb
```

**Providers:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/resources/memcached_instance.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/providers/configure.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/providers/install.rb
```

**Templates:**
```text
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/redis.conf.erb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/redis@.service.erb
```

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/attributes/default.rb
```

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached::default`.
   - Replaces `node['redisio']['servers']` with the sole Redis instance **6379** and supplies its `requirepass` authentication setting.
   - Creates `/var/log/redis` owned by `redis:redis` with mode `0755`.
   - Includes `redisio::default`.
   - Runs `ruby_block[fix_redis_config]` after `/etc/redis/6379.conf` exists.
   - Removes `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority` from `/etc/redis/6379.conf`.
   - Includes `redisio::enable`.
   - Resources: `include_recipe` (3), `directory` (1), and `ruby_block` (1).

2. **memcached::default** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Uses `memcached_instance['memcached']`.
   - Requests `start` and `enable` actions for **memcached**.
   - Configures Memcached to listen on TCP and UDP port `11211` at `0.0.0.0`.
   - Includes `memcached::_package` because no alternate binary path is configured.
   - Disables the operating-system Memcached service and removes default configuration files to prevent port conflicts.
   - Creates the `memcached.service` systemd unit with `Restart=on-failure`, `LimitNOFILE=1024`, and systemd hardening settings.
   - Restarts `memcached.service` when the generated unit changes and starts and enables the service.
   - Resources: `memcached_instance` (1).

3. **memcached::_package** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`):
   - Installs the unpinned `memcached` package.
   - Creates the cookbook-derived Memcached system group and service user.
   - Creates `/var/log/memcached` with mode `0755`.
   - Creates `/var/run/memcached` with mode `0755`.
   - Resources: `package` (1), `group` (1), `user` (1), and `directory` (2).

4. **redisio::default** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/default.rb`):
   - Runs `apt_update[apt_update]` on APT-based systems.
   - Includes `redisio::_install_prereqs`.
   - Uses `build_essential['install build deps']`.
   - Includes `redisio::install`.
   - Includes `redisio::disable_os_default`.
   - Includes `redisio::configure`.
   - Resources: `apt_update` (1), `build_essential` (1), and `include_recipe` (5, including nested dependency execution).

5. **redisio::_install_prereqs** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/_install_prereqs.rb`):
   - Installs the `tar` package on Debian, RHEL, and Fedora platforms.
   - Resources: `package` (1).

6. **redisio::install** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/install.rb`):
   - Uses source installation because `node['redisio']['package_install']` is `false`.
   - Re-includes `redisio::_install_prereqs`; Chef prevents duplicate recipe processing in the same run.
   - Uses `build_essential['install build deps']`.
   - Uses `redisio_install['redis-installation']`.
   - Downloads `redis-3.2.11.tar.gz` from `http://download.redis.io/releases/redis-3.2.11.tar.gz`.
   - Extracts the Redis source archive.
   - Runs `make clean && make`.
   - Runs `make install`.
   - Uses safe-install behavior and does not replace an existing Redis binary unless version and safe-install conditions permit replacement.
   - Includes `redisio::ulimit`.
   - Resources: `build_essential` (1), `redisio_install` (1), and `include_recipe` (2).

7. **redisio::ulimit** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/ulimit.rb`):
   - On Debian-family systems, renders `/etc/pam.d/su`.
   - Deploys `/etc/pam.d/sudo` from a cookbook file selected through the `ulimit` attributes.
   - The `node['ulimit']['users']` collection is empty by default; no named `user_ulimit` resources are created.
   - Resources on Debian: `template` (1) and `cookbook_file` (1).

8. **redisio::disable_os_default** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/disable_os_default.rb`):
   - Stops and disables `redis-server` on Ubuntu and Debian.
   - Stops and disables `redis` on CentOS and RHEL.
   - Prevents conflict with the Redis instance **6379**.
   - Resources: `service` (1), actions `stop` and `disable`.

9. **redisio::configure** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/configure.rb`):
   - References `redisio::default` and `redisio::ulimit`; these recipes were already visited in the execution flow.
   - Uses `redisio_configure['redis-servers']`.
   - Iteration: runs once for **6379**.
   - Creates the Redis user and group `redis`.
   - Creates `/etc/redis` owned by `root:redis` with mode `0775`.
   - Creates `/var/lib/redis` owned by `redis:redis` with mode `0775`.
   - Creates `/var/run/redis/6379` owned by `redis:redis` with mode `0755`.
   - Renders `redis.conf.erb` to `/etc/redis/6379.conf`.
   - Creates `/etc/redis/6379.conf.breadcrumb`, preventing Chef from overwriting the configuration on later runs.
   - Creates `/etc/tmpfiles.d/redis@6379.conf` on systemd systems.
   - Renders `redis@.service.erb` to `/lib/systemd/system/redis@6379.service` on systemd systems.
   - Notifies `systemctl daemon-reload` immediately when the systemd unit changes.
   - Creates the `redis@6379` service resource on systemd systems.
   - Resources: `redisio_configure` (1) and `service` (1). The provider creates `user` (1), `directory` (3), `template` (2 on systemd), `file` (2), and a notified `systemctl daemon-reload` execution resource.

10. **fix_redis_config** (`cookbooks/cache/recipes/default.rb`):
    - Executes after Redis configuration is generated for **6379**.
    - Changes `/etc/redis/6379.conf` but does not explicitly restart or reload `redis@6379`.
    - The Ansible migration should render the final desired Redis configuration directly instead of reproducing this post-processing block.
    - If temporary parity requires equivalent cleanup tasks, changes to the Redis configuration or cleanup task must notify a handler to restart `redis@6379`.

11. **redisio::enable** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/enable.rb`):
    - Iteration: runs once for **6379**.
    - Adds `start` and `enable` actions to `redis@6379`.
    - Resources: modifies `service[redis@6379]` (1).

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint declared

**System package dependencies**:
- `memcached` — version is not pinned.
- `tar` — Redis source-install prerequisite.
- Build toolchain provided by Chef `build_essential` — platform-specific packages must be explicitly defined for each supported Ansible target platform.

**Service dependencies**:
- `memcached.service` — enabled and started.
- `redis@6379.service` — enabled and started on systemd hosts.
- `redis-server` on Debian/Ubuntu — stopped and disabled.
- `redis` on RHEL/CentOS — stopped and disabled.
- Redis source archive: `redis-3.2.11.tar.gz` from `http://download.redis.io/releases/redis-3.2.11.tar.gz`.

## Credentials

**Detection Summary**: 1 credential detected across 1 file.

**Source**:
  - **Provider**: Hardcoded attribute value in the wrapper cookbook
  - **URL**: None
  - **Path**: `node['redisio']['servers'][0]['requirepass']`

### Redis Client Authentication Password

- **Variable(s)**:
  - `node['redisio']['servers'][0]['requirepass']`
  - `current['requirepass']`
- **Inputs**:
  - Redis server definition: `node['redisio']['servers'][0]`
  - Instance name: `6379`
  - Port: `6379`
  - Authentication setting: `requirepass`
- **Source file(s)**:
  - Defined: `cookbooks/cache/recipes/default.rb`
  - Consumed: `migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/providers/configure.rb`
  - Rendered by: `migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/redis.conf.erb`
  - Rendered destination: `/etc/redis/6379.conf`
- **Current storage**: Hardcoded wrapper attribute value.
- **Usage context**: Redis `AUTH` password written as the Redis `requirepass` directive. The non-systemd init-script branch can also use it for shutdown authentication; `redis@6379.service` is the expected service branch on contemporary systemd hosts.
- **Migration requirements**:
  - Store the password in an AAP credential, Ansible Vault variable, or external secret-manager lookup.
  - Retrieve the secret at execution time; do not store it in inventory, playbooks, templates, job templates, task output, or source control.
  - Mark Redis configuration and authenticated validation tasks with `no_log: true`.
  - Restrict `/etc/redis/6379.conf` to `redis:redis` with mode `0640` or stricter unless strict Chef compatibility requires its original `0644` mode.
  - No Chef data bag, encrypted data bag, Chef Vault, CyberArk, Conjur, environment-variable secret lookup, or TLS certificate/key path is referenced by the reachable Chef execution flow.

## Checks for the Migration

**Files to verify**:
- `/var/log/memcached`
- `/var/run/memcached`
- `/var/log/redis`
- `/etc/redis`
- `/etc/redis/6379.conf`
- `/etc/redis/6379.conf.breadcrumb` — Chef-specific; normally omit from Ansible because Ansible should manage configuration idempotently.
- `/var/lib/redis`
- `/var/run/redis/6379`
- `/etc/tmpfiles.d/redis@6379.conf`
- `/lib/systemd/system/redis@6379.service`
- `/etc/pam.d/su` on Debian-family systems
- `/etc/pam.d/sudo` on Debian-family systems

**Service endpoints to check**:
- **memcached**:
  - TCP: `0.0.0.0:11211`
  - UDP: `0.0.0.0:11211`
  - Unix socket: none configured.
- **6379**:
  - TCP: `6379`
  - Unix socket: none configured.
  - TLS port: none configured.
  - No explicit Redis bind interface is configured.

**Templates rendered**:
- `migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/redis.conf.erb` → `/etc/redis/6379.conf`: 1 render for **6379**.
- `migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/redis@.service.erb` → `/lib/systemd/system/redis@6379.service`: 1 render for **6379** on systemd hosts.
- `/etc/pam.d/su`: 1 render on Debian-family systems.
- The Memcached systemd unit is generated from inline custom-resource content and is not rendered from an `.erb` template.

## Pre-flight checks:
```bash
# ---- Memcached instance: memcached ----

systemctl status memcached.service --no-pager
systemctl is-enabled memcached.service
systemctl is-active memcached.service

rpm -q memcached 2>/dev/null || dpkg-query -W -f='${Package} ${Version}\n' memcached
memcached -h | head -n 1

# TCP listener
ss -ltnp | grep ':11211'
lsof -nP -iTCP:11211 -sTCP:LISTEN

# UDP listener
ss -lunp | grep ':11211'

# Protocol health and statistics
printf 'version\r\n' | nc -w 3 127.0.0.1 11211
printf 'stats\r\n' | nc -w 3 127.0.0.1 11211
printf 'stats settings\r\n' | nc -w 3 127.0.0.1 11211 | \
  grep -E 'STAT (maxbytes|maxconns|item_size_max)'

# Required paths
stat -c '%A %U:%G %n' /var/log/memcached /var/run/memcached

# ---- Redis instance: 6379 ----

systemctl status redis@6379.service --no-pager
systemctl is-enabled redis@6379.service
systemctl is-active redis@6379.service

# Confirm the distribution Redis service is disabled.
# Debian/Ubuntu:
systemctl is-enabled redis-server || true
systemctl status redis-server --no-pager || true

# RHEL/CentOS:
systemctl is-enabled redis || true
systemctl status redis --no-pager || true

# Source-installed Redis binaries
/usr/local/bin/redis-server -v
/usr/local/bin/redis-cli --version

# TCP listener
ss -ltnp | grep ':6379'
lsof -nP -iTCP:6379 -sTCP:LISTEN

# Run authenticated Redis commands only with REDISCLI_AUTH populated from a
# protected AAP credential, Ansible Vault lookup, or external secret lookup.
# Do not echo, print, or persist the secret.
 /usr/local/bin/redis-cli -h 127.0.0.1 -p 6379 PING

# Authentication enforcement check; expected result indicates authentication is required.
env -u REDISCLI_AUTH /usr/local/bin/redis-cli -h 127.0.0.1 -p 6379 PING

# Core Redis settings; run in an authenticated no_log context.
 /usr/local/bin/redis-cli -h 127.0.0.1 -p 6379 INFO server | \
  grep -E '^redis_version:|^tcp_port:'
 /usr/local/bin/redis-cli -h 127.0.0.1 -p 6379 CONFIG GET databases
 /usr/local/bin/redis-cli -h 127.0.0.1 -p 6379 CONFIG GET maxclients
 /usr/local/bin/redis-cli -h 127.0.0.1 -p 6379 CONFIG GET appendonly
 /usr/local/bin/redis-cli -h 127.0.0.1 -p 6379 INFO persistence | \
  grep -E '^rdb_last_save_time:|^aof_enabled:'

# Validate configuration without displaying the requirepass value.
grep -E '^(port|tcp-backlog|databases|dir|dbfilename|appendonly|maxclients|syslog-enabled|syslog-facility) ' \
  /etc/redis/6379.conf
grep -q '^requirepass ' /etc/redis/6379.conf && \
  echo 'Redis requirepass directive is present'

# Confirm final configuration does not retain directives removed by the wrapper.
! grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf

# Verify unit, permissions, runtime paths, and logs.
systemctl cat redis@6379.service
systemctl show redis@6379.service -p User -p Group -p LimitNOFILE
stat -c '%A %U:%G %n' \
  /etc/redis \
  /etc/redis/6379.conf \
  /var/lib/redis \
  /var/run/redis/6379
cat /etc/tmpfiles.d/redis@6379.conf
journalctl -u redis@6379.service -n 100 --no-pager
journalctl -u memcached.service -n 100 --no-pager

# Process and capacity checks.
ps -ef | grep '[r]edis-server.*6379.conf'
ps -ef | grep '[m]emcached'
df -h /var/lib/redis
```