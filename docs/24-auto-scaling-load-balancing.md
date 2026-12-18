# 24 — Auto Scaling Groups and Load Balancers

## Elastic Load Balancing (ELB)

A load balancer distributes incoming traffic across registered targets, such as EC2 instances, across one or more Availability Zones.

Common load balancer types include:
- **Application Load Balancer (ALB):** Layer 7 HTTP/HTTPS routing, including host- and path-based rules.
- **Network Load Balancer (NLB):** Layer 4 load balancing for TCP, UDP, and TLS use cases.
- **Gateway Load Balancer:** supports deployment and scaling of virtual network appliances.

## EC2 Auto Scaling

An Auto Scaling group maintains a desired number of EC2 instances and can scale capacity according to policies, schedules, or health-related conditions.

## How they work together

A load balancer distributes traffic to healthy targets. An Auto Scaling group adjusts the number of instances to match demand and helps replace unhealthy instances.

Scaling improves capacity and resilience, but application state, database capacity, and deployment design must also be considered.
