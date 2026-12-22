# ansible
Ansible Quick Reference Guide
This guide covers essential Ansible commands for installation, running ad-hoc tasks, executing playbooks, creating roles, and managing secrets with Ansible Vault.
-----
# 1. Installation
Install Ansible using `yum` (for RHEL/CentOS/Amazon Linux systems):
```bash
yum install ansible -y
```
---
# 2. Ad-Hoc Commands
Check Connectivity (Ping)
Verify connectivity to all hosts defined in your inventory file:
```bash
ansible -i <inventory_file> all -m ping
```
Run Ad-Hoc Modules
Run commands against specific hosts or groups (e.g., `all`, `webservers`, `dbservers`) using a module (e.g., `shell`, `command`, `copy`):
```bash
ansible -i <inventory_file> <host_group> -m <module> -a "<ad-hoc_command>"
```
Example:
```bash
ansible -i hosts webservers -m shell -a "uptime"
```
---
# 3. Running Playbooks
Execute an Ansible playbook using a specified inventory file:
```bash
ansible-playbook -i <inventory_file> <playbook_file.yml>
```
---
# 4. Roles Management
Initialize a new role directory structure using Ansible Galaxy:
```bash
ansible-galaxy role init <role_name>
```
---
# 5. Ansible Vault (Managing Secrets)
Generate a random password directly into the file (if OpenSSL is installed):
```bash
openssl rand -base64 2048 > vault.pass
```
you can use this one also 
```bash
vi vault.pass
chmod 600 vault.pass
```
># **Note:** Make sure to add `vault.pass` to your `.gitignore` file so it is never committed to version control.
Create or Edit an Encrypted File
in <file.yaml> contain your pass and <vault.pass> is use to decrypt your <file.yaml> file 
```bash
ansible-vault <create,edit,decrypt> <file.yaml>
ansible-vault create --vault-password-file vault.pass <file.yml>
# or encrypt an existing file:
ansible-vault encrypt --vault-password-file vault.pass <file.yml>

ansible-vault <create|edit> <file.yml --vault-password-file vault.pass
```
To create a new encrypted file:
```bash
  ansible-vault create group_vars/all/pass.yml --vault-password-file vault.pass
  ```
To edit an existing encrypted file:
```bash
  ansible-vault edit group_vars/all/pass.yml --vault-password-file vault.pass
  ```
To pass the password to the playbook :
```bash
  ansible-playbook -i ansible-inventry playbook.yml --vault-password-file vault.pass
  ```