# 18 — IAM Users and Groups

AWS Identity and Access Management (IAM) controls who can authenticate and what they are authorized to do in an AWS account.

## IAM user
An identity that can represent a person or workload requiring long-term credentials. For human workforce access, AWS recommends considering federation and IAM Identity Center rather than creating long-lived IAM users where possible.

## IAM group
A collection of IAM users. Permissions can be assigned to a group so users inherit the group's attached policies.

## Authentication vs authorization

- **Authentication:** verifies identity.
- **Authorization:** determines which actions that identity may perform on which resources.

## Least privilege

Grant only the permissions required for a task. Review and remove unnecessary access. Prefer roles and temporary credentials for workloads.
