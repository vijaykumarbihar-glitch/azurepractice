# Azure Terraform Practice

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

Modular **Terraform** practice repository for Microsoft Azure featuring reusable `modules/`, isolated environment layout (`environment/dev/`), and automated **GitHub Actions** CI workflow (`.github/workflows/terraform.yml`).

## Structure
- `modules/` — Reusable Terraform configuration (`main.tf`, `variables.tf`)
- `environment/dev/` — Dev environment root (`main.tf`, `provider.tf`, `variables.tf`, `terraform.tfvars`)
- `.github/workflows/terraform.yml` — Automated Terraform CI workflow

> Maintained by **Vijay Kumar** — DevSecOps Engineer & Azure Cloud Architect | [LinkedIn](https://www.linkedin.com/in/vijay-kumar-hwl)