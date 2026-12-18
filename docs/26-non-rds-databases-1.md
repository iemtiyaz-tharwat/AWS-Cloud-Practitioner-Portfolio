# 26 — Non-RDS Database Offerings (Part 1)

AWS offers database services beyond relational databases managed by RDS. Select a database based on the workload's data model and access pattern.

## Amazon DynamoDB

A managed NoSQL key-value and document database designed for low-latency access at scale. Data modeling centers on access patterns, partition keys, and (where needed) sort keys and secondary indexes.

## Amazon ElastiCache

A managed in-memory caching service commonly used to reduce database load and improve response times for frequently accessed data.

## Amazon Redshift

A data warehouse service designed for analytical queries over large datasets, rather than typical high-volume transactional application workloads.

## Key distinction

Operational databases, caches, and analytical warehouses solve different problems. A cache is not normally the system of record, and a data warehouse is not a direct replacement for an OLTP database.
