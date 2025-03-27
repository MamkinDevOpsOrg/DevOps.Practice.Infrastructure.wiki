
# 🚀 DevOps Onboarding Guide

This guide will help you get up and running as a **DevOps engineer** on this repository.

---

## 📁 Project Structure

```bash
.github/workflows/terraform-ci.yml   # GitHub Actions (CI/CD workflows)
terraform/
├── infra_bootstrap/                 # Creates S3 backend (one-time setup)
│   ├── mainS3.tf
│   └── variablesS3.tf
│
├── main_project/                    # Main infrastructure (EC2 + future resources)
│   ├── backend.tf
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf│
```

---

## ✅ Initial Setup

### 1. AWS Credentials
You will need an IAM user with the following minimum permissions: AmazonEC2FullAccess, AmazonS3FullAccess.
Then configure your local environment:
```bash
export AWS_ACCESS_KEY_ID=your_key
export AWS_SECRET_ACCESS_KEY=your_secret
```

In CI/CD, these values are stored as GitHub Secrets:
```bash
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

### 2. Bootstrap the S3 Backend
This step is run only once to create the remote backend for Terraform state.
```bash
cd terraform/infra_bootstrap
terraform init
terraform apply
```
This creates the S3 bucket with versioning enabled for remote state storage.

### 3. Deploy the Main Infrastructure
After backend is ready, move to the main project folder:
```bash
cd ../main_project
terraform init
terraform plan
terraform apply
```

---

## 🔄 GitHub Actions (CI/CD)
GitHub Actions automates validation and apply steps:
| Action              | Trigger            | What Happens                          |
|---------------------|--------------------|---------------------------------------|
| `terraform validate`| On PR to `main`    | Checks Terraform syntax               |
| `terraform plan`    | On PR to `main`    | Posted as comment under the PR        |
| `terraform apply`   | On merge to `main` | Applies infrastructure changes        |


You can find workflows in `.github/workflows/terraform-ci.yml`

---

## ☁️ Terraform Remote State
We use remote state stored in S3.
See configuration in: `main_project/backend.tf`
Do not edit `.tfstate` file manually unless absolutely necessary.
Recovery options include S3 versioning or `terraform import`.

---

## 📦 Import Existing AWS Resources
If you create an EC2 manually and want to track it in Terraform:
1. Add it to `main.tf` as a new resource
2. Run the import:
```bash
terraform import aws_instance.manual_instance i-xxxxxxxxxxxxxxxxx
```
3. Run `terraform plan` to check for drift



