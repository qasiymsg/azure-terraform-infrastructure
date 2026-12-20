# Azure Infrastructure as Code with Terraform

Hands-on Azure infrastructure automation lab demonstrating declarative provisioning, troubleshooting, incremental change management, state verification and controlled teardown planning.

## Project overview

The objective was to provision a small Azure network foundation through Terraform rather than manually creating resources in the portal. The lab used an authenticated Azure Cloud Shell Bash session, persistent Cloud Shell storage, and HashiCorp Configuration Language (HCL).

**Result:** Three initial resources were deployed, then a fourth resource (a network security group) was added without replacing or changing the existing three. All four were verified through Terraform state and the Azure portal. A destroy plan was successfully generated showing four resources to remove; actual deletion is not yet evidenced.

## Architecture

![Logical architecture](docs/architecture.svg)

| Resource | Purpose |
|---|---|
| Resource group | Dedicated scope for the lab (East US) |
| Virtual network | Address space `10.0.0.0/16` |
| Backend subnet | `10.0.1.0/24`, nested in the VNet |
| Network security group | `nsg-web`, created with default rules; not associated with any subnet or NIC |

No VMs, public IP addresses, custom NSG rules, NSG associations or workload connectivity tests were part of this lab. The NSG is a standalone resource, not an enforced subnet security control.

## Technologies

- Terraform CLI 1.17.3 (observed in Cloud Shell)
- HashiCorp AzureRM provider 3.117.1
- Azure Cloud Shell (Bash), Azure CLI, Azure portal
- HCL, virtual networks, subnets and network security groups

## Deployment and validation

| Check | Observed result | Evidence |
|---|---|---|
| Initialization | AzureRM 3.117.1 installed | [03](screenshots/03-terraform-init-success.png) |
| Provider troubleshooting | Registration wait cancelled; configuration corrected | [04a](screenshots/04a-terraform-provider-registration-error.png), [11](screenshots/11-terraform-nsg-configuration.png) |
| Validation | Configuration valid | [05](screenshots/05-terraform-validation-success.png) |
| Initial plan | 3 add, 0 change, 0 destroy | [06](screenshots/06-terraform-initial-plan-success.png) |
| Initial apply | 3 added, 0 changed, 0 destroyed | [07](screenshots/07-terraform-initial-apply-success.png) |
| Incremental plan | 1 add, 0 change, 0 destroy | [12](screenshots/12-terraform-incremental-plan.png) |
| Incremental apply | 1 added, 0 changed, 0 destroyed | [13](screenshots/13-terraform-incremental-apply-success.png) |
| State inventory | 4 managed addresses | [16](screenshots/16-terraform-state-resource-verification.png) |
| Destroy plan | 0 add, 0 change, 4 destroy | [17a](screenshots/17a-terraform-destroy-plan.png), [17b](screenshots/17b-terraform-destroy-plan.png) |
| Actual destruction | Pending verification | Not supplied |

![Incremental apply](screenshots/13-terraform-incremental-apply-success.png)

## Business value

- Standardized, repeatable network deployments reduce manual mistakes and configuration inconsistency.
- Reviewing plans before applying changes helps reduce unintended downtime and enables change approval.
- State provides a record of resources Terraform manages, enabling controlled incremental updates.
- A reviewed destruction plan helps manage lab cleanup and unnecessary cloud spend.

## Reproduction and scope

The included HCL is a reconstructed, sanitized copy of the photographed configuration, with an exact provider version pin and configurable resource group name for safe reproducibility. It has not been executed in this packaging environment. The original deployment was validated in Azure, as documented by the screenshots. Do not use the sample configuration to manage the existing live lab state.

See [deployment instructions](docs/deployment.md), [design](docs/design.md), [operations and troubleshooting](docs/operations.md), [validation results](test-results/validation.md) and [screenshot index](screenshots/README.md).

## Future improvements

- Associate an NSG with the appropriate subnet and define workload-specific least-privilege rules.
- Use reusable modules, unique customer/environment configurations and isolated state.
- Use an access-controlled remote backend and approved CI/CD plans for team collaboration.

## Author

Qasiym Glover — cloud infrastructure and security portfolio. Educational project, not a production-ready deployment.
