---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache services: a Memcached instance named **memcached** and a Redis instance named **6379**. Memcached listens on TCP and UDP port `11211`. Redis is installed from source by default on Ubuntu/CentOS as version `3.2.11`, configured at `/etc/redis/6379.conf`, protected with a hardcoded password, and enabled using `redis@6379` on systemd hosts. The wrapper removes five replication-related directives from the rendered Redis configuration after deployment.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:
- **memcached**: Memcached cache daemon.
  - Location/Path: Platform-specific Memcached configuration file; provider implementation is not included in the supplied execution tree.
  - Port/Socket: TCP `11211`; UDP `11211`.
  - Key Config: Listens on `0.0.0.0`; memory allocation `64` MB; maximum connections `1024`; maximum object size `1m`; file-descriptor ulimit `1024`; started and enabled.

- **6379**: Redis cache server.
  - Location/Path: Configuration `/etc/redis/6379.conf`; data directory `/var/lib/redis`; PID directory `/var/run/redis/6379`; wrapper-created log directory `/var/log/redis`.
  - Port/Socket: TCP `6379`; no Unix socket configured.
  - Key Config: Redis instance name `6379`; `requirepass` configured; RDB snapshots at `900 1`, `300 10`, and `60 10000`; `16` databases; `maxclients 10000`; started and enabled as `redis@6379` on systemd or `redis6379` on init.d, Upstart, and FreeBSD rc systems. Ubuntu/CentOS default to source installation of Redis `3.2.11` because `package_install` defaults to `false`.

The `node['redisio']['servers']` collection contains exactly one Redis definition:

- **6379**: `{ port: '6379', requirepass: 'redis_secure_password_123', replicaservestaledata: nil }`

## File Structure

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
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
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/providers/install.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/providers/configure.rb
```

**Templates:**
```text
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/redis.conf.erb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/redis@.service.erb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/redis.init.erb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/redis.upstart.conf.erb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/redis.rcinit.erb
```

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/attributes/default.rb
```

**Files:**

A static `cookbook_file` is deployed to `/etc/pam.d/sudo` by the Redis ulimit recipe on Debian-family systems. The source filename for that static file is not identified in the supplied execution tree.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached::default`.
   - Sets `node['redisio']['servers']` to the single Redis instance **6379**, using TCP port `6379`, `requirepass`, and `replicaservestaledata: nil`.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Includes `redisio::default`.
   - Runs `ruby_block[fix_redis_config]` after Redis configuration:
     - Reads `/etc/redis/6379.conf` when it exists.
     - Removes directives matching `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority`.
     - Writes the modified content to `/etc/redis/6379.conf`.
     - In Ansible, implement the five removals as explicit `lineinfile` tasks with `state: absent`.
   - Includes `redisio::enable`.
   - Resources: `directory` (1), `ruby_block` (1), `include_recipe` (3).

2. **memcached::default** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Uses `memcached_instance[memcached]` to configure the single named Memcached instance **memcached**.
   - Configures memory `64` MB, TCP port `11211`, UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, and ulimit `1024`.
   - Requests `start` and `enable`.
   - The custom-resource provider implementation is not present in the supplied execution tree. In Ansible, install the supported platform Memcached package, configure the equivalent parameters in the platform-specific configuration file, and enable the applicable service unit.
   - Resources: `memcached_instance` custom resource (1).

3. **redisio::default** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/default.rb`):
   - Runs `apt_update[apt_update]`.
   - Because `node['redisio']['package_install']` defaults to `false` on Ubuntu and CentOS, includes `redisio::_install_prereqs` and uses `build_essential[install build deps]`.
   - Because `node['redisio']['bypass_setup']` is `false`, includes `redisio::install`, `redisio::disable_os_default`, and `redisio::configure`.
   - Resources: `apt_update` (1), `build_essential` custom resource (1), and `include_recipe` (4 direct inclusions).

4. **_install_prereqs** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/_install_prereqs.rb`):
   - On Debian, RHEL, and Fedora, installs package `tar`.
   - Resources: `package` (1 on supported Linux platform families).
   - In Ansible, install `tar` and the required compiler/build toolchain: `build-essential` on Debian/Ubuntu or `gcc`, `make`, and relevant development packages on RHEL/CentOS.

5. **install** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/install.rb`):
   - The package-install branch is inactive by default on Ubuntu/CentOS. If explicitly enabled, it installs `redis-server` on Ubuntu/Debian or `redis` on RHEL/CentOS.
   - The active source-install branch includes `redisio::_install_prereqs`, uses `build_essential[install build deps]`, and uses `redisio_install[redis-installation]`.
   - `redisio_install[redis-installation]` uses `migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/providers/install.rb` to download `http://download.redis.io/releases/redis-3.2.11.tar.gz`, unpack it, run `make clean && make`, and run `make install`.
   - The source installation uses safe-install behavior and avoids replacing an existing Redis installation when detected.
   - Includes `redisio::ulimit`.
   - Resources: `build_essential` custom resource (1), `redisio_install` custom resource (1), and `include_recipe` (2 in the active source-build path).

