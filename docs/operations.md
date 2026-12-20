# Operations and troubleshooting

## Provider-registration issue

After initialization, the first plan reported waiting on registration of several unrelated Azure resource providers and a cancelled context. The evidence does not establish whether the cause was permissions or a cancelled wait. The AzureRM 3.x configuration was updated to use `skip_provider_registration = true`, then formatting, validation and planning succeeded. This is version-specific; skipping registration does not grant permissions or register required namespaces. Confirm required providers are registered with authorized administrators.

## State and change control

Review the plan before any apply; if the apply regenerates a plan, review it again. Never assume all changes are harmless. For production, use protected remote state, separate environments and reviewed saved plans. State and plan files can include sensitive identifiers and secrets; keep them private. The lab used locally persisted state in its Cloud Shell directory.

## Controlled cleanup

Before deleting, record the walkthrough and save desired evidence. Return to the **original** lab directory and verify the intended Azure subscription, state and resource group. Check that the resource group contains only lab resources; removal of a resource group can affect resources not tracked by Terraform. Never run this from unrelated state or a shared resource group.

```bash
terraform state list
terraform plan -destroy
```

The historical plan reported 0 to add, 0 to change, 4 to destroy. When ready and authorized, run:

```bash
terraform destroy
```

Review the proposed addresses and scope again. Type `yes` only if the plan is correct. After completion, verify an empty `terraform state list` and check in the Azure portal that the intended lab resource group is gone. Do not delete separately managed Cloud Shell storage or unrelated resources.

Capture and redact:
- `18-terraform-destroy-success.png` — successful destroy summary.
- `19-terraform-post-destroy-state.png` — empty state list.
- `20-resource-group-deletion-verification.png` — portal or CLI confirmation that the intended resource group no longer exists.

Only then update the README and validation results to state actual destruction was verified. No teardown completion or walkthrough recording was supplied in the archive.
