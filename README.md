# Ansible Playbooks Collection (Windows / WinRM)

A small collection of Ansible playbooks for managing Windows hosts at scale over WinRM —
bootstrapping WinRM on machines that don't have it enabled, deploying and removing an MSI
agent, and a reusable SMTP test playbook. Built and used for fleet management of Windows
servers.

**No credentials, hostnames, or internal domains are committed.** Inventories are shipped
as `.example` templates, real inventories are git-ignored, and every playbook takes its
credentials from variables you supply via Ansible Vault or `--extra-vars`.

## Playbooks

| Playbook | What it does |
|---|---|
| `check_winrm.yml` | Detects Windows hosts where WinRM (5985) is closed and bootstraps it remotely via `wmiexec.py` (impacket over SMB). Records which hosts it enabled into `winrm_enabled_hosts.yml`. |
| `disable_winrm.yml` | Reads `winrm_enabled_hosts.yml` and disables WinRM again on exactly those hosts — clean revert of what `check_winrm.yml` turned on. |
| `install_agent.yml` | Copies an MSI to each host, installs/upgrades it silently (`/qn /norestart`), and verifies the service process is running. |
| `uninstall_agent.yml` | Uninstalls the agent via a one-shot SYSTEM scheduled task running the bundled uninstaller (works around uninstallers that can't run directly over WinRM). |
| `mailtest.yml` | Sends a test email through an SMTP relay — handy for validating notification setup. |

## The WinRM bootstrap pattern

A chicken-and-egg problem with Windows + Ansible: Ansible needs WinRM, but WinRM is often
off by default. This collection solves it by reaching in over SMB with `wmiexec.py` to turn
WinRM on, doing the work, then reverting:

```
check_winrm.yml  ──►  enables WinRM on hosts that lacked it  ──►  winrm_enabled_hosts.yml
                                                                         │
   (run install_agent.yml / your real playbooks over WinRM)             │
                                                                         ▼
disable_winrm.yml  ──►  reads that file  ──►  disables WinRM only on those hosts
```

## Requirements

- Ansible (with `pywinrm`: `pip install pywinrm`)
- `impacket` for `wmiexec.py` (used by the WinRM bootstrap): `pip install impacket`
- `ansible.windows` and `community.windows` collections:
  `ansible-galaxy collection install ansible.windows community.windows`
- `nc` (netcat) on the control node for port checks

## Setup

1. Copy an inventory template and fill in your hosts:
   ```bash
   cp inventory/windows.ini.example inventory/windows.ini
   ```
2. **Do not put plaintext passwords in the inventory.** Use Ansible Vault:
   ```bash
   ansible-vault create group_vars/windows/vault.yml
   # add: ansible_password: "your-password"
   ```
   …and run playbooks with `--ask-vault-pass`, or pass creds at runtime:
   ```bash
   ansible-playbook playbooks/check_winrm.yml \
     -e "winrm_domain=example.com winrm_user=Administrator winrm_password=$ADMIN_PW"
   ```

## Usage

```bash
# Bootstrap WinRM where it's off
ansible-playbook playbooks/check_winrm.yml -e "winrm_password=$ADMIN_PW"

# Deploy the agent (put your MSI at ../files/agent.msi)
ansible-playbook playbooks/install_agent.yml

# Revert WinRM on the hosts the bootstrap enabled
ansible-playbook playbooks/disable_winrm.yml -e "winrm_password=$ADMIN_PW"
```

## Security notes

- Credentials are never stored in source — supply them via Vault or `--extra-vars`.
- The `wmiexec` tasks use `no_log: true` so passwords don't appear in output or logs.
- `ansible_winrm_server_cert_validation=ignore` is for lab/self-signed setups; use proper
  certificates and validation in production.
- Real inventories, `ansible.log`, and `winrm_enabled_hosts.yml` are git-ignored.

## License

MIT — see [LICENSE](LICENSE).
