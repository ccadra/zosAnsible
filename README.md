# zosAnsible
Collection of Ansible Playbooks for mainframe related tasks

## Overview
This repository contains Ansible automation playbooks for managing IBM z/OS mainframe components, specifically CICS and z/OS Connect EE. The playbooks leverage the IBM z/OS Ansible collections to automate common operational tasks.

## Project Structure

```
zosAnsible/
├── cics/                          # CICS automation playbooks
│   ├── files/                     # CICS-related files and templates
│   │   └── cicsComplieLinkProc.j2 # JCL template for compile/link procedures
│   ├── playbooks/                 # CICS playbook collection
│   │   ├── inquireProgram.yml     # Query CICS program status
│   │   ├── installApiRequesterResources.yml  # Install API requester resources
│   │   ├── installProgram.yml     # Install CICS programs
│   │   └── updateProgram.yml      # Update existing CICS programs
│   └── vars/                      # CICS variable definitions
│       ├── common.yml             # Common CICS variables (CMCI port, scheme)
│       └── updateProgram.yml      # Variables for program updates
│
├── zosConnect/                    # z/OS Connect EE automation
│   ├── files/                     # z/OS Connect configuration files
│   ├── playbooks/                 # z/OS Connect playbook collection
│   │   ├── deployAPI.yml          # Deploy APIs to z/OS Connect
│   │   ├── deprovisionServer.yml  # Remove z/OS Connect server instances
│   │   ├── provisionServer.yml    # Create new z/OS Connect server instances
│   │   └── remoteDeployAPI.yml    # Remote API deployment
│   ├── vars/                      # z/OS Connect variable definitions
│   │   ├── common.yml             # Common variables (directories, install paths)
│   │   ├── deployAPI.yml          # API deployment variables
│   │   └── provisionServer.yml    # Server provisioning variables
│   └── README.md                  # z/OS Connect specific documentation
│
└── environments/                  # Environment-specific configurations
    ├── ASG/                       # ASG environment
    │   └── group_vars/
    └── example/                   # Example/template environment
        └── group_vars/
            ├── all.yaml           # z/OS environment variables (ZOAU, Python, Java paths)
            └── inventory.yml      # Ansible inventory configuration
```

## Prerequisites

### Required Software on z/OS Target Systems
- **ZOAU** (Z Open Automation Utilities)
- **Python** (3.x)
- **Java** (for z/OS Connect)
- **Open Enterprise Foundation (OEF)**

### Ansible Collections
- `ibm.ibm_zos_core`    - Core z/OS modules
- `ibm.ibm_zos_cics`    - CICS management modules
- `ibm.ibm_zos_connect` - z/OS Connect management modules

Install required collections:
```bash
ansible-galaxy collection install ibm.ibm_zos_core
ansible-galaxy collection install ibm.ibm_zos_cics
ansible-galaxy collection install ibm.ibm_zos_connect
```

## Configuration

### Environment Setup
1. Copy the example environment:
   ```bash
   cp -r environments/example environments/your-environment
   ```

2. Edit `environments/your-environment/group_vars/all.yaml` with your z/OS paths:
   - `ZOAU`: Path to ZOAU installation
   - `PYZ`: Path to Python installation
   - `JAVA`: Path to Java installation
   - `OEF`: Path to Open Enterprise Foundation installation

3. Configure your inventory in `environments/your-environment/group_vars/inventory.yml`

### CICS Configuration
Edit `cics/vars/common.yml` to set:
- `cmci_port`: CICS Management Client Interface port (default: 4445)
- `scheme`: Connection scheme (http/https)

### z/OS Connect Configuration
Edit `zosConnect/vars/common.yml` to configure:
- `serversDirectory`: Directory for server configurations
- `installDirectory`: z/OS Connect product installation path
- `applName`: RACF application name for security credentials

## Usage

### CICS Operations

#### Install a CICS Program
```bash
ansible-playbook -i environments/your-environment/inventory.yml cics/playbooks/installProgram.yml
```

#### Update a CICS Program
```bash
ansible-playbook -i environments/your-environment/inventory.yml cics/playbooks/updateProgram.yml
```

#### Inquire Program Status
```bash
ansible-playbook -i environments/your-environment/inventory.yml cics/playbooks/inquireProgram.yml
```

#### Install API Requester Resources
```bash
ansible-playbook -i environments/your-environment/inventory.yml cics/playbooks/installApiRequesterResources.yml
```

### z/OS Connect Operations

#### Provision a New Server
```bash
ansible-playbook -i environments/your-environment/inventory.yml zosConnect/playbooks/provisionServer.yml
```

#### Deploy an API
```bash
ansible-playbook -i environments/your-environment/inventory.yml zosConnect/playbooks/deployAPI.yml
```

#### Remote API Deployment
```bash
ansible-playbook -i environments/your-environment/inventory.yml zosConnect/playbooks/remoteDeployAPI.yml
```

#### Deprovision a Server
```bash
ansible-playbook -i environments/your-environment/inventory.yml zosConnect/playbooks/deprovisionServer.yml
```

## Troubleshooting

### Common Issues
- **Connection Failures**: Verify CMCI port and scheme settings in `cics/vars/common.yml`
- **Path Errors**: Ensure all paths in `environments/*/group_vars/all.yaml` are correct for your z/OS system
- **Permission Issues**: Verify RACF/security permissions for the Ansible user
- **Encoding Problems**: Check `_BPXK_AUTOCVT` and `_CEE_RUNOPTS` settings

## Contributing

When adding new playbooks:
1. Place them in the appropriate component directory (`cics/` or `zosConnect/`)
2. Add corresponding variable files in the `vars/` subdirectory
3. Update this README with usage examples
4. Test thoroughly in a non-production environment

## Resources

- [IBM z/OS Ansible Documentation](https://docs.ansible.com/ansible/latest/os_guide/intro_zos.html)
- [IBM z/OS Core Collection](https://galaxy.ansible.com/ibm/ibm_zos_core)
- [IBM CICS Collection](https://galaxy.ansible.com/ibm/ibm_zos_cics)
- [IBM z/OS Connect Collection](https://galaxy.ansible.com/ibm/ibm_zos_connect)