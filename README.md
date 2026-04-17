# Ansible Network Playbooks

Idempotent Ansible playbooks for managing Cisco IOS, NX-OS, and Juniper network devices. Designed for consistency, repeatability, and safe day-2 operations.

## Playbooks

| Playbook | Purpose |
|---|---|
| `deploy_vlans.yml` | Provision VLANs consistently across all switches |
| `harden_devices.yml` | Apply security baseline (SSH v2, disable telnet, AAA, banners) |
| `backup_configs.yml` | Pull running configs and commit to git |
| `configure_ntp.yml` | Enforce NTP configuration fleet-wide |
| `configure_snmp.yml` | Enforce SNMPv3 and remove legacy community strings |
| `update_acls.yml` | Push standardized ACL templates |

## Project Structure

```
ansible-network-playbooks/
├── playbooks/
│   ├── deploy_vlans.yml
│   ├── harden_devices.yml
│   ├── backup_configs.yml
│   ├── configure_ntp.yml
│   └── configure_snmp.yml
├── inventory/
│   ├── hosts.ini
│   └── group_vars/
│       ├── all.yml
│       ├── cisco_ios.yml
│       └── nxos.yml
├── roles/
│   └── cisco_baseline/
│       ├── tasks/main.yml
│       └── templates/banner.j2
├── ansible.cfg
└── README.md
```

## Requirements

```bash
pip install ansible ansible-lint
ansible-galaxy collection install cisco.ios cisco.nxos junipernetworks.junos
```

## Usage

```bash
# Dry-run first (always)
ansible-playbook playbooks/harden_devices.yml --check --diff

# Apply
ansible-playbook playbooks/harden_devices.yml

# Target specific group
ansible-playbook playbooks/deploy_vlans.yml --limit core_switches
```

## Inventory

Edit `inventory/hosts.ini` with your device IPs. Store credentials in Ansible Vault:

```bash
ansible-vault create inventory/group_vars/all.yml
```

## Idempotency

All playbooks are designed to be run repeatedly without causing unintended changes. Use `--check --diff` to preview changes before applying.
