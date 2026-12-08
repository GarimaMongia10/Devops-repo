# INT333 — AWS-Based Practical Implementation Guide

**Course:** DevOps Advance Configuration Management  
**Session:** 2026–27  
**Cloud platform:** Amazon Web Services (AWS)  
**Primary compute service:** Amazon EC2  
**OS used in examples:** Ubuntu Server LTS

> **How to use this guide:** This is an AWS-oriented implementation guide for the 15 practicals in the INT333 syllabus. The syllabus explicitly requires AWS for Practical 13 and includes AWS provisioning in the Terraform unit. The remaining practicals are adapted here to run on EC2 for a consistent cloud lab. Practical 1 still names Oracle VirtualBox and importing learning VMs; an EC2 instance is not a literal replacement for that stated VirtualBox task. Follow your instructor's requirement if VirtualBox evidence is mandatory.
>
> AWS console labels and Ubuntu package availability can change. Use the current official installation instructions for Puppet, Nagios, Ansible, and Terraform if a package command differs. Never put AWS access keys, private SSH keys, passwords, or Terraform state files in GitHub.

---

## A. AWS lab preparation (do this before practicals 2–15)

### A1. Sign in and select a region

1. Sign in to the AWS Management Console.
2. Select the region approved by your instructor. Keep all lab resources in the same region.
3. Open **EC2 → Instances** and confirm that you are working in the intended region.
4. Add a cost-allocation tag to resources where possible, for example `Project=INT333-Lab`.

### A2. Create an EC2 key pair

1. Open **EC2 → Network & Security → Key Pairs**.
2. Choose **Create key pair**.
3. Name it `int333-lab-key`; choose PEM for an OpenSSH client.
4. Download the `.pem` file and store it securely outside your Git repository.
5. On Linux/macOS, restrict its permissions:

```bash
chmod 400 int333-lab-key.pem
```

On Windows, use the key with Windows OpenSSH and ensure its file permissions are restricted to your account.

### A3. Create a security group

Open **EC2 → Network & Security → Security Groups → Create security group**.

Suggested inbound rules (add only the rules required by the practical you are performing):

| Type | Port | Source | Purpose |
|---|---:|---|---|
| SSH | 22 | My IP | Administration |
| HTTP | 80 | 0.0.0.0/0 | Public test web page |
| HTTPS | 443 | 0.0.0.0/0 | HTTPS, only if configured |
| Custom TCP | 8140 | Puppet agent security group/private CIDR | Puppet Server communication |
| Custom TCP | 5666 | Monitoring security group/private CIDR | NRPE, only if used |

**Security:** Do not expose SSH, Puppet Server, or NRPE to `0.0.0.0/0`. For a two-instance lab, reference the other instance's security group as the source where possible. Nagios web UI should be restricted to your IP, not opened to everyone.

### A4. Launch an Ubuntu EC2 instance

1. Open **EC2 → Instances → Launch instances**.
2. Name it `int333-control`.
3. Select an Ubuntu Server LTS AMI approved for your course.
4. Select a small instance type permitted by your account and lab instructions.
5. Select the key pair created above.
6. Select the security group with SSH from **My IP**. Add HTTP only for web-server practicals.
7. Keep storage at the default unless your instructor requires more.
8. Launch the instance.
9. Select the instance and note its **Public IPv4 address** and **Private IPv4 address**.
10. Connect using **EC2 Instance Connect** or SSH:

```bash
ssh -i int333-lab-key.pem ubuntu@EC2_PUBLIC_IP
```

