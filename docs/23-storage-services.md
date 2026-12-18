# 23 — EBS, EFS, and Other Storage Types

AWS provides storage services with different access and data models.

## Amazon EBS
Block storage volumes for use with EC2. Commonly used for boot volumes and persistent block storage. EBS volumes are associated with an Availability Zone, and snapshots can be used for backup and recovery workflows.

## Amazon EFS
A managed, elastic file system that can be mounted by multiple Linux-based compute clients. It is designed for shared file access.

## Amazon S3
Object storage accessed through APIs and AWS tools. It is suitable for objects such as images, backups, logs, and data-lake content.

## Comparison

| Service | Storage model | Typical use |
|---|---|---|
| EBS | Block | Disk volume for EC2 |
| EFS | File | Shared file system |
| S3 | Object | Files/objects, backups, static assets, data lakes |

The storage service should be selected based on access semantics, performance, sharing, durability, and cost requirements.
