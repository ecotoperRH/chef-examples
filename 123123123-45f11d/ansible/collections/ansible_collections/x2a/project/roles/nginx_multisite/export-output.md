# MIGRATION FAILED for nginx_multisite

**Failure Reason:** Molecule generation/validation failed: verify.yml assertions must check concrete expected behavior

## Migration Summary

- **Total items:** 25
- **Completed:** 15
- **Pending:** 9
- **Missing:** 0
- **Errors:** 1
- **Write attempts:** 1
- **Validation attempts:** 0

## Partial Validation Report

_Not run_

### Review Report

## Review Summary

### Findings
- [Ordering] High: `tasks/main.yml` and `tasks/default.yml` - Security tasks ran before nginx installation, while security configuration and fail2ban refer to nginx-owned files/services. - Fixed.
- [Missing prerequisites] High: `tasks/security.yml` - SSH configuration was modified without ensuring the OpenSSH server package or `/etc/ssh/sshd_config` existed. - Fixed by installing `openssh-server` and guarding SSH edits with `stat`.
- [Conditional dependency] Medium: `tasks/security.yml` - Fail2ban was always installed, enabled, and configured even when `nginx_multisite_fail2ban_enabled` was false. - Fixed by applying the variable condition to all fail2ban tasks.
- [Missing application/file prerequisites] High: `tasks/sites.yml` and role files - `copy` tasks referenced site index files that were absent from the generated role. - Fixed by adding the `test`, `ci`, and `status` index files.
- [Idempotency] Medium: `tasks/ssl.yml` - Certificate generation was guarded only by the certificate file, unlike the Chef source which required both certificate and key to exist. - Fixed by checking both files before generation.
- [Category 2: owning application] High: `/etc/ssh/sshd_config` was changed without ensuring its owning application existed. - Fixed by installing `openssh-server`.
- [Category 2: owning application] Low: nginx configuration, nginx service, fail2ban configuration/service, UFW commands, and SSL files were checked against their owning packages. Required packages are now installed by the role.
- [Argument specs] No issue found: `meta/argument_specs.yml` covers all defaults with matching types and values. No AAP credential injector file was present.

### Changes Made
- `tasks/main.yml`: Reordered execution so nginx is installed before security, SSL, and site configuration.
- `tasks/default.yml`: Applied the same corrected ordering as the main entry point.
- `tasks/security.yml`:
  - Split security package installation.
  - Added `openssh-server`.
  - Made fail2ban installation, service management, and configuration conditional.
  - Added SSH configuration existence detection.
  - Guarded SSH configuration edits against missing `/etc/ssh/sshd_config`.
- `tasks/ssl.yml`:
  - Added certificate and private-key existence checks.
  - Certificate generation now runs only when either required file is missing.
- `files/test/index.html`: Added the missing test site content.
- `files/ci/index.html`: Added the missing CI site content.
- `files/status/index.html`: Added the missing status site content.

### No Issues Found
- Invalid module parameters.
- Missing users or groups.
- Missing SSL directory prerequisites.
- Missing nginx package dependency.
- Missing argument specification coverage.
- Unhandled task-file includes.

### Molecule Test Generation

**Status:** generation_failed_unverified

Static generation/validation failed: verify.yml assertions must check concrete expected behavior

### Partial Checklist

## Checklist: nginx_multisite

### Templates
- [x] cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/templates/fail2ban.jail.local.j2 (complete)
- [x] cookbooks/nginx-multisite/templates/default/nginx.conf.erb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/templates/nginx.conf.j2 (complete)
- [x] cookbooks/nginx-multisite/templates/default/security.conf.erb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/templates/security.conf.j2 (complete)
- [x] cookbooks/nginx-multisite/templates/default/site.conf.erb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/templates/site.conf.j2 (complete)
- [x] cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/templates/sysctl-security.conf.j2 (complete)

### Recipes → Tasks
- [x] cookbooks/nginx-multisite/recipes/default.rb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/tasks/default.yml (complete)
- [x] cookbooks/nginx-multisite/recipes/security.rb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/tasks/security.yml (complete)
- [x] cookbooks/nginx-multisite/recipes/nginx.rb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/tasks/nginx.yml (complete)
- [x] cookbooks/nginx-multisite/recipes/ssl.rb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/tasks/ssl.yml (complete)
- [x] cookbooks/nginx-multisite/recipes/sites.rb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/tasks/sites.yml (complete)
- [x] cookbooks/nginx-multisite/recipes/default.rb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/tasks/main.yml (complete)

### Attributes → Variables
- [x] cookbooks/nginx-multisite/attributes/default.rb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/defaults/main.yml (complete)

### Structure Files
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/meta/main.yml (complete) - Created standard meta/main.yml
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/handlers/main.yml (complete)
- [x] cookbooks/nginx-multisite/attributes/default.rb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/meta/argument_specs.yml (complete)

### Molecule Testing
- [ ] N/A → ansible/run_nginx_multisite.yml (pending)
- [ ] N/A → ansible/molecule/requirements.yml (pending)
- [ ] N/A → ansible/molecule/README.md (pending)
- [ ] N/A → ansible/molecule/nginx_multisite/molecule.yml (pending)
- [ ] N/A → ansible/molecule/nginx_multisite/inventory/hosts.yml (pending)
- [ ] N/A → ansible/molecule/nginx_multisite/create.yml (pending)
- [ ] N/A → ansible/molecule/nginx_multisite/destroy.yml (pending)
- [ ] N/A → ansible/molecule/nginx_multisite/prepare.yml (pending)
- [ ] N/A → ansible/molecule/nginx_multisite/converge.yml (pending)
- [!] N/A → ansible/molecule/nginx_multisite/verify.yml (error) - verify.yml assertions must check concrete expected behavior


## Telemetry

```
Phase: migrate
Duration: 0.00s

Agent Metrics:
  AAP Collection Discovery: 5.07s
    Tokens: 30446 in, 296 out
    Tools: aap_list_collections: 1, aap_search_collections: 6
    collections_found: 0
  Credential Extractor: 1.24s
    Tokens: 14155 in, 47 out
  Export Planner: 14.29s
    Tokens: 57831 in, 2047 out
    Tools: add_checklist_task: 15, get_checklist_summary: 1, list_checklist_tasks: 1, list_directory: 1
  Ansible Role Writer: 97.53s
    Tokens: 1181653 in, 9279 out
    Tools: ansible_doc_lookup: 2, ansible_lint: 1, ansible_write: 10, list_checklist_tasks: 2, read_file: 11, update_checklist_task: 15, write_file: 5
    attempts: 1
    complete: True
    files_created: 15
    files_total: 25
  ReviewAgent: 72.23s
    Tokens: 312420 in, 11618 out
    Tools: ansible_write: 6, file_search: 2, list_directory: 11, read_file: 29, write_file: 3
  Molecule Test Generator: 53.43s
    Tokens: 104363 in, 9905 out
    Tools: ansible_lint: 3, ansible_role_check: 3, write_file: 3
```