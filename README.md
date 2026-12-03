> [!CAUTION]
> **PAYG zero-spend hold:** This is an educational OCI architecture lab, not a zero-cost deployment template. Its default Terraform configuration includes potentially billable resources (E4 Flex compute, Object Storage, Block Volume, File Storage, and an instance pool). Do not run `terraform apply` in the PAYG tenancy under the £0.00 actual-spend requirement. No live resources are required to study this repository. See [ZERO_SPEND_NOTICE.md](ZERO_SPEND_NOTICE.md).

# oci-architect-associate-lab

Infrastructure-as-code for the Oracle Cloud Infrastructure (OCI) Architect Associate
syllabus (**1Z0-1072-26**). One Terraform repository, four modules, mapped 1:1 to the
exam domains.

This is a study-and-evidence repo: the infrastructure that the exam describes, written
so it can be read, explained, and defended in an interview.

## What this covers

| Exam domain | Weight | Module | Key resources |
|---|---|---|---|
| Networking | 35% | `modules/networking` | VCN, public/private subnets, internet/NAT/service gateways, route tables, security lists, NSGs |
| Storage | 25% | `modules/storage` | Object Storage buckets + lifecycle, Block Volume, File Storage |
| Compute | 20% | `modules/compute` | Instance, instance configuration, instance pool (autoscaling) |
| Identity and Access Management | 20% | `modules/iam` | Compartment, group, policy |

The weights are the published objectives for the 2025 version of the exam. The 2026
blueprint is expected to match; confirm against the Exam Topics module in Oracle MyLearn.

## Repository layout

```
.
├── README.md
├── CHANGELOG.md
├── .gitignore
├── versions.tf
├── providers.tf
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars.example
├── modules/
│   ├── networking/
│   ├── storage/
│   ├── compute/
│   └── iam/
├── docs/
│   ├── architecture.md
│   ├── azure-oci-mapping.md
│   └── costs.md
├── diagrams/
└── .github/workflows/
    └── terraform.yml
```

## Design decisions

Recorded in full in `docs/architecture.md`. In short:

- Hand-written resources expose the primitive OCI resources for learning.
- One compartment per module scope.
- Dynamic groups and policies are least-privilege.
- Availability domains are discovered, not hard-coded.
- Networking uses NSGs in addition to security lists.

## Requirements

| Tool | Version |
|---|---|
| Terraform | >= 1.5.0 |
| OCI provider | >= 5.0.0 |
| Python (diagrams only) | 3.10+ |

## Authentication

The provider reads standard OCI API-key credentials. Either:

- populate `~/.oci/config` and leave the credential variables empty, or
- supply tenancy credentials via `terraform.tfvars` (never committed).

**Never commit API keys or state.** See `docs/architecture.md`.

## Usage

The following commands are suitable for local static inspection only:

```bash
terraform fmt -recursive
terraform init -backend=false
terraform validate
terraform plan
```

A plan is not a billing guarantee. Do not run `terraform apply` or `terraform destroy` in the PAYG tenancy while the £0.00 requirement is in force. The configuration intentionally demonstrates potentially billable resources.

## Status

Shell only. Resources are written and validated; nothing has been applied to a live
tenancy. This repository is not approved for deployment under the zero-spend policy.

## Licence

MIT. See `LICENSE`.
