# Ansible Playbooks for Docker Setup

## Description

This repository contains Ansible inventory and playbooks used to install Docker on:

- Jenkins host
- App host

### Inventory

- `inventory/hosts.ini` describes Jenkins and App hosts:
  - Jenkins IP: `10.0.1.128`
  - App IP: `10.0.2.140`
  - SSH user: `ec2-user`

### Playbooks

- `playbooks/docker.yml` installs and configures Docker on both hosts.

## Usage

1. Place your SSH private key locally (path should match `ansible_ssh_private_key_file`).
2. Run:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/docker.yml

