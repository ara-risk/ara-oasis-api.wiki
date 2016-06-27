### Troubleshooting Installation
We've made every attempt to make installation as easy as possible by using Ansible installation scripts that install, configure, and start the REST API and compute processes for you.  That said, here are the most likely problems you may encounter during installation:

#### Task setup fails with message about SSH
``` bash
TASK [setup] *******************************************************************
fatal: [your-server]: FAILED! => {"failed": true, "msg": "Using a SSH password instead of a key is not possible because Host Key checking is enabled and sshpass does not support this.  Please add this host's fingerprint to your known_hosts file to manage this host."}
```
**Reason:** This error message occurs when you try to install to a brand new remote machine that you have never logged into over SSH.

**Resolution:** Simply SSH into the machine before running the install script.  This will add the target machine to your list of known hosts and you may then re-run the install script.

#### Task copying data warns or raises error that the checksum value does not match
**Reason:** This is due to a network or SSH communication failure that resulted in a corrupted or incomplete transfer of one of the files.  

**Resolution:** Simply re-run the installation script.  This error message should go away once you have a good connection and the files are transferred correctly.

### Troubleshooting Run-time
If you suspect a run-time error in the ara_api_server or in the ara_api_worker process you may view the current log file by executing journalctl commands to view and manipulate Systemd logs.

For example, `journalctl -u ara_api_server.service` will show you the current log data for the ARA, Inc. REST API and `journalctl -u ara_api_worker.service` will show you the current log data for the ARA, Inc. worker process.  For more information on using Journalctl commands to view and manipulate Systemd logs please reference [DigitalOcean's excellent tutorial](https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs) or the man file for journalctl.
``` bash
man journalctl
```
