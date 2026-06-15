# ansible-homelab-automation

Opinionated Ansible automation for a Proxmox homelab, demonstrating provisioning, dynamic inventory, backup-gated updates, and reproducible infrastructure.

> **Note:** This repo was built for a specific homelab environment and sanitized
> for publication. Variable names, group structures, and playbook logic reflect
> my exact setup. Treat it as a reference and starting point, not a drop-in solution.

This repo demonstrates:

- **Proxmox API provisioning** — spinning up a Debian LXC container from a template
  clone, configuring networking, and bootstrapping it from zero to fully managed in
  one playbook run
- **Dynamic inventory via the Proxmox API** — the `community.proxmox.proxmox` plugin
  auto-discovers all running containers and VMs, so you never maintain a host list by hand
- **PBS backup-gated updates** — `update.yml` queries Proxmox Backup Server before
  touching any container; if the most recent backup is older than 24 hours the play
  aborts, ensuring every update has a restore point
- **Serial rollout with block/rescue rollback guidance** — updates run `serial: 3`
  across the fleet, and any upgrade failure surfaces the snapshot name so you can
  roll back in the Proxmox UI in under a minute
- **Idempotent role composition** — `base`, `admin_user`, and `ansible_user` roles
  can be re-applied to any container at any time without side effects

---

## Repository layout

```
ansible-homelab-automation/
├── provision.yml          # Provision + configure a new LXC container end-to-end
├── update.yml             # PBS-gated, snapshotted fleet update
├── ansible.cfg            # Inventory path, SSH key, vault config
├── inventory/
│   ├── inventory.yml      # Static group definitions
│   └── proxmox.yml        # Dynamic Proxmox API inventory plugin config
├── group_vars/
│   └── all/
│       ├── vars.yml       # Non-secret shared variables (node names, storage, etc.)
│       └── vault.yml      # Vault-encrypted secrets template (see below)
└── roles/
    ├── base/              # Package install + MOTD on every container
    ├── ansible_user/      # Ansible service account + SSH key deployment
    └── admin_user/        # Break-glass sudo account (password in vault)
```

---

## How to adapt this to your environment

### 1. Prerequisites

```bash
# Install required collections
ansible-galaxy collection install community.proxmox ansible.posix

# Python dependencies (install via pipx inject ansible-core or pip)
pip install proxmoxer requests
```

The playbooks in this repo were built alongside the
[Learn Linux TV Ansible series](https://www.youtube.com/playlist?list=PLT98CRl2KxKEUHie1m24-wkyHpEsa4Y70) —
highly recommended if you're starting from scratch.

### 2. Proxmox API token

Create an API token in the Proxmox UI:
`Datacenter → Permissions → API Tokens → Add`

Give it `PVEAdmin` or a custom role with at minimum:
`VM.Allocate`, `VM.Config.Network`, `VM.PowerMgmt`, `Datastore.AllocateSpace`

Export the secret before running any playbook:

```bash
export HOMELAB_PROXMOX_TOKEN_SECRET="your-token-secret-here"
```

### 3. Configure variables

Edit `group_vars/all/vars.yml`:

| Variable | What to set |
|---|---|
| `proxmox_node` | Your Proxmox node name (shown in the UI) |
| `proxmox_template_vmid` | VMID of your Debian template container |
| `proxmox_storage` | Storage pool for new container disks |
| `proxmox_network_bridge` | Network bridge (default: `vmbr0`) |
| `pbs_datastore` | Your PBS datastore name |

Update `inventory/proxmox.yml`:
- Set `url` to your Proxmox API endpoint
- Set `token_id` to match the token you created
- Update the `hostnames` suffix to match your internal DNS domain

Update `inventory/inventory.yml`:
- Replace placeholder host names with your actual container/VM hostnames
- Mark hosts with bind mounts using `has_bind_mount: true`

### 4. Vault setup

```bash
# Create a vault password file (keep this out of the repo)
echo "your-vault-password" > ~/.ansible_vault_pass
chmod 600 ~/.ansible_vault_pass

# Uncomment the vault_password_file line in ansible.cfg

# Edit the vault template and encrypt it
cp group_vars/all/vault.yml group_vars/all/vault.yml.example
ansible-vault encrypt group_vars/all/vault.yml
```

The variables expected in the vault file:

| Variable | Purpose |
|---|---|
| `vault_proxmox_api_user` | Proxmox API user (e.g. `ansible@pve`) |
| `vault_proxmox_api_token_id` | API token ID |
| `vault_pbs_password` | PBS `ansible@pbs` account password |
| `vault_admin_password` | Break-glass admin password |
| `vault_ansible_user_password` | Ansible service account password |

The `admin_user` role hashes `vault_admin_password` before sending it to the host.

### 5. SSH key

Generate a dedicated key pair for Ansible:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/ansible -C "ansible automation key"
```

The public key path is set in `roles/ansible_user/defaults/main.yml`.

### 6. Run

```bash
# Check inventory is working
ansible-inventory --list | head -40

# Ping all containers
ansible linux_lxc -m ansible.builtin.ping

# Provision a new container (interactive prompts)
ansible-playbook provision.yml

# Update the fleet
ansible-playbook update.yml

# Single-host update
ansible-playbook update.yml --limit lxc-app-01
```

---

## What's not in this excerpt

This is a subset of a larger homelab automation project. Not included here:

- **DNS automation** — syncing a CSV-based host registry to AdGuard Home rewrites
  via the AdGuard API
- **Docker Compose lifecycle management** — pulling updated images and recreating
  changed stacks with the same PBS backup gate as `update.yml`
- **Snapshot cleanup** — removing `pre-update-*` snapshots older than 48 hours
- **Site playbook** — a top-level `site.yml` that orchestrates all roles across
  the full fleet

For the design decisions and story behind this project, see the accompanying article: [How I Automated My Homelab with Ansible](https://paulcomo.github.io/posts/how-i-automated-my-homelab-with-ansible/)

---

## License

MIT
