# Scalable Web Application with ALB and Auto Scaling

AWS Solutions Architect – Associate graduation project.

A highly available three-tier web application design in `us-east-1`, across two Availability Zones.

> This repository documents the architecture design.

![Architecture diagram](architecture.png)

## Solution overview

This project is a design for a highly available three-tier web application on AWS. An Application Load Balancer distributes requests to EC2 instances in an Auto Scaling group across two Availability Zones, and Amazon RDS Multi-AZ provides database failover. CloudFront serves content from a private S3 bucket, AWS WAF protects the load balancer, and CloudWatch with SNS handles alarms and notifications.

## Architecture breakdown

### 1. Edge and DNS
Route 53 handles DNS resolution. CloudFront serves content from a private S3 bucket through Origin Access Control (OAC), with Block Public Access enabled.

### 2. Public subnets
Users reach the Application Load Balancer through the Internet Gateway. The ALB spans both Availability Zones, accepts HTTPS from clients and is protected by AWS WAF. A NAT Gateway in each AZ gives private instances outbound internet access.

### 3. Application tier
EC2 instances run in private app subnets inside an Auto Scaling group spanning both AZs, created from a launch template (`app-lt`). They have no public IPs.

### 4. Database tier
RDS runs in private DB subnets with Multi-AZ. The primary handles reads and writes, replicates synchronously to the standby, and fails over to it automatically.

### 5. Monitoring and access control
CloudWatch alarms send notifications through SNS. IAM roles control permissions, AWS Secrets Manager stores secrets, and Systems Manager is used for management.

## Network layout

VPC: `10.0.0.0/16`

| Subnet | AZ A | AZ B |
|---|---|---|
| Public | 10.0.1.0/24 | 10.0.4.0/24 |
| Private app | 10.0.2.0/24 | 10.0.5.0/24 |
| Private DB | 10.0.3.0/24 | 10.0.6.0/24 |

## Services

| Service | Purpose |
|---|---|
| VPC + Internet Gateway | Network and internet access |
| NAT Gateway | Outbound access for private instances |
| ALB + EC2 Auto Scaling | Load balancing and scaling |
| RDS Multi-AZ | Highly available database |
| S3 + CloudFront | Content delivery |
| Route 53 | DNS resolution |
| WAF | Web application protection |
| Secrets Manager | Secret storage |
| Certificate Manager | TLS certificates |
| IAM + Systems Manager | Permissions and management |
| CloudWatch + SNS | Alarms and notifications |

## Security

- EC2 instances have no public IPs and, like RDS, sit in private subnets.
- The ALB security group allows HTTPS from clients.
- The S3 bucket is private with Block Public Access enabled, and CloudFront reads it through OAC.
- A WAF web ACL is attached to the ALB.

## Deployment outline

1. Create the VPC, subnets, Internet Gateway, NAT Gateways and route tables.
2. Create the security groups and IAM roles.
3. Create the Multi-AZ RDS database.
4. Request ACM certificates, then create the ALB, launch template and Auto Scaling group.
5. Attach the WAF web ACL to the ALB.
6. Create the S3 bucket, CloudFront distribution and Route 53 records.
7. Set up CloudWatch alarms and SNS.