11. Update packages:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl wget git unzip vim
```

### A5. Basic EC2 verification

```bash
hostname
hostname -I
lsb_release -a
df -h
free -h
```

Take screenshots of the running EC2 instance, instance details, security group rules, and terminal verification.

---

## Practical 1 — Install and Configure Virtualization Platform

**Syllabus task:** Download and set up Oracle VirtualBox; import Puppet and Ansible learning VMs.

1. On your own computer, install Oracle VirtualBox from its official website.
2. Obtain the Puppet and Ansible learning VM images supplied or approved by your instructor.
3. In VirtualBox, choose **File → Import Appliance** for an OVA file, or create a VM and attach the supplied virtual disk.
4. Allocate CPU, RAM, and storage according to your computer's capacity.
5. Configure NAT or Host-only networking as required by the lab.
6. Start each VM and verify that it boots.

**AWS connection to the course:** The later practicals in this guide use EC2 Linux instances instead of depending on local learning VMs. If the instructor asks specifically for VirtualBox screenshots, capture those separately; AWS EC2 does not satisfy the literal VirtualBox import step.

**Evidence:** VirtualBox manager showing imported VMs, VM running, and successful login.

---

## Practical 2 — Puppet Installation and Initial Setup on EC2

**Objective:** Install Puppet on an Ubuntu EC2 instance and perform basic configuration.

1. Launch an Ubuntu EC2 instance using the preparation section.
2. Connect through SSH.
3. Confirm OS and hostname:

```bash
hostnamectl
lsb_release -a
```

4. Follow Puppet's current official installation instructions for the selected Ubuntu release. Install the Puppet agent or Puppet package appropriate to the standalone lab setup.
5. Verify:

```bash
puppet --version
sudo puppet config print confdir
sudo puppet config print modulepath
```

6. Inspect a package resource:

```bash
sudo puppet resource package nginx
```

7. Save terminal output and the EC2 instance details as evidence.

**Verify:** Puppet version is displayed and the Puppet CLI executes successfully.

---

## Practical 3 — Develop and Apply Puppet Manifests on EC2

**Objective:** Use Puppet to install and run Nginx.

1. On the EC2 instance, create a manifest:

```bash
mkdir -p ~/int333/puppet
cd ~/int333/puppet
nano webserver.pp
```

2. Add:

```puppet
package { 'nginx':
  ensure => installed,
}

service { 'nginx':
  ensure  => running,
  enable  => true,
  require => Package['nginx'],
}
```

3. Validate and apply:

```bash
puppet parser validate webserver.pp
sudo puppet apply webserver.pp
```

4. Verify:

```bash
systemctl status nginx --no-pager
curl -I http://localhost
```

5. If you want to test the page from your browser, add HTTP port 80 to the EC2 security group and visit `http://EC2_PUBLIC_IP`.

6. Run the manifest again:

```bash
sudo puppet apply webserver.pp
```

Observe that Puppet should report no further changes if the resources are already in the desired state.

**Verify:** Manifest validation, Nginx service status, HTTP response, and second Puppet run.

---

## Practical 4 — Puppet Module Creation and Deployment on EC2

**Objective:** Create and deploy a custom Puppet module.

1. Find the module path:

```bash
puppet config print modulepath
```

2. For a simple user module path, create:

```bash
mkdir -p ~/int333/modules/myapp/manifests
nano ~/int333/modules/myapp/manifests/init.pp
```

3. Add:

```puppet
class myapp {
  package { 'nginx':
    ensure => installed,
  }

  file { '/var/www/html/index.html':
    ensure  => file,
    content => '<h1>INT333 - Application deployed using Puppet on AWS EC2</h1>',
    require => Package['nginx'],
  }

  service { 'nginx':
    ensure  => running,
    enable  => true,
    require => File['/var/www/html/index.html'],
  }
}
```

4. Apply the class by specifying the module path:

```bash
sudo puppet apply --modulepath=/home/ubuntu/int333/modules -e 'include myapp'
```

5. Verify:

```bash
curl http://localhost
systemctl is-active nginx
```

**Note:** If your home directory or username differs, update the module path accordingly. For production-style use, place modules in the configured Puppet module path and manage permissions appropriately.

**Verify:** The module applies and the custom page is served by Nginx.

---

## Practical 5 — Puppet Master-Agent Architecture on Two EC2 Instances

**Objective:** Configure Puppet Server and an agent, then test certificate exchange and communication.

### Create the two instances

1. Launch two Ubuntu EC2 instances in the same VPC:
   - `puppet-server`
   - `puppet-agent`
2. Use the same lab key pair.
3. Create or update a security group:
   - SSH 22: My IP only.
   - TCP 8140: source is the Puppet agent security group.
