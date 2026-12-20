# Deployment runbook

The historical lab used Azure Cloud Shell with a mounted storage share and a working directory under `~/clouddrive/terraform-lab`. The code in this repository is reconstructed from the screenshots, not a copy of the private Terraform state. Use a new, isolated lab directory and fresh state; do not run these sample files against your existing lab.

## Prerequisites

- An authorized Azure subscription and permission to create a dedicated lab resource group and the associated networking resources.
- Terraform and Azure CLI available; lab CLI version 1.17.3 and provider 3.117.1.
- Microsoft.Network registered in the intended subscription. If registration is needed, obtain approval from an authorized administrator.
- Choose a unique unused resource group name. Confirm the subscription privately, and do not paste its ID into public documentation.

Check identity context before deploying:

```bash
az account show --output table
az provider show --namespace Microsoft.Network --query registrationState -o tsv
terraform version
```

Set the resource group name via an environment variable in the same shell (choose your own new name):

```bash
export TF_VAR_resource_group_name="rg-lab04-tf-demo"
```

## Phase 1: initial deployment

In a **new** clone, temporarily disable the NSG definition before the first apply to reproduce the historical three-resource deployment:

```bash
mv nsg.tf nsg.tf.disabled
terraform init
terraform fmt
terraform validate
terraform plan
```

Expect 3 add, 0 change, 0 destroy. Review all targets. Run `terraform apply`, inspect the regenerated plan and type `yes` only if it describes the intended resources. Expect 3 added. Verify the VNet and its subnet in the portal.

## Phase 2: incremental NSG deployment

```bash
mv nsg.tf.disabled nsg.tf
terraform fmt
terraform validate
terraform plan
```

Expect 1 add, 0 change, 0 destroy. Run `terraform apply` and approve only the intended plan. Confirm the NSG in the portal and verify:

```bash
terraform state list
```

Four managed addresses are expected. The NSG has default rules only and is not attached. Do not claim it filters the backend subnet.

For a one-step fresh deployment, leave all three .tf files in place and expect four creations in the initial plan.

## Phase 3: teardown

Follow [operations and troubleshooting](operations.md). A destroy preview does not delete any resource. The original lab's evidenced result was 4 planned deletions, not a confirmed teardown.

## Reproducibility and repository hygiene

The screenshot used `~> 3.0` and installed 3.117.1. This sample pins that observed version. Run init to generate the authentic dependency lock file and commit that file if publishing the actual configuration. Do not commit local state, plan files, secrets, credentials, or the .terraform directory. The code has not been run or provider-validated in this packaging environment.