6. **ulimit** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/ulimit.rb`):
   - On Debian-family systems, renders a template to `/etc/pam.d/su`.
   - Deploys a static `cookbook_file` to `/etc/pam.d/sudo` with mode `0644`; its cookbook source filename is not identified in the supplied execution tree.
   - `node['ulimit']['users']` defaults to an empty hash, so no `user_ulimit` custom-resource instances are created by default.
   - Resources: `template` (1) and `cookbook_file` (1) on Debian-family systems; `user_ulimit` custom resources are absent by default.

7. **disable_os_default** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/disable_os_default.rb`):
   - Stops and disables the vendor Redis service to prevent conflict with Redis instance **6379**.
   - Disables `redis-server` on Debian/Ubuntu.
   - Disables `redis` on RHEL/CentOS.
   - Resources: `service` (1), with `stop` and `disable` actions.

8. **configure** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/configure.rb`):
   - Includes `redisio::default` and `redisio::ulimit`; Chef prevents recursive re-execution for recipes already included in the convergence.
   - Uses `redisio_configure[redis-servers]`, implemented by `migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/providers/configure.rb`.
   - Processes the one configured Redis instance: **6379**.
   - Creates or manages service account `redis` with home `/var/lib/redis`.
   - Creates `/etc/redis` with owner `root`, group `redis`, and mode `0775`.
   - Creates `/var/lib/redis` with owner `redis`, group `redis`, and mode `0775`.
   - Creates `/var/run/redis/6379` with owner `redis`, group `redis`, and mode `0755`.
   - Renders `redis.conf.erb` to `/etc/redis/6379.conf`, including port `6379`, RDB persistence, `requirepass`, `maxclients 10000`, and default Redis settings.
   - Creates `/etc/redis/6379.conf.breadcrumb` when absent, preventing Chef from overwriting the configuration during later converges.
   - Renders the applicable service definition:
     - systemd: `redis@.service.erb` to `/lib/systemd/system/redis@6379.service`, creates `/etc/tmpfiles.d/redis@6379.conf`, and runs `systemctl daemon-reload` when the unit changes.
     - init.d: `redis.init.erb` to `/etc/init.d/redis6379`.
     - Upstart: `redis.upstart.conf.erb` to `/etc/init/redis6379.conf`.
     - FreeBSD rc: `redis.rcinit.erb` to `/usr/local/etc/rc.d/redis6379`.
   - Creates service `redis@6379` on systemd or `redis6379` on other supported job-control systems.
   - Resources: `redisio_configure` custom resource (1), `service` (1).

9. **enable** (`migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/enable.rb`):
   - Processes Redis instance **6379**.
   - Adds `start` and `enable` actions to `service[redis@6379]` on systemd or `service[redis6379]` on other supported job-control systems.
   - Resources: modifies the existing Redis service resource; no new standalone service resource declaration.

For the Ansible implementation, notify a Redis restart handler whenever `/etc/redis/6379.conf` changes, including changes caused by removal of the five post-processing workaround directives. Reload systemd whenever `/lib/systemd/system/redis@6379.service` changes.

## Dependencies

**External cookbook dependencies**: `memcached` version constraint `~> 6.0`; `redisio`.

**System package dependencies**: `tar`; build toolchain represented by Chef `build_essential`; Redis source archive `redis-3.2.11.tar.gz`; if package mode is explicitly enabled, `redis-server` on Ubuntu/Debian or `redis` on RHEL/CentOS.

**Service dependencies**: Memcached service for **memcached**; Redis instance service `redis@6379` on systemd hosts or `redis6379` on other supported job-control systems; vendor Redis service `redis-server` on Ubuntu/Debian or `redis` on RHEL/CentOS must remain stopped and disabled.

## Credentials

**Detection Summary**: 1 active credential detected across 1 file. The Redis provider supports optional Chef data-bag password lookup, but this cookbook does not configure the required data-bag attributes.

**Source**:
  - **Provider**: Hardcoded
  - **URL**: None
  - **Path**: None

### Redis Authentication Password
- **Variable(s)**: `node['redisio']['servers'][0]['requirepass']`
- **Source file(s)**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded attribute value: `redis_secure_password_123`
- **Usage context**: Passed to Redis instance **6379**, rendered in `/etc/redis/6379.conf` as `requirepass`, and used by Redis clients for authentication.

### Optional Redis Data-Bag Password Capability
- **Variable(s)**: `data_bag_name`, `data_bag_item`, `data_bag_key`
- **Source file(s)**: `migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/providers/configure.rb`
- **Current storage**: Not configured by this cookbook. When all three values are configured, the provider retrieves the secret with `data_bag_item(...)` and assigns it to both `requirepass` and `masterauth`.
- **Usage context**: Redis client authentication and Redis replication authentication.

Use an AAP credential, Ansible Vault, or organization-approved external secret manager for the replacement Redis password. Do not place the current password in playbooks, inventory, or source control. Apply `no_log: true` to Ansible tasks where the password could be exposed.

## Checks for the Migration

**Files to verify**: `/var/log/redis`; `/etc/redis`; `/etc/redis/6379.conf`; `/etc/redis/6379.conf.breadcrumb` if preserving Chef one-time-render behavior; `/var/lib/redis`; `/var/run/redis/6379`; `/etc/pam.d/su` on Debian-family systems; `/etc/pam.d/sudo` on Debian-family systems; `/etc/tmpfiles.d/redis@6379.conf` on systemd; `/lib/systemd/system/redis@6379.service` on systemd; `/etc/init.d/redis6379` on init.d hosts; `/etc/init/redis6379.conf` on Upstart hosts; `/usr/local/etc/rc.d/redis6379` on FreeBSD rc hosts.

**Service endpoints to check**: **memcached** on TCP `11211` and UDP `11211`, listening on `0.0.0.0`; **6379** on TCP `6379`, with no Unix socket configured. Redis has no explicitly configured `bind` directive; verify effective exposure against the deployed Redis version and host networking configuration.

**Templates rendered**:
- `redis.conf.erb` → `/etc/redis/6379.conf`: 1 render for **6379**.
- `redis@.service.erb` → `/lib/systemd/system/redis@6379.service`: 1 render when `job_control` is `systemd`.
- `redis.init.erb` → `/etc/init.d/redis6379`: 1 render when `job_control` is `initd`.
- `redis.upstart.conf.erb` → `/etc/init/redis6379.conf`: 1 render when `job_control` is `upstart`.
- `redis.rcinit.erb` → `/usr/local/etc/rc.d/redis6379`: 1 render when `job_control` is `rcinit`.
- Redis ulimit template → `/etc/pam.d/su`: 1 render on Debian-family systems.

## Pre-flight checks:
```bash
# ----- Memcached instance: memcached -----

