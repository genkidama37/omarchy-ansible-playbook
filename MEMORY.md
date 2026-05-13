# Ansible Laptop Setup Memory

## Connection Details
- **Target Host Alias:** `laptop_omarchy`
- **Secrets Location:** `group_vars/all.yml` (Encrypted)

## Common Commands

### Run Full Playbook
```bash
ansible-playbook -i inventory.ini setup_laptop.yml -K --ask-vault-pass
```

## Ansible Vault Usage

Step 1: Create and Encrypt your secrets
Run this command to create the file from the example:
```bash
cp group_vars/all.example.yml group_vars/all.yml
# Edit the file with your real data
ansible-vault encrypt group_vars/all.yml
```

Step 2: Edit your secrets (if needed later)
```bash
ansible-vault edit group_vars/all.yml
```

## Workflow for a New Laptop
1. **Clone the repo** on the new laptop.
2. **Setup environment**:
   ```bash
   cp inventory.example.ini inventory.ini
   cp group_vars/all.example.yml group_vars/all.yml
   ```
3. **Edit `group_vars/all.yml`** with the new laptop's details.
4. **Encrypt** it with `ansible-vault`.
5. **Run the playbook** as usual.

## Setup Notes
- **Group Vars:** We moved all secrets to `group_vars/all.yml`. Ansible loads this automatically *before* it tries to connect, which fixes the inventory parsing error.
- **Inventory:** The `inventory.ini` is now very simple, containing only the host alias `laptop_omarchy`.
- **Firewall:** UFW is enabled and restricted to allow SSH only from the local network (`192.168.0.0/24`).
- **Security:** Password authentication and Root login are disabled in `/etc/ssh/sshd_config`.
- **AUR Automation:** The user has passwordless `sudo` permission for `/usr/bin/pacman`. This allows `yay` to install packages non-interactively.
