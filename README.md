# Scalable Web Application with ALB and Auto Scaling

AWS Solutions Architect – Associate graduation project (Manara), Project 1.

A highly available three-tier web application design in `us-east-1`, across two Availability Zones.

> This repository documents the architecture design.

![Architecture diagram](architecture.png)

## Architecture breakdown

### 1. Edge and DNS
Route 53 resolves the domain names. CloudFront serves static files from a private S3 bucket using Origin Access Control.

### 2. Public subnets
The Application Load Balancer spans both Availability Zones, is protected by AWS WAF and forwards requests to healthy instances. A NAT Gateway in each AZ gives private instances outbound internet access.

### 3. Application tier
EC2 instances run in private subnets inside an Auto Scaling group, created from a launch template. They have no public IPs and are managed with Session Manager.

### 4. Database tier
RDS MySQL runs in private subnets with Multi-AZ. The primary handles reads and writes, and the standby takes over automatically on failure.

### 5. Monitoring and access control
CloudWatch tracks metrics and raises alarms, SNS sends notifications, and IAM roles control permissions.

## Services

| Service | Purpose |
|---|---|
| VPC | Public, app and database subnets |
| ALB + EC2 Auto Scaling | Load balancing and scaling |
| RDS Multi-AZ | Highly available database |
| S3 + CloudFront | Static content delivery |
| Route 53 | DNS and health checks |
| WAF | Protection against common web attacks |
| IAM + Systems Manager | Permissions and access without SSH |
| CloudWatch + SNS | Dashboards, alarms and notifications |
| Certificate Manager | HTTPS certificates |

## Security

- EC2 and RDS have no public access.
- Security groups allow only: internet → ALB (443) → EC2 (80) → RDS (3306).
- Network ACLs add a second layer of filtering on each subnet tier.
- WAF uses AWS managed rules for common web and SQL injection attacks.

## Scaling and availability

- Auto Scaling: 2 to 4 instances across both AZs.
- Target tracking keeps average CPU around 50%; step scaling handles sharp spikes above 70%.
- The ALB sends traffic only to instances that pass the `/health` check.

## Monitoring

CloudWatch dashboards track EC2 CPU, ALB errors, unhealthy hosts and RDS storage. Alarms send email notifications through SNS.

## Deployment outline

1. Create the VPC, subnets, gateways, route tables and NACLs.
2. Create the security groups and the EC2 IAM role.
3. Create the Multi-AZ RDS database.
4. Request certificates, then create the ALB, launch template and Auto Scaling group.
5. Attach the WAF web ACL to the ALB.
6. Create the S3 bucket, CloudFront distribution and Route 53 records.
7. Set up CloudWatch alarms and SNS.

## Possible improvements

- Add a WAF web ACL to CloudFront.
- Store database credentials in AWS Secrets Manager.
- Define the infrastructure with CloudFormation or Terraform.
