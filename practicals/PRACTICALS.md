# Practical List — INT333

The following experiment titles and descriptions are transcribed from the official syllabus.

1. **Install and Configure Virtualization Platform**
   - Download and set up Oracle VirtualBox. Import Puppet and Ansible learning VMs.
2. **Puppet Installation and Initial Setup**
   - Install Puppet on a virtual machine and perform basic configuration tasks.
3. **Develop and Apply Puppet Manifests**
   - Create and apply basic Puppet manifests to manage system resources.
4. **Puppet Module Creation and Deployment**
   - Design custom Puppet modules and deploy them in a simulated environment.
5. **Setup Puppet Master-Agent Architecture**
   - Configure Puppet Master and Agent, and test communication and certificate exchange.
6. **Dynamic Resource Management Using Puppet**
   - Use facts and templates in Puppet to manage dynamic configurations.
7. **Install and Configure Nagios Core**
   - Install Nagios on CentOS/Ubuntu, configure basic host and service monitoring.
8. **Create Custom Nagios Plugins**
   - Write and integrate basic Bash or Python plugins with Nagios.
9. **Monitor a Web Server with Nagios**
   - Configure Nagios to monitor Apache/Nginx web server status, services, and logs.
10. **Use Nagios Web Interface for System Monitoring**
    - Manage hosts, services, comments, and view alerts through the Nagios web interface.
11. **Install and Configure Ansible**
    - Set up Ansible, create inventory files, and use basic ad-hoc commands.
12. **Write and Execute Ansible Playbooks**
    - Create playbooks to automate tasks like package installation and service configuration.
13. **Deploy Applications Using Ansible with AWS**
    - Use Ansible to provision and deploy a sample web application on an AWS EC2 instance.
14. **Install and Configure Terraform**
    - Set up Terraform and write basic configuration files to provision cloud infrastructure.
15. **Use Terraform with Ansible for End-to-End Automation**
    - Automate infrastructure provisioning with Terraform and configure it using Ansible.

## Puppet work documented in the supplied evidence

The supplied Word document lists the following completed work:

- Puppet installation and configuration of Master and Agent
- Master–Agent communication, certificates, and port 8140
- Puppet manifests for file and package resources
- Nginx installation and verification using Puppet
- Idempotency verification through repeated Puppet runs
- Creation and deployment of the `myapp` module with a custom class and file resource
- Dynamic management of Nginx package, service, and webpage configuration
- Deployment of a dynamic employee portal using Puppet

Screenshots extracted from the Word document are in [`screenshots/`](screenshots/). The original Word file is retained in [`documentation/`](documentation/).
