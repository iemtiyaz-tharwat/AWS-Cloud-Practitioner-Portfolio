# 20 — IAM Policies and Roles

## IAM policy

A policy is a JSON document that defines permissions. A typical statement includes:

- `Effect`: `Allow` or `Deny`.
- `Action`: the API actions covered.
- `Resource`: the resources covered.
- Optional `Condition`: context-dependent restrictions.

Explicit Deny overrides Allow. Permissions should follow least privilege.

## IAM role

A role is an identity with permissions that can be assumed by a trusted principal. Roles provide temporary credentials and are commonly used by AWS services, applications, and users who need delegated access.

## Trust policy vs permissions policy

- **Trust policy:** defines who or what may assume the role.
- **Permissions policy:** defines what the role can do after it is assumed.

## S3 ARN distinction

For S3 permissions, listing a bucket uses the bucket ARN, while object actions such as reading an object use an object ARN.

- Bucket: `arn:aws:s3:::example-bucket`
- Objects: `arn:aws:s3:::example-bucket/*`

The exact actions should match the task. For example, `s3:ListBucket` is a bucket-level action; `s3:GetObject` is an object-level action.
