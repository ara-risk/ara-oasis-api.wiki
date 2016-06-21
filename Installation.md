ARA, Inc. Oasis API and compute nodes are able to be deployed in an automated fashion using a provided Ansible installation script.  Depending on your license type you may be permitted to install the API and compute software on one or many servers.  

### Prerequisites
* Ubuntu 16.04 with Python 2.7.x installed and configured as the default python or Red Hat Enterprise Linux 7.x or CentOS 7.x
* Python 2.7.x on the machine you will be deploying from 
* sshpass if deploying to remote servers with password authentication
* Ansible 2.x installed on the machine you will be deploying from (this may be the target server in a single server instance)
* Access to an account on the target server that has administrative privileges via sudo

### Configuring your installation
Along with the software you will have received Ansible installation scripts located in the "install" directory.  Within the install directory there is a file located at: ```./install/group_vars/all``` and another located at ```./install/hosts``` These are the only two files you need to modify.

```./install/group_vars/all``` looks like the following and consists of the API configuration parameters: 
```
---
httpd_port: 8000
user_to_run_as: ara
install_dir: /var/www
serial_number: 3uVW-76fR-Vwat-hOPC-API
gul_serial_number: 3uQS-74Rh-hawL-KXZh-GUL
use_ssl: "true"
```
Any changes to the default other than the installation directory will require coordination with the person installing the Oasis Loss Modelling Framework so that it may be configured to call the ARA Oasis REST API correctly.  

```./install/hosts``` looks lite the following and consists of entries for each server you will be installing the API on:
```
[apiserver]
localhost        ansible_connection=local
your-server-name ansible_connection=ssh     ansible_user=adminuser
```

Once you have modified your hosts file and made any necessary configuration changes you may then run the Ansible script to deploy and configure your server automatically with the following command:
```
ansible-playbook -v -i hosts install-all.yml --ask-pass -K
```
You will be prompted for the sudo and ssh passwords of the user specified in your hosts file, ```ansible_user=adminuser``` in the preceding example.  The Ansible script will then deploy and configure the software, reporting the status of each installation and configuration step as the deployment script progresses.

