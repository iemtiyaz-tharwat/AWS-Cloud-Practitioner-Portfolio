# 15 — S3 Storage Classes

S3 storage classes support different access patterns and cost profiles.

| Storage class family | Typical use |
|---|---|
| S3 Standard | Frequently accessed data |
| S3 Intelligent-Tiering | Data with changing or unknown access patterns |
| S3 Standard-IA | Infrequently accessed data that still needs rapid access |
| S3 One Zone-IA | Infrequently accessed, recreatable data stored in one AZ |
| S3 Glacier Instant Retrieval | Archive data needing millisecond retrieval |
| S3 Glacier Flexible Retrieval | Archive data where retrieval can take longer |
| S3 Glacier Deep Archive | Long-term archive with the lowest-cost storage and longer retrieval |

Consider storage cost, retrieval cost, minimum storage duration, retrieval time, and resilience characteristics before selecting a class. Availability and exact class details should be checked against current AWS documentation.
