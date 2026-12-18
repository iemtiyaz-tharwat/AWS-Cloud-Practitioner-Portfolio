# 13 — AWS Access Methods

AWS resources can be accessed through several interfaces.

- **AWS Management Console:** browser-based graphical interface.
- **AWS Command Line Interface (CLI):** terminal commands for AWS operations.
- **AWS Software Development Kits (SDKs):** language-specific libraries for calling AWS APIs from applications.
- **AWS APIs:** programmatic service interfaces.

## Credential and access hygiene

Use IAM identities and roles with least privilege. Avoid hard-coding access keys in source code, never commit credentials, and prefer temporary credentials and role-based access where appropriate.

## Practical distinction

The Console is convenient for interactive setup and inspection. CLI and SDKs are useful for automation and repeatable workflows.
