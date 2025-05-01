# Azure Update Management Status Role

This role checks the status of Azure Update Management components on target systems with extensive configuration options.

## Features

- Detects if OMS Agent is installed
- Checks if OMS Agent service is running
- Determines the correct OMS Agent service name with workspace ID
- Verifies if the agent is properly onboarded to a Log Analytics workspace
- Checks if Update Management configuration is present
- For AWS hosts, also checks Azure Arc agent status
- Supports configurable verbosity levels
- Checks status of multiple related services
- Exports status data as facts for reporting

## Requirements

- Ansible 2.9+
- SSH access to target Linux systems
- Target systems must be Azure Linux VMs or AWS Linux VMs (via Azure Arc)

## Role Variables

### Default Variables

The following variables can be customized (defined in `defaults/main.yml`):

| Variable | Description | Default |
|----------|-------------|---------|
| `verbose_output` | Enable detailed diagnostic output | `true` |
| `unsupported_systems_handling` | How to handle unsupported systems ('fail', 'warn', 'skip') | `warn` |
| `check_services` | List of services to check status | `['omsagent', 'himds', 'gcad', 'mdsd']` |
| `check_paths` | List of paths to check (with descriptions) | See defaults file |
| `show_workspace_details` | Show Log Analytics workspace details | `true` |
| `show_service_status` | Show service status details | `true` |
| `show_config_status` | Show configuration status | `true` |
| `show_update_schedule` | Show update schedule if configured | `true` |

### Shared Variables

This role uses variables defined in the `vars/main.yml` file, which should match those in the `aum_install` role:

- `automation_account_id`: ID of the Azure Automation account
- `log_analytics_workspace_id`: ID of the Log Analytics workspace
- `log_analytics_workspace_key`: Key for the Log Analytics workspace

### Output Variables

The role sets the following facts that can be used by other tasks:

- `aum_status`: A dictionary containing the comprehensive status information
  - `host`: The hostname
  - `os_type`: Operating system type (linux/windows/unknown)
  - `cloud_provider`: Cloud provider (azure/aws/unknown)
  - `check_time`: ISO timestamp of the check
  - `status`: Overall status (healthy/unhealthy)

## Supported Systems

The role can check Azure Update Management status on:

- **Azure Linux VMs**: Direct OMS agent and AUM installation
- **AWS Linux VMs**: Via Azure Arc with OMS agent and AUM

## Example Playbooks

### Basic Usage

```yaml
- name: Check Azure Update Management status
  hosts: all
  gather_facts: true

  tasks:
    - name: Set OS facts
      ansible.builtin.set_fact:
        is_linux: "{{ ansible_system == 'Linux' }}"
        is_windows: "{{ ansible_system == 'Win32NT' }}"

    - name: Get cloud provider information
      ansible.builtin.include_role:
        name: common
        tasks_from: cloud_info_linux.yml
      when: is_linux | bool

    - name: Check update management status
      ansible.builtin.include_role:
        name: aum_status
      when: is_linux | bool
```

### Advanced Usage with Custom Settings

```yaml
- name: Check Azure Update Management status with custom settings
  hosts: all
  gather_facts: true

  vars:
    # Custom role settings
    verbose_output: true
    unsupported_systems_handling: 'warn'
    check_services:
      - omsagent
      - mdsd
    check_paths:
      - path: /opt/microsoft/omsagent/bin/omsadmin.sh
        description: "OMS Agent binary"
      - path: /usr/bin/aum
        description: "Azure Update Manager binary"

  tasks:
    - name: Set OS facts
      ansible.builtin.set_fact:
        is_linux: "{{ ansible_system == 'Linux' }}"
        is_windows: "{{ ansible_system == 'Win32NT' }}"

    - name: Get cloud provider information
      ansible.builtin.include_role:
        name: common
        tasks_from: cloud_info_linux.yml
      when: is_linux | bool

    - name: Check update management status
      ansible.builtin.include_role:
        name: aum_status
      when: is_linux | bool

    # Use the exported facts
    - name: Report on unhealthy systems
      ansible.builtin.debug:
        msg: "System {{ inventory_hostname }} needs attention"
      when:
        - aum_status is defined
        - aum_status.status == 'unhealthy'
```

## Handling Special Cases

### Unsupported Systems

The role handles unsupported systems based on the `unsupported_systems_handling` variable:

- `fail`: Fails immediately with an error message
- `warn`: Shows a warning but continues with other hosts
- `skip`: Silently skips unsupported hosts

### Troubleshooting

If you see unexpected results:

1. Run with `verbose_output: true` to get detailed diagnostics
2. Check the status of individual services using `check_services`
3. Verify if the correct paths are detected using `check_paths`

## Integration with aum_install Role

This role is designed to work alongside the `aum_install` role:

1. Run `aum_status` first to check current state
2. Use `aum_install` only if needed
3. Run `aum_status` again to verify successful installation

See the `aum-main.yml` playbook for a complete example of this workflow.

## License

MIT