# Service and process status
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached
pgrep -a memcached

# TCP and UDP endpoint checks
ss -ltnp | grep ':11211'
ss -lunp | grep ':11211'
nc -vz 127.0.0.1 11211

# Memcached protocol health check; should return STAT lines and END.
printf 'version\r\nstats\r\nquit\r\n' | nc -w 3 127.0.0.1 11211

# Confirm expected listener exposure and process settings.
ss -ltnp | grep '0.0.0.0:11211'
ps -eo pid,args | grep '[m]emcached'
# Verify memory 64 MB, port 11211, and connection limit 1024 as supported by target packaging.


# ----- Redis instance: 6379 -----

# Service and process status for systemd hosts
systemctl status redis@6379
systemctl is-enabled redis@6379
systemctl is-active redis@6379
pgrep -a redis-server

# Confirm the Redis endpoint.
ss -ltnp | grep ':6379'
nc -vz 127.0.0.1 6379

# Authentication and cache health.
# Replace $REDIS_PASSWORD with the AAP-managed secret used by the Ansible deployment.
REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -h 127.0.0.1 -p 6379 PING
# Expected output: PONG

REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -h 127.0.0.1 -p 6379 INFO server | grep '^redis_version:'
REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -h 127.0.0.1 -p 6379 INFO persistence | grep -E '^(rdb_last_save_time|aof_enabled):'
REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -h 127.0.0.1 -p 6379 INFO clients | grep '^connected_clients:'

# Confirm unauthenticated access is denied.
redis-cli -h 127.0.0.1 -p 6379 PING
# Expected output: NOAUTH Authentication required.

# Validate required directories and configuration.
test -d /var/log/redis
test -d /etc/redis
test -d /var/lib/redis
test -d /var/run/redis/6379
test -f /etc/redis/6379.conf

grep -E '^port 6379$' /etc/redis/6379.conf
grep -E '^requirepass ' /etc/redis/6379.conf
grep -E '^dir /var/lib/redis$' /etc/redis/6379.conf
grep -E '^databases 16$' /etc/redis/6379.conf
grep -E '^maxclients 10000$' /etc/redis/6379.conf

# Confirm the five Chef post-processing removals are preserved if required.
! grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf

# Validate RDB snapshot policy.
grep -E '^save (900 1|300 10|60 10000)$' /etc/redis/6379.conf

# Validate the systemd unit and PID-directory tmpfiles configuration.
systemctl cat redis@6379
cat /etc/tmpfiles.d/redis@6379.conf
systemctl show redis@6379 -p LimitNOFILE

# Check Redis logs.
journalctl -u redis@6379 -n 100 --no-pager
journalctl -u redis@6379 -p warning..alert --no-pager

# Resource and data-path checks.
ps -o pid,user,group,cmd -C redis-server
ls -ld /var/lib/redis /var/run/redis/6379 /var/log/redis

# Confirm vendor Redis service remains disabled on applicable platforms.
systemctl is-enabled redis-server 2>/dev/null || true
systemctl is-active redis-server 2>/dev/null || true
systemctl is-enabled redis 2>/dev/null || true
systemctl is-active redis 2>/dev/null || true
```