# AWS Cloud Practitioner — Learning & Hands-on Portfolio

A structured record of my learning journey through **AWS Cloud Practitioner (CLF-C02)**, combining foundational cloud concepts, AWS service knowledge, and hands-on console practice.

> **Scope and accuracy:** This repository documents the topics covered in my learning playlist and the practical work for which I currently have supporting screenshots. A topic being documented does not automatically mean that I completed a separate hands-on lab for it. Practical evidence is marked independently below.

## Learning resource

- **Course:** AWS Certified Cloud Practitioner (CLF-C02)
- **Instructor:** Ahmed Elfakharany
- **Coverage:** 28 lessons, from cloud fundamentals through AWS compute services
- **Status:** Studied the playlist and applied the practical exercises included in it.

## What I studied

The notes are organized around the course sequence:

1. [Introduction to AWS Cloud Practitioner](docs/01-course-overview.md)
2. [Cloud Computing Fundamentals](docs/02-cloud-fundamentals.md)
3. [Virtualization](docs/03-virtualization.md)
4. [Cloud Deployment Models](docs/04-cloud-deployment-models.md)
5. [Cloud Service Models: IaaS, PaaS, SaaS](docs/05-cloud-service-models.md)
6. [AWS Design Principles](docs/06-aws-design-principles.md)
7. [Scaling Methods](docs/07-scaling.md)
8. [Coupling Methods](docs/08-coupling.md)
9. [AWS Global Infrastructure: Regions and Availability Zones](docs/09-global-infrastructure.md)
10. [Edge Locations](docs/10-edge-locations.md)
11. [AWS Management Solutions](docs/11-management-solutions.md)
12. [Configuration Management](docs/12-configuration-management.md)
13. [AWS Access Methods](docs/13-access-methods.md)
14. [Amazon S3](docs/14-s3.md)
15. [S3 Storage Classes](docs/15-s3-storage-classes.md)
16. [S3 Characteristics](docs/16-s3-characteristics.md)
17. [Creating an S3 Bucket — Lab](labs/03-s3/README.md)
18. [IAM Users and Groups](docs/18-iam-users-groups.md)
19. [Creating an IAM User — Lab](labs/01-iam/README.md)
20. [IAM Policies and Roles](docs/20-iam-policies-roles.md)
21. [EC2 Instances and Security Groups](docs/21-ec2-security-groups.md)
22. [EC2 Launch Types](docs/22-ec2-launch-types.md)
23. [EBS, EFS, and Other Storage Types](docs/23-storage-services.md)
24. [Auto Scaling Groups and Load Balancers](docs/24-auto-scaling-load-balancing.md)
25. [Databases and Amazon RDS](docs/25-databases-rds.md)
26. [Non-RDS Database Offerings — Part 1](docs/26-non-rds-databases-1.md)
27. [Non-RDS Database Offerings — Part 2](docs/27-non-rds-databases-2.md)
28. [Non-EC2 Compute Services](docs/28-non-ec2-compute.md)

## Practical work and evidence

The following labs currently have screenshot folders prepared for my evidence:

| Lab | Current evidence status |
|---|---|
| IAM users, groups, and policies | Screenshots available |
| EC2 instance launch and configuration | Screenshots available |
| Amazon S3 bucket and object management | Screenshots available |

Add only screenshots that show your own AWS console work. Each lab README lists suggested evidence and what each screenshot should demonstrate.

Other practical topics are documented as course knowledge or future hands-on work where applicable. They must not be described as completed labs until the corresponding work has actually been performed and verified.

## Repository structure

```text
.
├── README.md
├── docs/                  # Course notes, concepts, and service summaries
├── labs/
│   ├── 01-iam/
│   ├── 02-ec2/
│   └── 03-s3/
├── planned-labs/           # Additional hands-on exercises not yet evidenced
└── resources/
    └── learning-resources.md
```

## Key learning outcomes

- Explain cloud computing, virtualization, and cloud deployment/service models.
- Understand AWS global infrastructure and the purpose of Regions, Availability Zones, and Edge Locations.
- Describe core AWS design principles, scaling, and loose coupling.
- Explain identity and access management concepts, including users, groups, policies, and roles.
- Understand object storage with Amazon S3 and its storage classes.
- Describe EC2 fundamentals, instance launch choices, and security groups.
- Distinguish block, file, and object storage services.
- Recognize AWS database and compute service categories, including managed and serverless options.

## Evidence and security

Before committing screenshots:
- Never upload passwords, access keys, secret keys, private keys, session tokens, or `.pem` / `.ppk` files.
- Hide account identifiers, sensitive public IPs, personal email addresses, and any confidential resource names where appropriate.
- Do not include billing details or payment information.
- Prefer screenshots that show the configuration and resulting resource state rather than temporary success notifications.

## Certification note

This repository documents learning and practical exercises. It does **not** claim that I have passed the AWS Certified Cloud Practitioner exam or earned the certification.
