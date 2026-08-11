# 🚀 Terraform CI/CD Pipeline with DevSecOps

A **Terraform Infrastructure as Code (IaC)** project implementing a secure
**CI/CD pipeline using GitHub Actions**, with automated security and code-quality
checks before infrastructure deployment.

## 🛠️ Tech Stack

- ☁️ Azure
- 🏗️ Terraform
- 🔄 GitHub Actions
- 🔐 GitLeaks
- 🛡️ tfsec
- 🔍 TFLint
- 📦 Terraform Modules

## 📂 Repository Structure

```text
Github_Action_Pipeline/
│
├── environments/
│   ├── preprod/
│   │   ├── .gitleaks.toml
│   │   ├── .terraform.lock.hcl
│   │   ├── gitleaks-report.json
│   │   ├── main.tf
│   │   ├── provider.tf
│   │   ├── terraform.tfvars
│   │   ├── tflint-report.json
│   │   ├── tfsec-report.json
│   │   └── variables.tf
│   │
│   └── prod/
│       ├── .terraform.lock.hcl
│       ├── main.tf
│       ├── provider.tf
│       ├── terraform.tfvars
│       └── variables.tf
│
├── modules/
│
├── .gitignore
└── LICENSE
🔄 CI/CD Workflow
👨‍💻 Developer
     │
     ▼
📦 Git Push / Pull Request
     │
     ▼
🔄 GitHub Actions
     │
     ├── 🔍 Terraform Validation
     ├── 🔍 TFLint
     ├── 🛡️ tfsec
     ├── 🔐 GitLeaks
     │
     ▼
📋 Terraform Plan
     │
     ▼
🧪 Pre-Production
     │
     ▼
👤 Approval
     │
     ▼
🚀 Production
     │
     ▼
☁️ Azure Infrastructure
🔐 DevSecOps Security

Security is integrated into the CI/CD pipeline using:

Tool	Purpose
🔐 GitLeaks	Detect hardcoded secrets and credentials
🛡️ tfsec	Scan Terraform code for security vulnerabilities
🔍 TFLint	Terraform linting and best-practice checks
🧪 Pre-Production Security Reports

The Pre-Production environment generates:

gitleaks-report.json
tfsec-report.json
tflint-report.json

These reports provide visibility into security and code-quality issues
before Production deployment.

🏗️ Terraform

The infrastructure is managed using Terraform with:

📦 Reusable Terraform Modules
🌍 Environment-specific configurations
🔧 Variables
☁️ Azure Provider
🔒 Terraform Dependency Lock File
🧪 Pre-Production validation
🚀 Production deployment
⚡ Terraform Commands
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
🎯 Project Objectives
🏗️ Implement Infrastructure as Code
🔄 Automate infrastructure deployment
🔐 Integrate security into CI/CD
🛡️ Detect secrets and Terraform vulnerabilities early
🔍 Enforce Terraform coding standards
🧪 Validate infrastructure in Pre-Production
🚀 Promote only validated changes to Production
🔒 Security Best Practices

Never commit credentials, passwords, API keys or other sensitive
information to the Git repository.

Recommended authentication mechanisms:

🔐 Azure Key Vault
🔑 GitHub Secrets
🆔 Azure Managed Identity
🔒 GitHub OIDC / Workload Identity Federation
🚀 Future Enhancements
🔐 GitHub OIDC authentication with Azure
🔒 Azure Key Vault integration
🧪 Terratest
🛡️ Checkov
📦 Terraform remote state
🚦 GitHub Environment approvals
📊 Pipeline artifact publishing
☁️ Azure Policy integration
👨‍💻 Author

Shray Sood

Azure • Terraform • DevSecOps • GitHub Actions • CI/CD

⭐ Secure Infrastructure. Automate Everything. Deploy with Confidence.


