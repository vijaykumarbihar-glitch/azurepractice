# Azure Terraform Practice — Quick Notes

## 1. Terraform Core Workflow
```bash
terraform init       # Download providers & initialize backend
terraform fmt        # Format HCL files consistently
terraform validate   # Check syntax & internal consistency
terraform plan       # Preview infrastructure changes before apply
terraform apply      # Provision / update resources
terraform destroy    # Clean up lab resources (FinOps!)
```

## 2. Why Modular Structure (`modules/` + `environment/dev/`)?
- **DRY**: Define VNet/NSG/VM logic once in `modules/`, reuse across `dev`, `uat`, and `prod`.
- **Isolation**: Each environment has its own `.tfvars` and state file so a dev change never breaks prod.
- **CI Ready**: `.github/workflows/terraform.yml` validates code automatically on push/PR.

## 3. Good Habits
- Never commit `*.tfstate`, `*.tfvars` with secrets, or `.terraform/` (keep `.gitignore` updated).
- Use explicit variable types, descriptions, and consistent naming/tags.