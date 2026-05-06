# Ansible AWS NodeApp + Nexus Deployment

[![Release](https://img.shields.io/badge/release-v1.0.0-blue)](https://github.com/David-Ops25/ansible-aws-nodeapp-nexus-deployment/releases)
![Ansible](https://img.shields.io/badge/ansible-automation-ee0000)
![Terraform](https://img.shields.io/badge/terraform-provisioning-7b42bc)

Ansible-focused repository for provisioning and configuring AWS EC2 hosts to run a Node.js application and Nexus Repository Manager.

## Project Goal
Deliver a repeatable server-configuration workflow where infrastructure is provisioned with Terraform and application services are configured with Ansible roles.

## Scope
- Provision AWS EC2 infrastructure for control, managed, and Nexus nodes
- Bootstrap hosts with required packages and baseline configuration
- Deploy a Node.js app as a managed service
- Deploy Nexus in Docker for artifact/container repository use
- Execute orchestration through a single Ansible entrypoint (`site.yml`)

## Repository Layout
- `terraform/`: infrastructure resources and outputs
- `ansible/ansible.cfg`: Ansible runtime settings
- `ansible/inventory/aws_ec2.yml`: dynamic AWS inventory configuration
- `ansible/site.yml`: orchestration playbook
- `ansible/roles/bootstrap`: base server preparation
- `ansible/roles/nodeapp`: Node.js application deployment
- `ansible/roles/nexus`: Nexus deployment role
- `CHALLENGES.md`, `COMMANDS.md`: operational notes and command history

## Quick Start
```bash
cd terraform
terraform init
terraform apply

cd ../ansible
ansible-inventory -i inventory/aws_ec2.yml --graph
ansible-playbook site.yml
```

## Production Notes
- AWS credentials and SSH keys are intentionally excluded
- Review security groups and IP allowlists before deployment
- Run `terraform destroy` after lab validation to avoid cloud costs
