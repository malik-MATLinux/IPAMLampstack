# Ansible Project: LAMP Stack Deployment (phpIPAM) — Ubuntu Target

## Overview
Deploys a full **LAMP** stack (Apache, MariaDB, PHP) and installs phpIPAM on an Ubuntu server VM.

## Notes for home lab
- Target only the Ubuntu VM (e.g., `u1 192.168.56.21`).
- Uses MariaDB; manages root password via socket login first.
- Requires Ansible collection `community.mysql`.

## Quickstart
```bash
# On control node
cd lampstack
ansible-galaxy collection install -r collections/requirements.yml
ansible-playbook -i inventories/prod/hosts.yml playbooks/lamp.yml -e db_root_password=ChangeMe!
```
Access: `http://<ubuntu_vm_ip>/`

See [RUNBOOK.md](RUNBOOK.md).
