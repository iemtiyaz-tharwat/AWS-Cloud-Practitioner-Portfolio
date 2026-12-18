# 27 — Non-RDS Database Offerings (Part 2)

This section records the broader non-RDS database topic from the course. The precise service coverage can vary by lesson version, so the notes below focus on common AWS database categories rather than claiming a specific lab was completed.

## Database categories to recognize

- **Key-value/document:** DynamoDB for access patterns built around keys and document attributes.
- **In-memory cache:** ElastiCache to accelerate repeated reads and reduce load on primary data stores.
- **Data warehouse:** Redshift for analytical workloads.
- **Graph databases:** Amazon Neptune for highly connected data and relationship queries.
- **Time-series databases:** Amazon Timestream for time-stamped data.
- **Ledger databases:** Amazon QLDB (where applicable in historical course material); check current AWS service status before planning new implementations.

## Selection questions

- Is the workload transactional or analytical?
- Is the data relational, document, key-value, graph, or time-series?
- What are the latency and throughput requirements?
- What consistency and durability guarantees are required?
- How will the data be backed up, secured, and monitored?
