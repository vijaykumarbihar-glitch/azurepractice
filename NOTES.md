# Terraform for Azure — Basic to Advanced Complete Notes

> Structured guide from **HCL basics** to **modular enterprise Terraform**, remote state operations, lifecycle rules, `moved`/`import` blocks, and real-world debugging.

---

## 🟢 Level 1: BASIC (HCL & Core Workflow)

### 1.1 Terraform Mental Model
Terraform is **declarative IaC**: you describe the **desired end state** in `.tf` files, Terraform compares it to `terraform.tfstate` (last known state) + the live Azure API, computes a **diff plan**, and applies only what changed.

### 1.2 The 5-Step Everyday Workflow
```bash
terraform init       # Downloads provider plugins & sets up remote backend
terraform fmt -recursive   # Formats code consistently
terraform validate   # Checks syntax & internal variable/output references
terraform plan       # Dry-run diff (ALWAYS read before apply!)
terraform apply      # Executes plan to create/update/delete Azure resources
terraform destroy    # Tears down lab resources (never run blindly in Prod!)
```

### 1.3 Key File Roles
- `provider.tf` — Required Terraform/provider versions & Azure provider config
- `variables.tf` — Input parameters with types, descriptions & validation rules
- `terraform.tfvars` — Environment-specific values (`dev`, `uat`, `prod`)
- `main.tf` — Resources & module calls
- `outputs.tf` — Exported values (IDs, private IPs, FQDN) for reuse

---

## 🟡 Level 2: INTERMEDIATE (Loops, Modules & State)

### 2.1 `count` vs `for_each` (Critical!)
- **`count`**: Indexed by **number** (`[0]`, `[1]`, `[2]`). Removing item `0` shifts all indexes and **recreates/destroys** innocent resources!
- **`for_each`** *(preferred!)*: Indexed by **map/set key** (`["dev"]`, `["prod"]`). Removing `"dev"` ONLY deletes `"dev"` — `"prod"` stays untouched!

### 2.2 Folder Separation vs Workspaces
| Approach | Best For | Why |
| :--- | :--- | :--- |
| **Folder per Environment** (`env/dev`, `env/prod`) | Enterprise Prod | Separate backends, RBAC, versions & safe PR diffs |
| **Workspaces** | Quick ephemeral PR/lab envs | Same code, only variables differ |

### 2.3 Useful Lifecycle Meta-Arguments
```hcl
lifecycle {
  prevent_destroy       = true                     # Protects DBs / Key Vault / State storage!
  create_before_destroy = true                     # Reduces downtime on replacements
  ignore_changes        = [tags["LastPatchedOn"]]  # Ignores external automation tag noise
}
```

### 2.4 Reusable Module Best Practices
- Keep modules focused (one cohesive concern: `networking`, `keyvault`, `vm`).
- Pin module versions in Prod (`?ref=v1.4.0`).
- Validate inputs using `validation {}` blocks so bad CIDRs or regions fail fast at `plan`.
- Never put hardcoded secrets or `provider {}` blocks inside child modules!

---

## 🔴 Level 3: ADVANCED (Refactoring, Recovery & Debugging)

### 3.1 Safe Refactoring Without Destroying Prod (`moved` & `import` Blocks)
```hcl
# Rename a resource/module safely without recreate!
moved {
  from = azurerm_virtual_network.main
  to   = module.hub.azurerm_virtual_network.hub
}

# Bring an existing Portal-created resource under Terraform management (TF 1.5+)
import {
  to = azurerm_resource_group.legacy
  id = "/subscriptions/<sub-id>/resourceGroups/rg-legacy-prod"
}
```

### 3.2 State Surgery & Recovery Commands
```bash
terraform state list                        # List every tracked resource
terraform state show azurerm_resource_group.rg
terraform state mv old_addr new_addr        # Move resource address in state
terraform state rm <addr>                   # Stop tracking (does NOT delete in Azure)
terraform force-unlock <LOCK_ID>            # Recover stuck lease (only after verifying no active run!)
```

### 3.3 Debugging & Performance Tips
- Enable verbose trace logs: `TF_LOG=DEBUG terraform plan` (remember to `unset TF_LOG` afterwards so logs don't grow huge!).
- Use `-target=...` **only for emergencies** (causes incomplete graph drift if misused).
- Always run `terraform fmt -check`, `TFLint`, `tfsec`, and `TruffleHog` in CI before merge.
- Use `sensitive = true` on secret variables/outputs — note: **sensitive values are STILL stored in plaintext inside `.tfstate`**, which is why remote state encryption + strict RBAC is mandatory!