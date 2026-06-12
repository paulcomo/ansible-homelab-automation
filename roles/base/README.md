# Role: base

Applied to every LXC container after provisioning and on every fleet run.

## What it does

- Installs a minimal package set (`vim`, `curl`, `htop`, `git`, `apt-utils`)
- Deploys a dynamic MOTD showing hostname, OS, kernel, RAM, IP, and last managed date
- (Optional, commented out) Deploys a hardened `sshd_config` restricting SSH access to named users

## Variables

| Variable | Default | Description |
|---|---|---|
| `base_lab_user` | `labuser` | Default local username on containers |
| `base_motd_content` | `"Homelab - Managed by Ansible\n"` | MOTD header line |

## Templates

- `motd.j2` — dynamic MOTD populated from `ansible_facts`
- `sshd_config.j2` — hardened SSH config; disabled by default, enable in `tasks/main.yml`

## Dependencies

None.
