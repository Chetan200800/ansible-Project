# 🚀 Ansible Web Server Deployment Using Roles

This project demonstrates how to automate the installation and configuration of an Apache HTTP Server (httpd) on multiple Linux servers using **Ansible Roles**.

The playbook installs Apache, starts and enables the service, deploys a custom static web page, and uses handlers to restart the service whenever changes are made.

---

## 📌 Features

- Install Apache (httpd) automatically
- Configure multiple target servers
- Deploy a custom HTML page
- Enable and start the Apache service
- Use Ansible Roles for better project organization
- Use handlers to restart the service only when required
- Easy to scale for multiple servers

---

## 🛠️ Technologies Used

- Ansible
- Linux (RHEL / CentOS / Amazon Linux)
- Apache HTTP Server (httpd)
- YAML
- SSH

---

## 📂 Project Structure

```
ansible-web-project/
│
├── inventory
├── site.yml
└── roles/
    └── webserver/
        ├── tasks/
        │   └── main.yml
        ├── handlers/
        │   └── main.yml
        ├── vars/
        │   └── main.yml
        └── files/
            └── index.html
```

---

## 📋 Prerequisites

Before running the project, ensure you have:

- Ansible installed
- One Control Node
- Two or more Managed Nodes
- SSH Key authentication configured
- Python installed on target machines
- Internet connectivity for package installation

---

## ⚙️ Inventory Configuration

Example inventory file:

```ini
[webservers]
host2 ansible_host=<Private_IP> ansible_user=ec2-user ansible_ssh_private_key_file=/home/ec2-user/keypair2.pem
host3 ansible_host=<Private_IP> ansible_user=ec2-user ansible_ssh_private_key_file=/home/ec2-user/keypair3.pem
```

---

## ▶️ Run the Playbook

Navigate to the project directory:

```bash
cd /root/ansible-web-project
```

Execute:

```bash
ansible-playbook -i inventory site.yml
```

---

## 🔄 What the Playbook Does

- Connects to all servers in the `webservers` group.
- Installs the Apache (`httpd`) package.
- Starts and enables the Apache service.
- Copies a custom `index.html` file to `/var/www/html/`.
- Restarts Apache automatically if changes are detected.

---

## 🌐 Verify Deployment

After successful execution, open the browser and visit:

```
http://<Server_Public_IP>
```

You should see a page similar to:

```
httpd Webserver Deployed Using Ansible Role

Static index.html file deployed using Ansible Role

Managed by DevOps Automation
```

---

## 📚 Ansible Concepts Used

- Inventory
- Playbooks
- Roles
- Tasks
- Variables
- Handlers
- File Module
- Copy Module
- Service Module
- Yum Module
- Become (Privilege Escalation)

---

## 🎯 Learning Outcomes

By completing this project, you will learn:

- Infrastructure Automation
- Configuration Management
- Ansible Role Structure
- Multi-Server Management
- Service Deployment
- Idempotent Operations
- DevOps Best Practices

---

## 📈 Future Enhancements

- Configure HTTPS using SSL
- Add Nginx support
- Use Ansible Vault for secrets
- Dynamic Inventory with AWS EC2
- Integrate with Jenkins CI/CD
- Dockerize the web application
- Deploy on Kubernetes

---

## 👨‍💻 Author

**Chetan Gampawar**

**DevOps Engineer**

### Skills

- Linux
- AWS
- Ansible
- Docker
- Kubernetes
- Terraform
- Jenkins
- Git & GitHub
- CI/CD

---

## ⭐ If you found this project useful

Give this repository a ⭐ on GitHub.
