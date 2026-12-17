

## Adversarial Review Findings

**Agent:** No sshd config

**Summary:** Two critical findings were identified: the role modifies SSH daemon authentication configuration and creates a system group.

### [CRITICAL] tasks/security.yml, lines 97–105 and 107–115

SSH daemon configuration is modified. The role changes /etc/ssh/sshd_config to disable root login and password authentication, and notifies a handler to restart SSH. This is prohibited by the validation focus.

**Evidence:**
```
- name: Disable SSH root login
  ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: ^#?PermitRootLogin\s+.*$
    line: PermitRootLogin no
    state: present
    create: false
  when: nginx_multisite_disable_root_login | bool
  notify: Restart SSH

- name: Disable SSH password authentication
  ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: ^#?PasswordAuthentication\s+.*$
    line: PasswordAuthentication no
    state: present
    create: false
  when: not (nginx_multisite_password_authentication | bool)
  notify: Restart SSH
```

### [CRITICAL] tasks/ssl.yml, lines 9–12

A system group is added. The role creates the ssl-cert group; group creation is account-management activity and violates the restriction on adding or deleting users.

**Evidence:**
```
- name: Create SSL certificate group
  ansible.builtin.group:
    name: ssl-cert
    state: present
```

---