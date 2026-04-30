# Terraform AWS Infrastructure with Auto Scaling & Load Balancing

This Terraform configuration deploys a highly available and scalable web application infrastructure on AWS, featuring:

- **VPC** with public and private subnets across multiple availability zones
- **Auto Scaling Group** for dynamic EC2 instance management
- **Application Load Balancer (ALB)** to distribute traffic across instances
- **Apache Web Server** automatically configured on EC2 instances
- **Security Groups** with proper network isolation

## Architecture Overview
