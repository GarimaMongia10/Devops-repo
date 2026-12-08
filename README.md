# INT333 — DevOps Advance Configuration Management

A course repository for **INT333: DevOps Advance Configuration Management** (Session 2026–27), containing the official syllabus, unit-wise topic outline, practical list, and Puppet practical evidence screenshots.

## Course information

- **Course code:** INT333
- **Course title:** DevOps Advance Configuration Management
- **Credits:** 3
- **L–T–P:** 2–0–2

## Repository structure

```text
INT333-DevOps-Advance-Configuration-Management/
├── README.md
├── syllabus/
│   ├── INT333_Official_Syllabus_2026-27.pdf
│   └── COURSE_OUTLINE.md
└── practicals/
    ├── PRACTICALS.md
    ├── documentation/
    │   └── Puppet_Practical_Work_and_Screenshots.docx
    └── screenshots/
        └── 01...16_puppet_practical_evidence.*
```

## Course units

1. **Unit I — Puppet Basics:** Configuration management, pull and push models, Puppet components and architecture, master, manifests, templates, files, certificate authority, agents, Facter, installation, and isolated development.
2. **Unit II — Advanced Puppet:** Puppet configuration, packages, modules, web-server monitoring, load balancing, scaling, master-agent connection, dynamic configuration, classes, functions, command-line use, `puppet apply`, and manifests.
3. **Unit III — Nagios Monitoring:** Continuous monitoring, Nagios features and architecture, plugins, soft/hard states, installation, prerequisites, web-server setup, CLI, host/service monitoring, web interface, and deploying a simple web application.
4. **Unit IV — Infrastructure as Code with Terraform:** Terraform concepts, benefits, workflow, installation, configuration files, AWS/Azure/GCP provisioning, resources and dependencies, state, modules, workspaces, Terraform with Ansible, best practices, and security.
5. **Unit V — Introduction to Ansible:** Configuration management, Ansible operation and architecture, modern infrastructure management, installation, inventory, shell scripts to Ansible, and Ansible with Vagrant.
6. **Unit VI — Advanced Ansible:** Roles, command-line usage, playbooks, `ansible-playbook`, examples, handlers, environment variables, variables, facts, prompts, tags, blocks, and Ansible with AWS.

See [`syllabus/COURSE_OUTLINE.md`](syllabus/COURSE_OUTLINE.md) for the detailed outline and [`practicals/PRACTICALS.md`](practicals/PRACTICALS.md) for all listed experiments.

## Practical evidence included

The supplied Word document records completed Puppet work, including Puppet master/agent setup, certificate and port 8140 communication, manifests, Nginx management, idempotency, module creation, dynamic resource management, and an employee portal deployment. Its embedded screenshots are also exported individually into `practicals/screenshots/` for convenient viewing in GitHub.

> Open the [Puppet screenshot gallery](practicals/SCREENSHOT_GALLERY.md) to view all 16 extracted images directly in GitHub. The evidence document covers Puppet work only. The official syllabus also lists Nagios, Ansible, and Terraform practicals; this repository does not claim those experiments are completed.

## Course outcomes

- **CO1:** Understand the basics of Puppet.
- **CO2:** Demonstrate configuration management skills using Puppet.
- **CO3:** Learn to install and configure Nagios for continuous monitoring.
- **CO4:** Understand and implement infrastructure automation using Terraform.
- **CO5:** Describe the fundamentals of Ansible and its installation process.
- **CO6:** Construct Ansible playbooks to automate multiple system administration tasks.

## References

1. *Mastering Puppet 5* — Ryan Russell-Yates, Packt Publishing.
2. *Ansible for DevOps: Server and Configuration Management for Humans* — Jeff Geerling.
3. *Learning Nagios* — Wojciech Kocjan.

## Source files

The original syllabus PDF and the supplied practical-work DOCX are retained in this repository. Course details and practical titles are transcribed from those files.