4. Record both private IP addresses.
5. Configure private name resolution. For a small lab, add matching entries to `/etc/hosts` on both instances. Example (replace with your actual private addresses):

```text
10.0.1.10 puppetserver
10.0.1.11 puppetagent
```

### Configure Puppet Server

1. Connect to `puppet-server`.
2. Install Puppet Server using the current official instructions for your Ubuntu release.
3. Configure the server's certificate name/hostname as `puppetserver` if required by the chosen Puppet version and lab setup.
4. Start and enable the Puppet Server service using the service name supplied by the installed package.
5. Confirm it is listening:

```bash
sudo ss -lntp | grep 8140
```

### Configure the agent

1. Connect to `puppet-agent`.
2. Install the matching Puppet agent version.
3. Configure the agent to use `puppetserver` as its server.
4. Confirm name resolution and network access:

```bash
getent hosts puppetserver
nc -vz puppetserver 8140
```

5. Request a certificate:

```bash
sudo puppet agent --test
```

### Sign the certificate on the server

1. On `puppet-server`, list pending certificate requests using the CA command for your installed Puppet Server version. Common installations provide:

```bash
sudo /opt/puppetlabs/bin/puppetserver ca list
```

2. Sign the agent request, replacing the certname with the exact name shown:

```bash
sudo /opt/puppetlabs/bin/puppetserver ca sign --certname puppetagent
```

3. On the agent, run:

```bash
sudo puppet agent --test
```

**Verify:** Agent certificate is signed, TCP 8140 is reachable privately, and the agent retrieves/applies a catalog.

**Troubleshooting:** Certificate name mismatches usually mean the agent certname, server certificate DNS names, and configured server hostname do not agree. Check `hostname -f`, Puppet config, and certificate request name before regenerating certificates.

---

## Practical 6 — Dynamic Resource Management Using Puppet Facts and Templates

**Objective:** Use facts and templates to create machine-specific configuration.

1. On an EC2 instance with Puppet installed, inspect facts:

```bash
facter
facter hostname
facter operatingsystem
facter ipaddress
```

2. Create a manifest:

```bash
mkdir -p ~/int333/puppet
cd ~/int333/puppet
nano dynamic.pp
```

3. Add a simple dynamic file resource using facts:

```puppet
file { '/tmp/ec2-system-info.txt':
  ensure  => file,
  content => "Hostname: ${facts['networking']['hostname']}\nOS: ${facts['os']['name']}\n",
}
```

4. Validate and apply:

```bash
puppet parser validate dynamic.pp
sudo puppet apply dynamic.pp
```

5. Inspect the generated file:

```bash
cat /tmp/ec2-system-info.txt
```

6. If your lab specifically requires templates, create an ERB/EPP template in a Puppet module's `templates/` directory and render it with the template function supported by your installed Puppet version.

**Verify:** The generated file contains the current EC2 instance's hostname and OS facts.

---

## Practical 7 — Install and Configure Nagios Core on EC2

**Objective:** Install Nagios Core and configure basic host/service monitoring.

1. Launch an Ubuntu EC2 instance named `nagios-server`.
2. Allow SSH from My IP and allow the Nagios web interface port only from My IP. The standard web interface uses HTTP port 80 unless configured for HTTPS.
3. Connect over SSH and update packages:

```bash
sudo apt update
sudo apt upgrade -y
```

4. Install Nagios Core using the official Nagios installation procedure for your Ubuntu release. Install required compiler/build dependencies, web server, PHP components, and Nagios plugins as directed by that procedure.
5. Configure the Nagios web authentication account as described in the installation guide.
6. Enable and start Nagios and the web server.
7. Validate configuration before restarting:

```bash
sudo nagios -v /usr/local/nagios/etc/nagios.cfg
```

8. Open `http://EC2_PUBLIC_IP/nagios` from your own browser if the installation uses that default path.

**Verify:** Nagios configuration validation succeeds, the service is active, and the web interface loads.

---

## Practical 8 — Create Custom Nagios Plugins on EC2

**Objective:** Write and integrate a Bash plugin.

1. Create a plugin file:

```bash
sudo nano /usr/local/nagios/libexec/check_root_disk.sh
```

2. Add:

