# Validation results

Date: December 20, 2026. Results transcribed from screenshots, not rerun during documentation packaging.

| ID | Test | Result |
|---|---|---|
| V01 | Terraform CLI available | Pass — 1.17.3 |
| V02 | Provider initialized | Pass — AzureRM 3.117.1 |
| V03 | Provider registration troubleshooting | Pass — subsequent plan successful |
| V04 | Terraform configuration validation | Pass |
| V05 | Initial plan | Pass — 3 add, 0 change, 0 destroy |
| V06 | Initial apply | Pass — 3 added |
| V07 | VNet and backend subnet | Pass — portal verifies CIDRs |
| V08 | Incremental plan | Pass — 1 add, 0 change, 0 destroy |
| V09 | Incremental apply | Pass — 1 added |
| V10 | NSG overview | Pass — default rules, no associations |
| V11 | State inventory | Pass — four addresses |
| V12 | Destroy preview | Pass — 0 add, 0 change, 4 destroy |
| V13 | Actual deletion, empty state, portal verification | Pending evidence |

Observed state inventory:

```text
azurerm_network_security_group.nsg
azurerm_resource_group.rg
azurerm_subnet.subnet
azurerm_virtual_network.vnet
```

The preview does not prove resource removal. This lab did not include packet-level security tests or custom NSG rules. See the [screenshot index](../screenshots/README.md).
