# Module 15 - Configuration Management with Ansible

This repository contains a demo project created as part of my **DevOps studies** in the [TechWorld with Nana – DevOps Bootcamp](https://www.techworld-with-nana.com/devops-bootcamp).

**Demo Project:** Ansible Integration in Terraform

**Technologies used:** Ansible, Terraform, AWS, Docker, Linux

**Project Description:**

- Create Ansible Playbook for Terraform integration
- Adjust Terraform configuration to execute Ansible Playbook automatically, so once Terraform provisions a server, it executes an Ansible playbook that configures the server

---

## Prerequisites

See details:

[ansible-module-15.3](https://github.com/explicit-logic/ansible-module-15.3)

---

Create the variables file that holds your Docker Hub credentials (used later by the login task):

```sh
cp project-vars.example project-vars
```

Create the Terraform variables file:

```sh
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` and set your variables. Restrict SSH access to your own machine by setting `my_ip` — to find your public IP:
```sh
curl https://checkip.amazonaws.com
```
(append `/32` to it, e.g. `203.0.113.7/32`).

- Add local provisioner to terraform `main.tf` file


```tf
  provisioner "local-exec" {
    working_dir = "."
    command = "ansible-playbook --inventory ${self.public_ip}, --private-key ${var.ssh_key_private} --user ec2-user deploy-docker-app-user.yaml"
  }
```


Provision the infrastructure:
```sh
terraform init
terraform apply
```


![](./images/terraform-apply.png)

Connect to a newly created instance and check app is running:

```sh
ssh <server-ip>
sudo docker ps
```

![](./images/check-app.png)

### Wait for EC2 to be fully initialized

Docs:
https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/wait_for_module.html


```yaml
- name: Wait for SSH connection
  hosts: all
  gather_facts: False
  tasks:
    - name: Ensure SSH port open
      wait_for:
        port: 22
        delay: 10
        timeout: 100
        search_regex: OpenSSH
        host: '{{ (ansible_ssh_host|default(ansible_host))|default(inventory_hostname) }}'
      vars:
        ansible_connection: local
        ansible_python_interpreter: /usr/bin/python3
```

![](./images/demo1.gif)


### Create null_resource and move provisioner inside this resource

Destroy instance:
```sh
terraform destroy
```

Add a new resource to `main.tf`
```tf
resource "null_resource" "configure_server" {
  triggers = {
    trigger = aws_instance.myapp-server.public_ip
  }

  provisioner "local-exec" {
    working_dir = "."
    command = "ansible-playbook --inventory ${self.public_ip}, --private-key ${aws_instance.myapp-server.public_ip} --user ec2-user deploy-docker-app-user.yaml"
  }
}
```

Provision the infrastructure:
```sh
terraform init
terraform apply
```

![](./images/demo2.gif)
