# 25 — Databases and Amazon RDS

Databases organize and manage application data. The appropriate database depends on data structure, query patterns, consistency, scale, and operational requirements.

## Relational databases

Relational databases organize data into tables with defined relationships and commonly use SQL. They are suitable for structured data and transactional workloads.

## Amazon RDS

Amazon Relational Database Service is a managed relational database service. AWS handles many routine infrastructure tasks, while customers remain responsible for areas such as schema design, query design, access configuration, and workload-specific settings.

RDS supports multiple database engines. Features and availability vary by engine and Region.

## Operational considerations

- Backups and retention.
- Multi-AZ deployment for availability.
- Read replicas for read scaling and selected replication use cases.
- Network access and security groups.
- Monitoring, performance, and cost.
