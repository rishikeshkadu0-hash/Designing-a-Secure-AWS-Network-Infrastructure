# Minor Project 2: Designing a Secure AWS Network Infrastructure

A hands-on AWS networking project demonstrating how to design and implement a network with public and private subnets, secure access controls, a public web server, and a private database server.

## Project Overview

Designed and implemented a custom AWS VPC infrastructure with a publicly accessible Nginx web server and a privately hosted MariaDB database.

The project focuses on network segmentation, controlled access, and secure communication between EC2 instances.

## Architecture Diagram

![AWS Network Architecture](architecture/aws-architecture.png)

## AWS Infrastructure

| Component | Configuration |
|---|---|
| AWS Region | ap-southeast-2 (Sydney) |
| VPC | 10.0.0.0/16 |
| Public Subnet | 10.0.1.0/24 |
| Private Subnet | 10.0.2.0/24 |
| Web Server | Amazon Linux 2023, EC2 |
| Database Server | Amazon Linux 2023, EC2 |
| Web Server | Nginx |
| Database | MariaDB |
| Instance Type | t3.micro |

## Key Security Features

- Custom VPC with separate public and private subnets.
- Internet Gateway attached to the VPC.
- Separate route tables for public and private subnets.
- Private database EC2 instance without a public IP.
- Security Groups restricting SSH and MySQL access.
- Network ACLs configured for subnet-level traffic filtering.
- MySQL port 3306 is not exposed to the public internet.
- Private subnet has no default internet route.

## Network Architecture
![AWS Network Architecture](aws-secure-network-architecture.png)
**Public Subnet**
- Hosts the Nginx web server.
- Allows web access through HTTP/HTTPS.
- Supports controlled SSH administration.

**Private Subnet**
- Hosts the MariaDB database server.
- No public IP address.
- Database access is restricted to the Web Server Security Group.

**Database Connectivity**
- Established SSH access from the Web Server to the private Database Server.
- Connected to MariaDB using the private IP address.
- Successfully created a database table, inserted a record, and retrieved the data.

## Screenshots

AWS configuration and implementation evidence is available in the `screenshots/` folder.

## Technologies Used

- Amazon Web Services (AWS)
- Amazon EC2
- Amazon VPC
- Internet Gateway
- Route Tables
- Security Groups
- Network ACLs
- Amazon Linux 2023
- Nginx
- MariaDB
- Linux / SSH

## Project Report

[View Project Report](report/Minor-Project-2-Report.pdf)

## Demo Video

Add the Loom recording link here after confirming the video is uploaded and accessible.

## Learning Outcomes

- Understanding AWS VPC networking.
- Configuring public and private subnets.
- Managing network traffic using Security Groups and NACLs.
- Deploying and managing EC2 instances.
- Installing and configuring Nginx and MariaDB.
- Establishing secure private database connectivity.
- Executing SQL queries on a remote database.

## Author

**Rishikesh Gajanan Kadu**

IT Engineering | KITS Autonomous Institute, Ramtek

**Project Type:** Academic Minor Project
