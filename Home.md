# Anaconda Repo Runbook

The following runbook walks through the steps needed to install Anaconda Repo. If you have any questions about the instructions, please contact your sales representative or Priority Support team, if applicable, for additional assistance.


## Requirements
### Hardware Requirements
* Physical server or VM
* CPU: 2 x 64-bit 2 2.8GHz 8.00GT/s CPUs or better
* Memory: 32GB RAM (per 50 users)
* Storage: Recommended minimum of 300GB; Additional space is recommended if the repository is will be used to store packages built by the customer.
* Software Requirements
* RHEL/CentOS 6.7 (Other operating systems are supported, however this document assumes RHEL or CentOS 6.7)
* MongoDB version 2.6
* Anaconda Repo license file - given as part of the welcome packet - contact your sales representative or support representative if you cannot find your license.
* Security Requirements
* Privileged (root) access or sudo capabilities
* Ability to make (optional) iptables modifications

**NOTE**: SELinux does not have to be disabled for Anaconda Repo operation 
### Network Requirements
#### TCP Ports
* Inbound TCP 8080 (Anaconda Repo)
* Inbound TCP 22 (SSH)
* Outbound TCP 443 (Anaconda Cloud)
* Outbound TCP 25 (SMTP)
* Outbound TCP 389/636 (LDAP(s))

### Other Requirements
Assuming the above requirements are met, there are no additional dependencies necessary for Anaconda Repo.
