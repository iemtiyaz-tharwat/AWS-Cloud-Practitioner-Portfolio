# 09 — AWS Global Infrastructure: Regions and Availability Zones

## Region
A geographic area containing multiple isolated Availability Zones. Choosing a Region affects latency, data residency, service availability, and cost.

## Availability Zone (AZ)
One or more discrete data centers with independent power, networking, and connectivity within a Region. AZs are designed to be isolated from failures in other AZs while connected through low-latency links.

## Multi-AZ design
Deploying across multiple AZs can improve availability and fault tolerance. It does not replace backups or disaster-recovery planning.

## Selection considerations

- Proximity to users and dependent systems.
- Regulatory and data residency requirements.
- Availability of required services and features.
- Pricing and data-transfer considerations.
