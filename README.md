# Designing-a-Secure-AWS-Network-Infrastructure
Designed a secure AWS network using VPC, public/private subnets, EC2, Security Groups, NACLs, Nginx, and MariaDB.
# Minor Project 2: Designing a Secure AWS Network Infrastructure

## Project Overview
Designed and implemented a secure AWS network infrastructure using Amazon VPC, public and private subnets, EC2 instances, Security Groups, and Network ACLs.

## Architecture
- **VPC:** Custom VPC (`10.0.0.0/16`)
- **Public Subnet:** Web Server (`10.0.1.0/24`)
- **Private Subnet:** Database Server (`10.0.2.0/24`)
- **Web Server:** Amazon Linux 2023 with Nginx
- **Database:** MariaDB hosted on a private EC2 instance
- **Security:** Security Groups and Network ACLs

## Key Features
- Public-facing Nginx web server.
- Private database with no public IP address.
- Restricted MySQL access from the Web Server Security Group.
- Separate public and private route tables.
- Tested remote database connectivity and SQL operations.

## Technologies Used
AWS EC2 | VPC | Nginx | MariaDB | Linux | Security Groups | Network ACLs

## Author
Rishikesh Gajanan Kadu

## Project Type
Academic Minor Project
