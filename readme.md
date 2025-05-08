# Azure and AWS Update Management Ansible Playbook (Migration Version)

This Ansible project has been updated to remove all components related to the deprecated Log Analytics Agent (OMS Agent) which reached end of support in August 2024. The infrastructure is now ready for migration to the Azure Monitor Agent.

## Important Notice

**The original update management solution based on OMS Agent has been removed as it is deprecated.**

This repository has been updated to:
1. Remove all OMS agent installation and configuration steps
2. Remove Azure Update Management components that depend on OMS agent
3. Prepare for migration to Azure Monitor Agent (AMA)

## Project Structure

```
.
├── ansible.cfg                  # Ansible configuration
├── inventory.yml                # Host inventory with grouping
├── group_vars/                  # Group-specific variables
│   ├── all.yml                  # Common variables for all hosts
│   ├── azure_linux.yml          # Azure Linux host variables
│   ├── aws_linux.yml            # AWS Linux host variables
├── roles/
│   ├── common/                  # Common functionality for all systems
│   └── [deprecated roles have been removed]
└── README.md                    # This file
```

## Prerequisites

1. Ansible control node with Ansible 2.9+ installed
2. SSH access to Linux hosts
3. Azure service principal with appropriate permissions (if using Azure)

## Azure Monitor Agent Migration (TODO)

The next steps for this project will be to:

1. Implement Azure Monitor Agent (AMA) installation and configuration
2. Configure necessary data collection rules
3. Set up VM update management using the new Azure Update Manager

## Usage

For now, you can still use the playbook to detect cloud provider and OS information:

```bash
ansible-playbook vm-info.yml -e "target_server=servername"
```

## Troubleshooting

If you encounter issues:

1. Run with increased verbosity: `ansible-playbook vm-info.yml -vvv`
2. Check connectivity to hosts: `ansible all -m ping`
3. Verify variable values: `ansible-inventory --list`