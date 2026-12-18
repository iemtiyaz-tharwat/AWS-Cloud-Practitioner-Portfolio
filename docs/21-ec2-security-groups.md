# 21 — Amazon EC2 Instances and Security Groups

Amazon Elastic Compute Cloud (EC2) provides resizable compute capacity in the AWS Cloud.

## EC2 instance concepts

An instance is a virtual server. When launching one, typical choices include:

- Amazon Machine Image (AMI): operating system and preconfigured software image.
- Instance type: CPU, memory, storage, and network capacity profile.
- Key pair: authentication mechanism for supported connection methods.
- Network settings: VPC, subnet, public IP assignment, and related configuration.
- Storage: attached EBS volumes and other supported storage.
- Security group: virtual firewall controlling inbound and outbound traffic.

## Security groups

Security groups are stateful virtual firewalls associated with network interfaces/instances.

- Inbound rules control incoming traffic.
- Outbound rules control outgoing traffic.
- Rules specify protocol, port range, and source/destination.
- Responses to allowed traffic are permitted automatically because security groups are stateful.

Avoid opening management ports such as SSH (22) or RDP (3389) to the entire internet unless there is a deliberate, temporary, justified reason.
