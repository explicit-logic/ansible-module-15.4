# Module 15 - Configuration Management with Ansible

This repository contains a demo project created as part of my **DevOps studies** in the [TechWorld with Nana – DevOps Bootcamp](https://www.techworld-with-nana.com/devops-bootcamp).

**Demo Project:** Ansible Integration in Terraform

**Technologies used:** Ansible, Terraform, AWS, Docker, Linux

**Project Description:**

- Create Ansible Playbook for Terraform integration
- Adjust Terraform configuration to execute Ansible Playbook automatically, so once Terraform provisions a server, it executes an Ansible playbook that configures the server

---

## Prerequisites

This project continues from the previous module — the playbook and infrastructure built there are the starting point:

[ansible-module-15.3](https://github.com/explicit-logic/ansible-module-15.3)

---

### Configure variables

Create the variables file that holds your Docker Hub credentials (consumed by the `docker_login` task in the playbook):

```sh
cp project-vars.example project-vars
```

Create the Terraform variables file:

```sh
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` and set your values. Restrict SSH access to your own machine by setting `my_ip` — to find your public IP:

```sh
curl https://checkip.amazonaws.com
```

Append `/32` to it (e.g. `203.0.113.7/32`) so the value is a valid CIDR block, since [main.tf](main.tf#L54-L59) feeds `my_ip` straight into the security group's SSH `ingress` rule.

### Run Ansible from Terraform with a local provisioner

Add a [`local-exec` provisioner](https://developer.hashicorp.com/terraform/language/resource-provisioning/provisioners/local-exec) to the `aws_instance.myapp-server` resource in `main.tf`. It runs the playbook on **your machine** after the instance is created, with `self` referring to the new instance:

```tf
  provisioner "local-exec" {
    working_dir = "."
    command = "ansible-playbook --inventory ${self.public_ip}, --private-key ${var.ssh_key_private} --user ec2-user deploy-docker-app-user.yaml"
  }
```

> The trailing comma in `--inventory ${self.public_ip},` tells Ansible to treat the value as an inline host list rather than a path to an inventory file. Host-key prompts are skipped because [ansible.cfg](ansible.cfg) sets `host_key_checking = False`.

Provision the infrastructure:

```sh
terraform init
terraform apply
```

![](./images/terraform-apply.png)

Connect to the new instance and confirm the app container is running:

```sh
ssh -i ~/.ssh/id_rsa ec2-user@$(terraform output -raw server-ip)
sudo docker ps
```

![](./images/check-app.png)

### Wait for EC2 to be fully initialized

`terraform apply` reports the instance as ready as soon as AWS returns an IP, but SSH may not be accepting connections yet — so Ansible can fail with a connection-refused error. Add a first play to [deploy-docker-app-user.yaml](deploy-docker-app-user.yaml#L1-L15) that blocks until port 22 answers with an OpenSSH banner, using the [`wait_for` module](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/wait_for_module.html):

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

> `ansible_connection: local` makes this task run on the control machine (it probes the remote port from your side), and `delay: 10` gives the instance a head start before the first check.

![](./images/demo1.gif)

### Move the provisioner into a null_resource

A provisioner tied to `aws_instance` only runs when the **instance itself** is created, and a failed provisioner can leave the instance tainted. Decoupling configuration into a [`null_resource`](https://registry.terraform.io/providers/hashicorp/null/latest/docs/resources/resource) lets the playbook re-run on its own whenever the server's IP changes — without recreating the instance.

Tear down the current instance first:

```sh
terraform destroy
```

Add a new resource to `main.tf`. The `triggers` map re-runs the provisioner whenever `aws_instance.myapp-server.public_ip` changes. Note the command now references the instance explicitly — inside a `null_resource`, `self` has no `public_ip`:

```tf
resource "null_resource" "configure_server" {
  triggers = {
    trigger = aws_instance.myapp-server.public_ip
  }

  provisioner "local-exec" {
    working_dir = "."
    command = "ansible-playbook --inventory ${aws_instance.myapp-server.public_ip}, --private-key ${var.ssh_key_private} --user ec2-user deploy-docker-app-user.yaml"
  }
}
```

Provision the infrastructure:

```sh
terraform init
terraform apply
```

![](./images/demo2.gif)
