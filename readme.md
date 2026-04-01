#  Bastion Host Setup using Terraform

##  Overview

This configuration provisions a **Bastion EC2 instance** in AWS using Terraform.  
It dynamically fetches required values like AMI ID, Security Group, and Subnet from AWS services.

---

##  Configuration Summary

- Creates an **EC2 Bastion Host**
- Uses latest **RedHat 9 AMI**
- Deploys instance in a **public subnet**
- Attaches **Bastion Security Group**
- Applies common project tags

---

##  Data Sources

- **AMI** → Fetch latest RedHat-9-DevOps-Practice image  
- **SSM Parameter Store**:
  - `bastion_sg_id` → Security Group ID  
  - `public_sg_id` → Public Subnet ID  

---

##  Locals

- `ami_id` → AMI ID from AWS  
- `bastion_sg_id` → Bastion Security Group ID  
- `public_subnet_id` → First subnet from SSM parameter  
- `common_tags` → Standard tags (Project, Environment, Terraform)

---

##  Resource Created

### EC2 Instance (Bastion)
- Instance Type → `t3.micro`
- AMI → RedHat 9 (latest)
- Subnet → Public subnet
- Security Group → Bastion SG
- Name → `<project>-<environment>-bastion`
