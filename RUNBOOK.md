# Runbook: LAMP Stack (phpIPAM) — Ubuntu

## Purpose
Automate LAMP + phpIPAM deployment on an Ubuntu VM for demo and practice.

## Pre-reqs
- Ubuntu VM reachable (e.g., 192.168.56.21) with `vagrant` user.
- Control node has Ansible and `community.mysql` collection installed.

## Steps
1) Edit `inventories/prod/hosts.yml` with the Ubuntu VM IP.
2) Install collection:
   ```bash
   ansible-galaxy collection install -r collections/requirements.yml
   ```
3) Run:
   ```bash
   ansible-playbook -i inventories/prod/hosts.yml playbooks/lamp.yml -e db_root_password=ChangeMe!
   ```
4) Validate:
   ```bash
   curl -I http://<ubuntu_vm_ip>/
   ```

## Rollback
- Disable vhost:
  ```bash
  sudo a2dissite phpipam.conf && sudo systemctl reload apache2
  ```
- Drop DB:
  ```bash
  sudo mysql -uroot -p -e "DROP DATABASE phpipam;"
  ```
