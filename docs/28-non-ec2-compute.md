# 28 — Non-EC2 Compute Services

AWS provides compute options beyond managing virtual machines directly.

## AWS Lambda

A serverless compute service that runs code in response to events. Customers provide code and configure triggers, permissions, and runtime settings; AWS manages the underlying compute infrastructure.

## Containers

Containers package applications and dependencies into portable units. AWS container services include:
- **Amazon ECS:** container orchestration service.
- **Amazon EKS:** managed Kubernetes service.
- **AWS Fargate:** serverless compute for containers, used with supported orchestration services.

## Other managed application and compute options

AWS also offers services for application deployment and specialized workloads. The appropriate choice depends on control requirements, operational overhead, portability, and workload characteristics.

## EC2 vs serverless vs containers

- EC2 gives more direct control over virtual servers and operating systems.
- Lambda abstracts server management for event-driven functions.
- Containers package applications consistently; orchestration services manage deployment and lifecycle.
