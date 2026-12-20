# Design and rationale

The resource group defines the lab's administrative scope in East US. The VNet establishes a private RFC1918 address space, and the backend subnet reserves a segment inside it. Terraform resource references provide implicit dependency edges: the VNet depends on the resource group; the subnet depends on both; the NSG depends on the resource group. Terraform can therefore determine provisioning order without hard-coded ARM IDs.

The NSG was introduced as a separate resource to demonstrate incremental change. Its default network security rules were visible, but there were zero custom rules and zero subnet/NIC associations. This is infrastructure provisioning, not validated network segmentation enforcement.

## Enterprise application

A company would typically use reviewed modules, per-environment or per-customer configuration, isolated state and access scopes, and approval-gated deployment pipelines. Subscription provisioning requires separate billing/tenant permissions and an appropriate provisioning process. This lab did not create subscriptions or deploy across multiple customers.

## Limitations

No production workloads, high availability, traffic testing, remote state locking, custom security rules or multi-subscription deployment were demonstrated.
