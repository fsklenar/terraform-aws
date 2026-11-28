# terraform-aws

Terraform code for AWS, organised as reusable modules plus per-environment root modules. It provisions a shared VPC and several independent projects on top of it:

- **Shared VPC**: public, private and database subnets across all availability zones
- **webapp**: SSH jump host with an Elastic IP, application server with a persistent EBS volume, and a PostgreSQL RDS instance
- **data-import**: a single EC2 instance with its own S3 bucket
- **aws-k8s-backup**: an S3 bucket used by Velero for Kubernetes backups

Deploying to a different environment only requires changing `locals.tf` and `terraform.tfvars`.

## Table of contents

- [Repository structure](#repository-structure)
- [How it fits together](#how-it-fits-together)
- [Modules](#modules)
- [Projects](#projects)
- [Prerequisites](#prerequisites)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Remote state](#remote-state)
- [Security groups](#security-groups)
- [Outputs](#outputs)
- [Adding a new environment or project](#adding-a-new-environment-or-project)
- [CI/CD](#cicd)
- [Security notes](#security-notes)
- [Further reading](#further-reading)

## Repository structure

```
.
├── modules/                          # reusable building blocks
│   ├── vpc/                          # VPC with public/private/database subnets
│   ├── ec2/                          # EC2 instance (encrypted gp3 root volume, optional EIP)
│   └── key_pair/                     # RSA-4096 key pair, private key saved locally
├── environments/
│   ├── common/                       # shared code, symlinked into every environment
│   │   ├── dev-provider.tf           # AWS provider + default tags
│   │   ├── variables_common.tf       # aws_id, region, owners, env, cidr_mask, ...
│   │   ├── vpc/                      # vpc.tf, output.tf
│   │   └── webapp/                   # EC2, EBS, RDS, security groups, outputs
│   └── dev/
│       ├── shared/
│       │   └── vpc/                  # shared VPC for the dev environment
│       └── projects/
│           ├── webapp/               # jump host + app server + RDS
│           ├── data-import/          # EC2 + S3 bucket
│           └── aws-k8s-backup/
│               └── salaserver/       # S3 bucket for Velero backups
├── terraform-policy.js               # example IAM policy for the deploying user/role
├── README_terraform.MD               # notes: Terraform in GitLab CI/CD
├── README_terraform_env.MD           # notes: multi-environment layout
└── README_terraform_sharedvpc.MD     # notes: sharing a VPC between configurations
```

## How it fits together

- Each folder under `environments/dev/` is an **independent root module** with its own state file.
- Files in `environments/common/` are **symlinked** into the environment folders (for example `webapp/ec2_app.tf -> ../../../common/webapp/ec2_app.tf`). The environment folder supplies only what differs: `backend.tf`, `locals.tf`, `variables.tf` and `terraform.tfvars`.
- Projects read the VPC from its remote state (`terraform_remote_state`), so the **shared VPC must be applied first**.
- Resource names are built in `locals.tf` as `<owners>-<env>-<project>` (for example `iptiq-dev-webapp`).
- The AWS provider adds default tags `Terraform`, `Environment` and `Source` (the path the code was applied from) to every resource.

```
modules/*  ◄── environments/common/* (symlinked) ──► environments/dev/shared/vpc
                                                    environments/dev/projects/webapp ──┐
                                                    environments/dev/projects/data-import ─┼─ read VPC state
                                                    environments/dev/projects/aws-k8s-backup (standalone)
```

## Modules

| Module | Wraps | What it does |
|--------|-------|--------------|
| `modules/vpc` | `terraform-aws-modules/vpc/aws` | VPC `10.<cidr_mask>.0.0/16` with 3 public (`.100-.102`), 3 private (`.10-.12`) and 3 database (`.110-.112`) `/24` subnets, optional NAT gateway and database subnet group. Public subnets do **not** auto-assign public IPs |
| `modules/ec2` | `terraform-aws-modules/ec2-instance/aws` | Instance with encrypted gp3 root volume, optional Elastic IP and public IP, existing key pair and security group |
| `modules/key_pair` | `aws_key_pair`, `tls_private_key`, `local_file` | Generates an RSA-4096 key, registers the public key in AWS, writes the private key (mode `600`) to the path you choose |

## Projects

### Shared VPC (`environments/dev/shared/vpc`)

Creates the VPC named `vpc-<aws_id>-<owners>-<env>` using all available AZs in the region, with a database subnet group and **no NAT gateway** (to save cost). Exports VPC ID, CIDR, subnet IDs, AZs and the DB subnet group name.

### webapp (`environments/dev/projects/webapp`)

| Resource | Details |
|----------|---------|
| Jump host | `t2.micro`, Ubuntu 24.04, Elastic IP, public subnet. SSH from the whitelisted IP, HTTP/HTTPS from anywhere |
| App server | `t2.micro`, Ubuntu 24.04, public subnet. SSH only from the jump host, HTTP/HTTPS from inside the VPC |
| EBS volume | Separate gp3 data volume attached at `/dev/sdf`. `prevent_destroy` is on and a final snapshot is taken |
| RDS | PostgreSQL in the database subnets, password managed by AWS Secrets Manager, final snapshot on delete, port 5432 open only to the VPC |
| Key pair | One generated RSA-4096 key shared by both instances, saved to `~/.ssh/id-rsa-<name>-ec2.key` |
| AMI | Latest Canonical Ubuntu 24.04 (Noble) |

### data-import (`environments/dev/projects/data-import`)

A single `t2.micro` EC2 instance (fixed AMI from `locals.tf`) with its own security group, key pair and an S3 bucket named after the project. It is a standalone copy of the pattern rather than a symlinked one.

### aws-k8s-backup (`environments/dev/projects/aws-k8s-backup/salaserver`)

An S3 bucket (`k8s-sala-backup`) used as the Velero backup target for the Kubernetes cluster. It has its own provider and backend and does not use the VPC.

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) `>= 1.9`
- AWS provider `>= 6.0` (downloaded automatically)
- An AWS account and credentials with sufficient permissions (see `terraform-policy.js`)
- An S3 bucket for Terraform state (this repo uses `terraform-<account-id>-state` in `eu-central-1`)

Authenticate with the AWS CLI or environment variables:

```bash
aws configure
# or
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_DEFAULT_REGION="eu-central-1"
```

## Quick start

### 1. Deploy the shared VPC

```bash
cd environments/dev/shared/vpc
terraform init
terraform plan
terraform apply
```

### 2. Deploy a project

```bash
cd environments/dev/projects/webapp     # or data-import
terraform init
terraform plan
terraform apply
```

### 3. Connect through the jump host

```bash
ssh -i ~/.ssh/id-rsa-<owners>-<env>-webapp-ec2.key ubuntu@$(terraform output -raw public_ip_jump)

# to reach the app server via the jump host
ssh -i ~/.ssh/id-rsa-<owners>-<env>-webapp-ec2.key \
    -J ubuntu@<jump_public_ip> ubuntu@<private_ip_app>
```

### Destroy

Destroy projects first, the VPC last. The webapp EBS volume has `prevent_destroy`, so remove that lifecycle block first if you really want it deleted.

## Configuration

Set values in each folder's `terraform.tfvars`.

### Common variables

| Variable | Description | Default |
|----------|-------------|---------|
| `aws_id` | AWS account ID, used in resource names | required |
| `region` | AWS region | `""` (set in tfvars, e.g. `eu-central-1`) |
| `owners` | Organisation or owner name, used in names and tags | required |
| `env` | Environment name (`dev`, `test`, `prod`) | `""` |
| `cidr_mask` | Second octet of the VPC range (`10.<cidr_mask>.0.0/16`) | required |
| `resource_tags` | Default resource tags | required |
| `whitelist-ssh-ip` | CIDR allowed to SSH to the jump host / data-import instance | a hard-coded `/32` |

### webapp variables

| Variable | Description |
|----------|-------------|
| `root_size` | Root volume size in GB (EC2) |
| `ebs_size` | Data EBS volume size in GB |
| `rds_instance_class` | RDS instance class (for example `db.t4g.micro`) |
| `rds_engine` | PostgreSQL engine version (for example `17`) |
| `rds_storage` | RDS allocated storage in GB |
| `rds_backup_retention_period` | Backup retention in days |
| `db_prefix` | Database name |

### data-import variables

| Variable | Description |
|----------|-------------|
| `root_size` | Root volume size in GB |
| `ebs_size` | Declared, but no EBS volume is created in this project |

Override the SSH whitelist without editing code:

```hcl
whitelist-ssh-ip = "203.0.113.10/32"
```

## Remote state

State is stored in an S3 bucket in `eu-central-1`:

| Component | State key |
|-----------|-----------|
| Shared VPC | `dev/vpc` |
| webapp | `dev/webapp` |
| data-import | `dev/data-import` |
| aws-k8s-backup | `aws-k8s-backup` |

Projects read the VPC state with:

```hcl
data "terraform_remote_state" "vpc_main" {
  backend = "s3"
  config = {
    bucket = "terraform-<account-id>-state"
    key    = "dev/vpc"
    region = "eu-central-1"
  }
}
```

To use your own bucket, update every `backend.tf`, `data-import/main.tf` and `common/webapp/main.tf`.

## Security groups

| Group | Inbound | Outbound |
|-------|---------|----------|
| `ec2-jump-sg` | TCP 22 from `whitelist-ssh-ip`; TCP 80, 443 from `0.0.0.0/0` | all |
| `ec2-app-sg` | TCP 22 from the jump host's private IP; TCP 80, 443 from the VPC CIDR | all |
| `rds-pg-sg` | TCP 5432 from the VPC CIDR | default |
| `ec2-data-import-sg` | TCP 22 from `whitelist-ssh-ip`; TCP 443 from the VPC CIDR | all |

## Outputs

**VPC**: `vpc_id`, `vpc_cidr_block`, `public_subnets`, `private_subnets`, `database_subnets`, `azs`, `database_subnet_group_name`

**webapp**

| Output | Description |
|--------|-------------|
| `public_ip_jump` | Jump host public IP (Elastic IP) |
| `instance_id_jump`, `instance_id_app` | EC2 instance IDs |
| `private_ip_jump`, `private_ip_app` | Private IPs |
| `rds_instance_endpoint` | PostgreSQL endpoint |
| `secret_name` | Secrets Manager reference for the RDS master password |
| `ami_id` | Ubuntu AMI used |

**data-import**: `public_ip_ec2`, `instance_id`, `private_ip_ec2`

## Adding a new environment or project

**New environment** (for example `prod`):

1. Copy `environments/dev` to `environments/prod`.
2. Edit `terraform.tfvars` (`env`, `cidr_mask`, sizes) and every `backend.tf` (unique state keys, for example `prod/vpc`).
3. Update the VPC state key in `common/webapp/main.tf` if the projects should read the prod VPC. Copied symlinks keep pointing at `environments/common`.
4. Deploy the VPC first, then the projects.

**New project:**

1. Create `environments/dev/projects/<name>/` with `backend.tf` (unique key), `locals.tf`, `variables.tf` and `terraform.tfvars`.
2. Symlink the shared files you need:
   ```bash
   ln -s ../../../common/dev-provider.tf dev-provider.tf
   ln -s ../../../common/variables_common.tf variables_common.tf
   ```
3. Add a `terraform_remote_state` data source for the VPC and use the `modules/*` modules.

## CI/CD

The `README_terraform.MD` file describes running these configurations in GitLab CI/CD pipelines (validate, plan, manual apply). No pipeline file is included in this repository.

## Security notes

- **Private SSH keys end up in Terraform state.** The `key_pair` module uses `tls_private_key`, so the key is stored in the state file as well as in `~/.ssh`. Keep the state bucket private and encrypted, and consider supplying your own public key instead.
- The webapp EBS data volume is created with `encrypted = false`.
- `terraform.tfvars` files are committed and contain the account ID and organisation name. Do not add secrets to them. The RDS password is generated and held by AWS Secrets Manager (`manage_master_user_password = true`).
- Replace the default SSH whitelist with your own IP before applying.
- `terraform-policy.js` allows EC2, RDS, S3, ELB, autoscaling, CloudWatch, CloudFront, Route 53, Logs, Events, SSM, KMS and Secrets Manager, and denies IAM user, group and provider management. Narrow it further for production.
- Enable bucket versioning and encryption on the state bucket, and DynamoDB or S3 locking for concurrent runs.

## Further reading

- [`README_terraform.MD`](README_terraform.MD): Terraform in GitLab CI/CD
- [`README_terraform_env.MD`](README_terraform_env.MD): multi-environment folder layout
- [`README_terraform_sharedvpc.MD`](README_terraform_sharedvpc.MD): sharing a VPC between configurations
