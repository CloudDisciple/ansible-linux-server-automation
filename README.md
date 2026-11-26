# Ansible Linux Server Automation

## Project Overview

This project demonstrates hands-on Linux server automation and configuration management using Ansible.

The lab uses a macOS system as the Ansible control node and a Red Hat Enterprise Linux 10 virtual machine as the managed node.

The objective is to automate common Linux system administration tasks, deploy and configure NGINX, and practice repeatable infrastructure management.

## Lab Architecture

| Component | Description |
|---|---|
| Control Node | macOS |
| Managed Node | RHEL 10.2 |
| Automation Tool | Ansible Core 2.22 |
| Connection | SSH |
| Privilege Escalation | sudo / become |
| Web Server | NGINX |
| Configuration Format | YAML and Jinja2 |

## Project Structure

```text
ansible-linux-server-automation/
├── README.md
├── .gitignore
├── inventory/
│   ├── hosts.ini.example
│   └── group_vars/
│       └── linux_servers.yml
├── playbooks/
│   ├── system-info.yml
│   ├── packages.yml
│   ├── services.yml
│   ├── deploy-config.yml
│   ├── users.yml
│   ├── groups.yml
│   ├── permissions.yml
│   ├── install-tools.yml
│   └── deploy-nginx.yml
├── files/
│   └── app.conf
└── templates/
    └── ansible-lab.conf.j2
```

## Automation Exercises

### System Information
- Gather system facts.
- Display hostname and operating system information.

### Package Management
- Manage packages using the DNF module.
- Install administration tools.
- Use loops to manage multiple packages.

### Service Management
- Manage Linux services using systemd.
- Ensure services are enabled and running.

### User and Group Management
- Create Linux users.
- Create groups.
- Manage supplementary group membership.

### File and Permission Management
- Create directories.
- Deploy configuration files.
- Configure ownership and permissions.
- Use variables for reusable configuration.

### NGINX Deployment
- Install NGINX.
- Deploy a custom NGINX configuration using Jinja2.
- Validate configuration syntax.
- Use handlers to reload NGINX when configuration changes.
- Verify HTTP service availability.

## Ansible Concepts Practiced

- Inventory management
- SSH connectivity
- YAML playbooks
- Ansible modules
- Variables
- Loops
- Handlers
- Jinja2 templates
- Privilege escalation
- Idempotency
- Configuration management

## Running the Project

1. Install Ansible on the control node.
2. Copy `inventory/hosts.ini.example` to `inventory/hosts.ini`.
3. Update the inventory with your managed server's address and SSH username.
4. Verify connectivity:

```bash
ansible linux_servers -i inventory/hosts.ini -m ping
```

5. Execute a playbook:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/deploy-nginx.yml -K
```

## Verification

Verify NGINX configuration:

```bash
ansible linux_servers -i inventory/hosts.ini -m command -a "nginx -t" -b -K
```

Verify the HTTP response:

```bash
ansible linux_servers -i inventory/hosts.ini -m uri -a "url=http://127.0.0.1:8080 return_content=true"
```

## Key Learning Outcomes

This project provided hands-on experience with Linux administration, Ansible automation, service configuration, user and permission management, and repeatable infrastructure deployment.

## Future Improvements

- Implement Ansible Vault for sensitive information.
- Expand automation to multiple managed nodes.
- Organize playbooks into reusable Ansible roles.
- Add automated testing and validation.
- Integrate automation into a CI/CD pipeline.

## Disclaimer

This is a personal learning project developed in a virtualized lab environment. It is intended to demonstrate practical learning and automation exercises, not production deployment experience.
