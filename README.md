# AWS Academy Cloud Architecting [151018]

Hands-on lab portfolio completed as part of the **AWS Academy Cloud Architecting** course, culminating in the **AWS Certified Solutions Architect – Associate (SAA-C03)** certification.

- **Course:** AWS Academy Cloud Architecting [151018]
- **Labs Completed:** 18 (guided + challenge)
- **Capstone Project:** Completed
- **Certification:** AWS SAA-C03 ✅

---

## The Café – A Progressive Architecture Story

A recurring business scenario ran through the entire course: building and evolving a cloud infrastructure for a growing café. Each module added a new capability, mirroring a real-world cloud migration.

```
Module 4  →  Static website on S3
Module 5  →  Dynamic LAMP-stack app on EC2
Module 6  →  Managed RDS database (migrated from EC2)
Module 7  →  Secure custom VPC with public/private subnets
Module 10 →  Auto Scaling + ALB for high availability
Module 14 →  Serverless order system (Lambda + API Gateway + DynamoDB)
```

---

## Labs by Module

| Module | Topic | Lab(s) | Type | Key Services |
|---|---|---|---|---|
| 3 | Securing Access | Exploring IAM | Guided | IAM |
| 4 | Storage with S3 | Creating a Static Website for the Café | Challenge | S3 |
| 5 | Compute with EC2 | Introducing Amazon EFS | Guided | EFS, EC2 |
| 5 | Compute with EC2 | Creating a Dynamic Website for the Café | Challenge | EC2, SSM |
| 6 | Database Layer | Creating an Amazon RDS Database | Guided | RDS, VPC |
| 6 | Database Layer | Migrating a Database to Amazon RDS | Challenge | RDS, Secrets Manager |
| 7 | Networking | Creating a VPC | Guided | VPC, IGW, NAT, NACLs |
| 7 | Networking | Creating a VPC Networking Environment for the Café | Challenge | VPC, EC2, Bastion Host |
| 8 | Connecting Networks | Creating a VPC Peering Connection | Guided | VPC Peering |
| 9 | Security | Securing Applications Using Amazon Cognito | Guided | Cognito, API Gateway |
| 9 | Security | Encrypting Data at Rest Using AWS Encryption Options | Guided | KMS, S3, RDS |
| 10 | HA & Elasticity | Creating a Highly Available Environment | Guided | ALB, Auto Scaling, CloudWatch |
| 10 | HA & Elasticity | Creating a Scalable and HA Environment for the Café | Challenge | ALB, Auto Scaling, RDS Multi-AZ |
| 11 | Automation | Automating Infrastructure with AWS CloudFormation | Guided | CloudFormation |
| 11 | Automation | Automating Infrastructure Deployment | Challenge | CloudFormation, RDS, IAM |
| 13 | Decoupled Arch. | Building Decoupled Applications Using Amazon SQS | Guided | SQS |
| 14 | Serverless | Implementing a Serverless Architecture on AWS | Guided | Lambda, S3, SNS |
| 14 | Serverless | Breaking a Monolithic Node.js App into Microservices | Guided | ECS, ECR, Fargate |
| 14 | Serverless | Implementing a Serverless Architecture for the Café | Challenge | Lambda, API Gateway, DynamoDB |
| 16 | Disaster Recovery | Configuring Hybrid Storage with AWS Storage Gateway | Guided | Storage Gateway, S3 |

---

## Capstone Project

**Multi-tier cloud architecture for the café business**, integrating all major services covered across the course:

- **Networking:** Custom VPC, public/private subnets across 2 AZs, NAT Gateway, bastion host
- **Compute:** EC2 behind an ALB with Auto Scaling across 2 AZs
- **Database:** RDS MySQL (Multi-AZ) with Secrets Manager
- **Serverless:** Lambda + API Gateway + DynamoDB for order processing
- **Security:** IAM least-privilege, KMS encryption at rest, Cognito authentication
- **Automation:** CloudFormation templates for repeatable deployments
- **Monitoring:** CloudWatch alarms and dashboards

**Full services used:**
`VPC` `EC2` `ALB` `Auto Scaling` `RDS` `S3` `EFS` `Lambda` `API Gateway` `DynamoDB` `SQS` `ECS/Fargate` `CloudFormation` `IAM` `KMS` `Cognito` `Secrets Manager` `CloudWatch` `Storage Gateway`

---

## Full Lab Report

See the PDF file included for a detailed breakdown of each lab including objectives, skills demonstrated, and capstone documentation.
