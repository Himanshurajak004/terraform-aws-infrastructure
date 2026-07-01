# 🚀 AWS Infrastructure Automation using Terraform

This project demonstrates Infrastructure as Code (IaC) by provisioning AWS resources using Terraform.

## 📌 Project Overview

The infrastructure is organized into multiple Terraform configuration files following a clean and maintainable project structure.

## 🏗️ AWS Resources Provisioned

- Amazon VPC
- Public Subnet
- Internet Gateway
- Route Table
- Route Table Association
- Security Group
- EC2 Instance
- Amazon S3 Bucket
- IAM Role

## 📁 Project Structure

```text
terraform-aws-infrastructure/
│
├── provider.tf
├── variables.tf
├── terraform.tfvars
├── vpc.tf
├── subnet.tf
├── internet_gateway.tf
├── route_table.tf
├── security_group.tf
├── ec2.tf
├── s3.tf
├── iam.tf
├── outputs.tf
├── README.md
└── .gitignore
```

## ⚙️ Technologies Used

- Terraform
- AWS
- Infrastructure as Code (IaC)

## 🚀 Deployment Steps

```bash
terraform init
terraform plan
terraform apply
```

To remove all resources:

```bash
terraform destroy
```

## 📤 Outputs

After deployment Terraform returns:

- EC2 Instance ID
- EC2 Public IP
- VPC ID
- S3 Bucket Name

## 🎯 Learning Outcomes

- Infrastructure as Code (IaC)
- Terraform Providers
- AWS Resource Provisioning
- Terraform Variables
- Terraform Outputs
- Resource Dependencies
- AWS Networking Basics

---

Developed as part of my DevOps learning journey.