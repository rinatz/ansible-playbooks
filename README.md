# ansible-playbooks

[![license](https://img.shields.io/badge/LICENSE-MIT-blue.svg)](LICENSE)

This repository contains Ansible playbooks for provisioning a local development environment.

## Usage

Install Ansible:

```bash
sudo apt-get update
sudo apt-get install -y software-properties-common git
sudo apt-add-repository --yes ppa:ansible/ansible
sudo apt-get install -y ansible
```

Run the playbook. There is no need to clone this repository first:

```bash
ansible-pull -K -U https://github.com/rinatz/ansible-playbooks.git site.yml
```

`-K` asks for your `sudo` password at the start.

## Supported OS

- Ubuntu 24.04 LTS (Noble Numbat), including WSL
