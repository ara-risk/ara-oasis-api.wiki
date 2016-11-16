## Installation with Docker containers:
### Prerequisites on the host server:
* Any Linux operating system
    * Recommended: Ubuntu 14.04+, RHEL / CentOS 7.x+, CoreOS, RancherOS
* Docker 1.12.x + 
* Docker compose 1.8 + 
* 32 + GB of RAM
* 12 + CPU Cores
* 500 GB of disk drive space

**Note:** The available RAM, CPU, and disk drive space available on the host will be the determining factor limiting the problem size(s) and number of runs that may be performed.  

### Inventory (your install should contain)
* ara-data.tar.gz
* ara-resources.tar.gz
* docker-compose.yml

### Extract Data and Resources
Copy the tar.gz files to the host server at a location on the server where you want data to be persisted.  The recommended locations would be `/var/www/oasis/ARA_DATA` and `/var/www/oasis/resources`.  Using these paths will save you from needing to edit the `docker-compose.yml` file.  

Once completed your directory structure should look like the following:
```{bash}
$ ls /var/www/oasis/ARA_DATA/
aradata.db  flood  high_rise_factor.npy  stormsurge.db  terrain.db  WindGridData.db

$ls /var/www/oasis/resources/
clearhistory  databases  temp  uploadedfiles  vidxref_template.db
```


### Pull the ARA Docker images and start the containers
Copy the docker-compose.yml file to your host server. 

You should have a Docker account that has been granted permission to pull images from the private Oasis Docker Hub.  Log into that account with the following command and provide your credentials when prompted:
```{bash}
docker login
```

If you installed the `ara-resources.tar.gz` and `ara-data.tar.gz` files somewhere other than the recommended install path you will need to edit the docker-compose.yml file and change the volume mounts `/var/www/oasis/ARA_DATA` and `/var/www/oasis/resources` to match your install path.

```{bash}
docker-compose up -d
```
**Note**: The first time you start the containers Docker will download the containers from the coreoasis Docker hub.  The time this will take varies based on your internet connection but should not take more than a few minutes.  Each container is ~ 200MB in size.

### Verify the containers are running
To verify the containers started correctly execute the following docker command and review the status:
```{bash}
docker ps -a
```

That's it! The ARA, Inc. HurLoss API is now ready to be used by the Oasis Loss Modelling Framework.


***

## Installation with Ansible on a "bare-metal" server:
ARA, Inc. Oasis API and compute nodes are able to be deployed in an automated fashion using the provided Ansible installation script.  Depending on your license type you may be permitted to install the API and compute software on one or many servers.  

### Prerequisites on the target server
* Ubuntu 16.04, Red Hat Enterprise Linux 7.x or CentOS 7.x
* Python 2.7.x (needs to be configured as default on Ubuntu 16.04)

### Prerequisites on the machine you'll be deploying from
* sshpass if deploying to remote servers with password authentication
* Ansible 2.x (this may be the target server in a single server instance)
* Access to an account on the target server that has administrative privileges via sudo

To install the prerequisites on the machine you will be deploying from execute the following commands:
**Ubuntu:**
``` bash
sudo apt-get install sshpass ansible
```
**RHEL/CentOS:**
``` bash
sudo yum install sshpass ansible
```
### Configuring your installation
Along with the software you will have received an Ansible installation script located in the "install" directory.  Within the install directory there is a file located at: ```./group_vars/all``` and another located at ```./hosts``` These are the only two files you need to modify.

```./group_vars/all``` looks like the following and consists of the API configuration parameters: 
``` yaml
---
httpd_port: 8000
user_to_run_as: ara
install_dir: /var/www
serial_number: 3uVW-76fR-Vwat-hOPC-API
gul_serial_number: 3uQS-74Rh-hawL-KXZh-GUL
use_ssl: "true"
```
Any changes to the default other than the installation directory will require coordination with the person installing the Oasis Loss Modelling Framework so that it may be configured to call the ARA Oasis REST API correctly.  For example, if you change the port this API listens on from 8000 to another value then the Oasis LMF services will need to be configured to run against the port you have selected.

```./hosts``` looks like the following and consists of entries for each server you will be installing the API on:
```
[apiserver]
localhost        ansible_connection=local
your-server-name ansible_connection=ssh     ansible_user=adminuser
```

Once you have modified your hosts file and made any necessary configuration changes you may then run the Ansible script to deploy and configure your server automatically with one of the following commands.

### Local Installation on Ubuntu
```
sudo ansible-playbook -i hosts install-all.yml -K
```
You will be prompted for the sudo password of the local and remote users.  The remote user password should be that of the user specified in your hosts file, ```ansible_user=adminuser``` in the preceding example.  The Ansible script will then deploy and configure the software, reporting the status of each installation and configuration step as the deployment script progresses.

### Local Installation on RHEL/CentOS 7.x
```
ansible-playbook -i hosts install-all.yml -K
```
You will be prompted for the sudo password of the user specified in your hosts file, ```ansible_user=adminuser``` in the preceding example.  The Ansible script will then deploy and configure the software, reporting the status of each installation and configuration step as the deployment script progresses.


### Remote Installation over SSH
```
ansible-playbook -i hosts install-all.yml --ask-pass -K
```

You will be prompted for the sudo and ssh passwords of the user specified in your hosts file, ```ansible_user=adminuser``` in the preceding example.  The Ansible script will then deploy and configure the software, reporting the status of each installation and configuration step as the deployment script progresses.

**Please Note:** Some of the steps in the install process may take quite a long time depending on the speed of your network and internet connections.  There are many dependencies that are installed by your package managing system and the footprint of the ARA, Inc. data is ~ 50 GB of data; that will take some time to copy to the target server.

### Verifying everything installed correctly
If you received any errors reported by the Ansible install script it may be as simple as re-running the script to finish the install.  In the event you receive an error or warning about an invalid checksum after one of the steps then simply re-run the Ansible installation script - this type of error occurs for reasons related to your network and/or timeout and it is safe to re-run the Ansible installation script.  The script will simply skip steps that were already completed.

At the completion of the install script, Ansible reports a "PLAY RECAP" with a list of steps that are listed as: OK, changed, unreachable, or failed.  As long as you do not have any unreachable or failed items then you may proceed to verify the installation by pointing a web browser, curl, or wget to one of the servers you deployed to: ```https://your-server-name:8000``` and you should be greeted with the message ```The ARA, Inc. Oasis REST API is up and running!```

Additionally, you may log into the server you deployed to and check the status of the newly deployed services with the following commands:
``` bash
sudo systemctl status ara_api_server
sudo systemctl status ara_api_worker
```
Both services should report that they are active and running; the output from the above commands should look like the following:
![service status screen shot](https://github.com/ara-risk/ara-oasis-api/blob/master/api_server_status.png)

That's it! The ARA Oasis API is now ready to be used within the Oasis LMF system.