# Learning Ansible

A hands-on Ansible lab covering local playbooks, roles, templates, Vault, error handling, and remote Nginx configuration on Ubuntu and Amazon Linux hosts.

## What this lab demonstrates

- Static inventory groups and SSH connection settings
- Playbooks, tasks, modules, variables, facts, conditions, loops, and tags
- Idempotent file and package management
- Roles with defaults, tasks, handlers, and templates
- Ansible Vault for encrypted training data
- `block`, `rescue`, and `always` for a controlled failure example
- Remote configuration of Nginx and an HTTP health check

Terraform infrastructure is managed in a separate learning project. This repository contains the Ansible configuration that runs against the hosts after they exist.

## Repository map

- `site.yml` runs the local practice role and a few short concept exercises.
- `roles/practice_setup/` demonstrates the standard role layout.
- `advanced-practice.yml` demonstrates a play variable, a registered command result, and failure handling.
- `troubleshooting-demo.yml` simulates a failed health check and shows `rescue` and `always`.
- `nginx.yml` installs and configures Nginx on the `web` and `app` inventory groups.
- `templates/nginx-site.conf.j2` is the Nginx server-block template.
- `templates/message.txt.j2` is an earlier standalone template example. The role uses its own copy under `roles/practice_setup/templates/`.
- `vars/demo_vault.yml` contains encrypted practice data. The Vault password is not stored in this repository.
- `inventory.ini.example` documents the inventory shape without live host details. The real `inventory.ini` is ignored by Git.

## Requirements

- Ansible installed on the control node (the lab was run from Fedora).
- SSH access and Python on each managed Linux host.
- Privilege escalation (`become`) for package, configuration, and service tasks.
- Nginx available from the managed host's package repositories.

## Set up an inventory

Copy the example and replace its placeholders with your own host addresses and private-key path:

```bash
cp inventory.ini.example inventory.ini
```

`inventory.ini` is intentionally ignored by Git because it contains live host details. Keep private SSH keys and Vault password files outside the repository. Do not commit AWS credentials.

Test remote connections:

```bash
ansible -i inventory.ini web -m ansible.builtin.ping
ansible -i inventory.ini app -m ansible.builtin.ping
```

## Run the local exercises

The local practice play loads an encrypted vars file, so provide the Vault password when running it:

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

The two failure-handling examples intentionally simulate a failure. They target only `local` and do not change system state:

```bash
ansible-playbook -i inventory.ini advanced-practice.yml
ansible-playbook -i inventory.ini troubleshooting-demo.yml
```

## Configure Nginx on the remote hosts

Review the playbook first, then apply it:

```bash
ansible-playbook -i inventory.ini nginx.yml --syntax-check
ansible-playbook -i inventory.ini nginx.yml --check --diff
ansible-playbook -i inventory.ini nginx.yml
```

Check mode previews supported changes; it does not install packages. A later service task can therefore behave differently during a check-mode run if Nginx is not installed yet.

Verify the local HTTP response on each managed host:

```bash
ansible -i inventory.ini 'web:app' -m ansible.builtin.uri \
  -a 'url=http://127.0.0.1 return_content=true status_code=200'
```

For access from outside AWS, the security group attached to the host must allow inbound TCP port 80. Keep SSH restricted to a trusted source CIDR.

## Vault note

`vars/demo_vault.yml` is encrypted training data. Run `site.yml` with `--ask-vault-pass`, or use another protected password source. Never commit the Vault password file. Encrypting a file protects it at rest; it does not make it safe to print decrypted values in task output.

## Scope

This is a learning repository, not a production role. Review the target OS, package source, network access, and failure behavior before adapting the examples to a production environment.
