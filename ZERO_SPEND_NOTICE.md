# PAYG Zero-Spend Hold

**Status: NOT APPROVED FOR DEPLOYMENT**

This repository is an OCI Architect Associate learning lab. It deliberately models real OCI architecture, including resources that can incur charges. It is not the production AKCloud zero-cost deployment stack.

The owner has set a hard requirement of **£0.00 actual OCI expenditure** on an upgraded PAYG tenancy. Until a separate deployment review is completed:

- Do not run `terraform apply`, `terraform destroy`, or OCI create/update/delete commands for this repository.
- Do not create a Resource Manager stack or run an apply job from this repository.
- Do not add OCI credentials to GitHub Actions.
- Use the repository for code reading, formatting, static validation and exam study only.
- Treat all cost estimates as indicative; confirm current regional pricing and tenancy entitlements before any future deployment.

## Known billable resources in the current Terraform configuration

- `VM.Standard.E4.Flex` compute and its boot volume.
- Object Storage bucket usage, requests and egress.
- Additional Block Volume capacity.
- File Storage filesystem and mount target.
- Instance configurations and instance pools.

The networking module also contains NAT/service gateway patterns. Their cost treatment must be checked against current OCI pricing and exact configuration rather than assumed.

## Why this repository is not made Always Free by changing the shape

Changing the compute shape alone would not remove the storage, File Storage, object storage, pool, backup, image licensing, network egress or other cost exposures. The educational module is intentionally preserved as a study example.

## Required approval gates before any future use against a live tenancy

1. Review the exact Terraform plan JSON.
2. Verify live PAYG A1 entitlement and tenancy-wide shared usage.
3. Verify remaining boot/block-volume allowance and image licensing.
4. Verify public IPv4, gateways, egress, storage, backup and all service pricing.
5. Review IAM permissions, compartments, quotas and existing resources.
6. Confirm the expected monthly OCI charge is exactly £0.00 using authoritative tenancy evidence.
7. Obtain explicit approval in a separate change.

Budgets and alerts are notifications, not hard spending caps. A repository notice cannot prevent an operator with OCI permissions from manually provisioning billable resources.