```bash
#!/bin/bash
usage=$(df -P / | awk 'NR==2 {gsub("%","",$5); print $5}')

if [ -z "$usage" ]; then
  echo "UNKNOWN - unable to read disk usage"
  exit 3
elif [ "$usage" -ge 90 ]; then
  echo "CRITICAL - root disk usage is ${usage}%"
  exit 2
elif [ "$usage" -ge 80 ]; then
  echo "WARNING - root disk usage is ${usage}%"
  exit 1
else
  echo "OK - root disk usage is ${usage}%"
  exit 0
fi
```

3. Set permissions:

```bash
sudo chmod +x /usr/local/nagios/libexec/check_root_disk.sh
```

4. Test manually:

```bash
sudo /usr/local/nagios/libexec/check_root_disk.sh
echo $?
```

5. Define a Nagios command object in the appropriate custom configuration file:

```cfg
define command {
    command_name    check_root_disk
    command_line    $USER1$/check_root_disk.sh
}
```

6. Define a service that uses this command for the Nagios host.
7. Validate the Nagios configuration and reload/restart the service.

**Nagios exit codes:** `0=OK`, `1=WARNING`, `2=CRITICAL`, `3=UNKNOWN`.

**Verify:** Plugin runs manually and its status appears in the Nagios interface.

---

## Practical 9 — Monitor a Web Server with Nagios

**Objective:** Monitor Apache/Nginx service, HTTP response, and logs.

1. Launch a second Ubuntu EC2 instance named `web-server`.
2. Install Nginx:

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
```

3. Add HTTP port 80 to the web server security group for the required test source. For a public demonstration, use the minimum exposure approved by your instructor.
4. From the Nagios instance, test connectivity to the web server's private IP:

```bash
curl -I http://WEB_SERVER_PRIVATE_IP
```

5. Add a host definition and an HTTP service check in Nagios using the configuration format supported by your installation.
6. Configure a service check for the web server process/service. If log monitoring is required, select a compatible plugin and grant only the permissions it needs.
7. Validate and reload Nagios.
8. Confirm the service is OK in the web interface.
9. Perform a controlled test:

```bash
sudo systemctl stop nginx
```

Check that Nagios reports a failure. Restore the service:

```bash
sudo systemctl start nginx
```

Confirm recovery in Nagios.

**Verify:** Nagios detects the web server's healthy state, failure, and recovery.

---

## Practical 10 — Use Nagios Web Interface for System Monitoring

**Objective:** Manage hosts, services, comments, downtime, and alerts.

1. Open the Nagios web interface from your authorized IP.
2. Sign in using the account configured during installation.
3. Open **Hosts** and **Services** to review status.
4. Open a host or service to view status details and recent checks.
5. Acknowledge a test alert and add a comment if the interface permits.
6. Schedule downtime for a planned maintenance test.
7. Review alert history and status information.
8. End or allow the test downtime to expire.
9. Confirm that monitoring resumes normally.

**Verify:** Capture host status, service status, acknowledgement/comment, and downtime screens.

---

## Practical 11 — Install and Configure Ansible on AWS EC2

**Objective:** Set up Ansible control node, inventory, and ad-hoc commands.

1. Launch two Ubuntu EC2 instances:
   - `ansible-control`
   - `ansible-managed`
2. Allow SSH from your IP to the control node. Allow SSH to the managed node from the control node's security group.
3. Connect to the control node and install Ansible using the current supported Ubuntu installation method.
4. Ensure the control node can SSH to the managed node using a dedicated lab key or approved SSH arrangement. Do not copy private keys into the repository.
5. Create an inventory:

```bash
mkdir -p ~/int333/ansible
cd ~/int333/ansible
nano inventory.ini
```

Example:

```ini
[web]
managed1 ansible_host=MANAGED_PRIVATE_IP ansible_user=ubuntu ansible_ssh_private_key_file=/home/ubuntu/.ssh/int333-lab-key.pem
```

6. Restrict key permissions:

```bash
chmod 400 ~/.ssh/int333-lab-key.pem
```

7. Test inventory and connectivity:

```bash
ansible-inventory -i inventory.ini --list
ansible all -i inventory.ini -m ping
```

8. Run an ad-hoc command:

```bash
ansible all -i inventory.ini -m command -a "uptime"
```

**Verify:** Ansible inventory is parsed and the managed EC2 instance returns `pong`.

---

## Practical 12 — Write and Execute Ansible Playbooks on EC2

**Objective:** Automate web-server installation and service configuration.

1. On the Ansible control node, create:

```bash
cd ~/int333/ansible
nano webserver.yml
```

2. Add:

```yaml
---
- name: Configure web server on EC2
  hosts: web
  become: true
  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Enable and start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Deploy a simple home page
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        content: "<h1>INT333 - Ansible deployment on AWS EC2</h1>\n"
        owner: root
        group: root
        mode: "0644"
