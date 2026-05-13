# Omarchy Ansible Playbook

This Ansible playbook is used to configure base utilities, install tools from AUR (like `yay` and `Enpass`), set up a basic firewall with `ufw`, and deploy dotfiles on an Arch Linux laptop.

## Prerequisites

- Ansible installed on your local machine.
- SSH access to the target machine.
- Target machine running Arch Linux.

## Setup

1. Copy the example inventory:
   ```bash
   cp inventory.example.ini inventory.ini
   ```
2. Copy the example group variables:
   ```bash
   cp group_vars/all.example.yml group_vars/all.yml
   ```
3. Update `inventory.ini` and `group_vars/all.yml` with your own configuration.

4. **Encrypt** the file `group_vars/all.yml`  with `ansible-vault encrypt group_vars/all.yml`.
## Usage

Run the playbook with:

```bash
ansible-playbook -i inventory.ini setup_laptop.yml -K --ask-vault-pass
```

## Features

- Installs basic packages: `git`, `vim`, `htop`, `curl`, `stow`, `ufw`, `base-devel`.
- Installs `yay` for AUR management.
- Installs `Enpass` from AUR.
- Configures `ufw` (allows local SSH).
- Hardens SSH configuration (disables root login and password authentication).
- Clones and sets up dotfiles.

## License

This project is licensed under the terms of the **GPL-3.0 License**. See the [LICENSE](LICENSE) file for details.
