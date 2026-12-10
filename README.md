# aws-vpc-infrastructure-project
AWS VPC infrastructure with public and private subnets, EC2 and Nginx deployment


Project Overview

Designed and deployed a custom AWS Virtual Private Cloud (VPC) to understand cloud networking, subnet isolation, internet connectivity, and EC2 deployment.

Architecture Components

Amazon VPC
Public and Private Subnets
Internet Gateway (IGW)
Public and Private Route Tables
EC2 Instance (Amazon Linux 2023)
Security Groups
Network ACLs
Nginx Web Server

Architecture

The VPC contains separate public and private subnets.

The public subnet uses an Internet Gateway and a public route table to enable internet connectivity for the EC2 instance.
The private subnet uses a separate route table and is isolated from direct inbound internet access.

Implementation

Created a custom VPC.
Created public and private subnets.
Attached an Internet Gateway.
Configured route tables and subnet associations.
Created and launched an EC2 instance.
Configured security groups and network ACLs.
Established SSH connectivity.
Installed and configured Nginx.
Tested HTTP access to the web server.
Created a Private Security Group for launching private EC2
Launched a Private EC2 using private IP of the public EC2 with Private Security Group in it.

Technologies Used

AWS
Amazon EC2
Amazon VPC
Linux (Amazon Linux 2023)
SSH
Nginx

Future Enhancements

Connecting Public and Private EC2 to establish communication using the EC2 Key , public IP of public EC2 and having common private IP between both the EC2 insatnce.
Configure NAT Gateway for private subnet outbound connectivity.
Implement VPC Flow Logs.
Automate infrastructure provisioning using Terraform.
Learning Outcomes
Hands-on experience with AWS networking, Linux administration, infrastructure configuration, and troubleshooting.