```

3. Check syntax:

```bash
ansible-playbook -i inventory.ini --syntax-check webserver.yml
```

4. Execute:

```bash
ansible-playbook -i inventory.ini webserver.yml
```

5. Verify:

```bash
ansible web -i inventory.ini -m command -a "systemctl is-active nginx" -b
```

6. Run the playbook again and observe idempotent behavior.

**Verify:** Playbook completes, Nginx is running, and the custom page is present on the managed EC2 instance.

---

## Practical 13 — Deploy Applications Using Ansible with AWS

**Objective from syllabus:** Use Ansible to provision and deploy a sample web application on an AWS EC2 instance.

1. Create an EC2 instance for the application using an approved Ubuntu AMI.
2. Configure a security group with SSH restricted to your IP and HTTP/HTTPS only as required.
3. Add the EC2 instance to the Ansible inventory using its private IP when the control node is in the same VPC.
4. Test connectivity:

```bash
ansible app -i inventory.ini -m ping
```

5. Create a playbook to install the runtime/web server, deploy application files, and start the service. Example Nginx static application:

```yaml
---
- name: Deploy sample application
  hosts: app
  become: true
  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Deploy application page
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        content: |
          <!doctype html>
          <html>
          <head><title>INT333 AWS Application</title></head>
          <body><h1>Application deployed using Ansible on AWS EC2</h1></body>
          </html>
        owner: root
        group: root
        mode: "0644"

    - name: Ensure Nginx is enabled and running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

6. Run:

```bash
ansible-playbook -i inventory.ini deploy.yml
```

7. Open `http://APP_EC2_PUBLIC_IP` if public HTTP access is enabled, or test privately from the VPC.
8. Record the successful deployment and browser output.

**Verify:** The application page loads and deployment can be repeated with the playbook.

---

## Practical 14 — Install and Configure Terraform for AWS

**Objective:** Install Terraform and write configuration files to provision AWS infrastructure.

### Install Terraform

1. On your local computer or a designated control EC2 instance, install Terraform using HashiCorp's official instructions.
2. Verify:

```bash
terraform version
```

### Configure AWS authentication securely

Use an approved AWS CLI profile, IAM role attached to the EC2 control instance, or another approved short-lived credential method. Do not hard-code access keys in Terraform files or commit credentials.

### Create a Terraform project

```bash
mkdir -p ~/int333/terraform-aws
cd ~/int333/terraform-aws
```

Create `main.tf`:

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

resource "aws_instance" "int333_demo" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type

  tags = {
    Name    = "INT333-Terraform-EC2"
    Project = "INT333-Lab"
  }
}

output "instance_public_ip" {
  value = aws_instance.int333_demo.public_ip
}
```

Create `variables.tf`:

```hcl
variable "aws_region" {
  description = "AWS region approved for the lab"
  type        = string
  default     = "eu-north-1"
}

variable "instance_type" {
  description = "Small EC2 instance type permitted by the lab account"
  type        = string
  default     = "t3.micro"
}
```

1. Change the region and instance type if your instructor/account requires different values.
2. Initialize and validate:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
```

3. Review the plan carefully, then create resources:

```bash
terraform apply
```

4. Type `yes` only after reviewing the resources and estimated costs.
5. View outputs:

```bash
terraform output
```

6. Remove resources when finished:

```bash
terraform destroy
```

**Important:** This is a minimal EC2 provisioning example and does not configure a security group or SSH access. Add only the network rules required by your lab before attempting remote access. Keep `.terraform/`, state files, and credential files out of Git.

