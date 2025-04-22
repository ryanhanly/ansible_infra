# Azure and AWS Update Management Ansible Playbook

This Ansible project helps manage update configurations for mixed cloud environments - specifically Azure and AWS hosts running Linux and Windows. The playbook automatically detects host types and configures the appropriate update management solutions.

## Features

- **Smart OS Detection**: Automatically detects Windows vs Linux hosts
- **Cloud Platform Grouping**: Manages hosts based on their cloud platform (Azure or AWS)
- **Azure Update Manager**: Configures AUM on Azure Linux hosts
- **Azure Arc + Azure Update Manager**: For AWS Linux hosts, installs and configures both Azure Arc and Azure Update Manager

## Project Structure

```
.
├── ansible.cfg                 # Ansible configuration
├── inventory.yml               # Host inventory with grouping
├── update-manager-playbook.yml # Main playbook
├── group_vars/                 # Group-specific variables
│   ├── all.yml                 # Common variables for all hosts
│   ├── all/vault.yml           # Encrypted sensitive variables
│   ├── azure_linux.yml         # Azure Linux host variables
│   ├── azure_windows.yml       # Azure Windows host variables
│   ├── aws_linux.yml           # AWS Linux host variables
│   └── aws_windows.yml         # AWS Windows host variables
└── README.md                   # This file
```

## Prerequisites

1. Ansible control node with Ansible 2.9+ installed
2. SSH access to Linux hosts
3. WinRM access to Windows hosts (if needed)
4. Azure service principal with appropriate permissions
5. For AWS hosts that will use Azure Arc:
   - Azure subscription
   - Resource group for Arc-enabled servers
   - Appropriate Azure RBAC permissions

## Configuration

1. Update the inventory with your actual hosts:
   ```
   cp inventory.yml inventory.yml.example
   vi inventory.yml
   ```

2. Configure your Azure and AWS credentials:
   ```
   vi group_vars/all.yml
   ```

3. Encrypt sensitive information:
   ```
   ansible-vault create group_vars/all/vault.yml
   ```
   Add the necessary secrets as shown in the vault.yml.example file.

## Usage

Run the playbook with:

```bash
ansible-playbook update-manager-playbook.yml
```

To run with vault-encrypted files:

```bash
ansible-playbook update-manager-playbook.yml --ask-vault-pass
```

Or if you have a vault password file:

```bash
ansible-playbook update-manager-playbook.yml --vault-password-file ~/.vault_pass.txt
```

## Host Grouping

The inventory is organized as follows:

- **azure**
  - **azure_linux**: Linux hosts in Azure
  - **azure_windows**: Windows hosts in Azure
- **aws**
  - **aws_linux**: Linux hosts in AWS
  - **aws_windows**: Windows hosts in AWS

## Extending the Playbook

The playbook is designed to be modular. To extend its functionality:

1. Add new tasks to handle additional requirements
2. Create new group-specific variables in the `group_vars` directory
3. Modify the inventory to include new host groups as needed

## Troubleshooting

If you encounter issues:

1. Run with increased verbosity: `ansible-playbook update-manager-playbook.yml -vvv`
2. Check connectivity to hosts: `ansible all -m ping`
3. Verify variable values: `ansible-inventory --list`


az login --service-principal -u "479bd166-4e88-4b05-8091-599ef34318e0" -p "{{ vault_azure_sp_secret }}" --tenant "479bd166-4e88-4b05-8091-599ef34318e0"