**Verify:** Terraform initializes, validates, shows a plan, provisions the instance, and outputs its public IP.

---

## Practical 15 — Use Terraform with Ansible for End-to-End Automation

**Objective from syllabus:** Provision infrastructure with Terraform and configure it using Ansible.

### Step 1: Create Terraform infrastructure

1. Reuse the Terraform project from Practical 14.
2. Add a security group that permits SSH only from your public IP and HTTP only if the demo application needs it.
3. Add an EC2 key pair reference if SSH access is required. The private key must remain outside the repository.
4. Add Terraform outputs for the instance public/private IP and generate an Ansible inventory file if your lab workflow supports it.

### Step 2: Prepare Ansible

1. Install Ansible on the control node.
2. Create an inventory containing the Terraform-provisioned EC2 address, SSH user, and private-key file path.
3. Test:

```bash
ansible all -i inventory.ini -m ping
```

### Step 3: Configure the EC2 instance

Create `configure.yml`:

```yaml
---
- name: Configure Terraform-provisioned EC2 instance
  hosts: app
  become: true
  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Deploy test page
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        content: "<h1>Terraform + Ansible - INT333</h1>\n"
        mode: "0644"

    - name: Start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Run:

```bash
ansible-playbook -i inventory.ini configure.yml
```

### Step 4: Verify end-to-end workflow

1. Confirm Terraform created the EC2 instance.
2. Confirm Ansible connected to the instance.
3. Confirm Nginx is active.
4. Test the application page from an authorized browser or with `curl`.
5. Capture Terraform plan/apply output, Ansible play recap, EC2 details, and application response.

### Step 5: Clean up

Run Ansible only while the instance exists. Then destroy the Terraform-managed resources:

```bash
terraform destroy
```

Confirm in the EC2 console that the lab instance and associated resources have been removed.

**Verify:** Terraform provisions the infrastructure and Ansible configures the application successfully.

---

## B. Evidence checklist for the practical file

Capture screenshots of the following (hide account IDs, public IPs if required by your institution, usernames, and all secrets):

1. EC2 instance running and instance details.
2. Security group inbound rules showing restricted sources.
3. SSH connection and OS verification.
4. Puppet version and configuration.
5. Puppet manifest validation and application.
6. Puppet module structure and deployment.
7. Puppet Server/Agent certificate request and signed certificate.
8. Puppet facts and generated dynamic file.
9. Nagios installation and configuration validation.
10. Custom plugin output and exit code.
11. Nagios host/service status and alert recovery.
12. Ansible inventory and ping result.
13. Ansible playbook syntax check and successful play recap.
14. Application running on EC2.
15. Terraform init, validate, plan, apply, output, and destroy.
16. Terraform + Ansible end-to-end deployment.

---

## C. AWS cost and security checklist

- Use only the AWS account and region approved by your instructor.
- Check current pricing and Free Tier/credit eligibility in your own account; do not assume every resource is free.
- Use the smallest suitable instance type allowed by the lab.
- Stop instances when temporarily not in use; terminate them when the practical is complete and evidence is saved.
- Remember that stopping an instance does not necessarily remove charges for EBS volumes, Elastic IPs, snapshots, or other retained resources.
- Delete unused EBS volumes, snapshots, load balancers, NAT Gateways, and Elastic IP allocations when safe and permitted.
- Restrict SSH to **My IP** and service ports to the relevant source security group or trusted CIDR.
- Prefer IAM roles and temporary credentials over long-lived access keys.
- Never commit `.pem`, `.key`, `.env`, AWS credentials, Terraform state, or secret variable files.
- Use `terraform destroy` for Terraform-managed lab infrastructure, then verify cleanup in the AWS console.
- Do not delete resources belonging to another project or account user.

---

## D. Suggested repository placement

Copy this folder into your existing repository:

```text
Devops-repo/
└── practicals/
    └── aws-implementation/
        └── README.md
```

After copying it into your local repository:

```bash
git add practicals/aws-implementation/README.md
git commit -m "Add AWS-based INT333 practical implementation guide"
git push origin main
```
