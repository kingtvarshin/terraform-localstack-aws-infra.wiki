# 🧱 Lambda Deployment Architecture (with Terraform + LocalStack)

This page explains how this project dynamically deploys multiple AWS Lambda functions using Terraform modules, IAM policies, and LocalStack — all offline and cost-free.

---

## 📂 Directory Structure

```
terraform/
│
├── lambda_src/
│   ├── func1/
│   │   ├── handler.py
│   │   └── handler.zip          ← Auto-zipped using null_resource
│   ├── func2/
│   │   ├── handler.py
│   │   └── handler.zip
│   ├── iam_policy/
│   |    ├── lambda_basic.json   ← Basic Lambda execution policy
│   |    └── lambda_exec.json    ← Trust policy for IAM role
│   ├── tfvars/
│   |    └── terraform.tfvars    ← Dynamic input for Lambda module
│   ├── iam.tf                   ← Reads policy files and creates IAM role
│   ├── provider.tf              ← AWS + LocalStack config
│   ├── variables.tf             ← Global variables
│   ├── ziphandler.tf            ← Compresses handler.py files into ZIP
│   ├── main.tf                  ← Invokes Lambda module in a loop
│   └── output.tf                ← Outputs useful resource names/ARNs
│
└── modules/
    └── lambda/                  ← Reusable Lambda module
        ├── main.tf
        ├── outputs.tf
        └── variable.tf
```

---

## 🔁 Modular Lambda Deployment Logic

Terraform dynamically provisions **N number of Lambda functions** using:

1. A loop over `lambda_functions` map in `terraform.tfvars`.
2. A reusable module inside `modules/lambda/`.
3. Auto-zipping of handlers using a `null_resource`.

### `terraform.tfvars`
```hcl
lambda_functions = {
  func1 = {
    folder = "func1"
    handler = "handler.handler"
    runtime = "python3.10"
    description = "First test lambda"
    timeout = 10
  },
  func2 = {
    folder = "func2"
    handler = "handler.handler"
    runtime = "python3.10"
    description = "Second test lambda"
    timeout = 15
  }
}
```

---

## 📦 Lambda Zipping with `null_resource`

The `ziphandler.tf` file automates packaging of each function using `powershell` (on Windows):

```hcl
resource "null_resource" "zip_lambdas" {
  for_each = var.lambda_functions

  provisioner "local-exec" {
    command = "powershell Compress-Archive -Path lambda_src/${each.value.folder}/* -DestinationPath lambda_src/${each.value.folder}/handler.zip -Force"
  }

  triggers = {
    always_run = timestamp()
  }
}
```

---

## 🔐 IAM Role & Policies

IAM Role is defined using external JSON files:
- `lambda_exec.json` → Trust policy
- `lambda_basic.json` → Inline permissions

Defined in `iam.tf` like this:
```hcl
resource "aws_iam_role" "lambda_exec_role" {
  name               = "lambda_exec_role"
  assume_role_policy = file("iam_policy/lambda_exec.json")
}

resource "aws_iam_role_policy" "lambda_basic" {
  name   = "lambda_basic_policy"
  role   = aws_iam_role.lambda_exec_role.id
  policy = file("iam_policy/lambda_basic.json")
}
```

---

## 🧩 Lambda Module

Reusable module `modules/lambda` accepts all key Lambda parameters:
```hcl
module "lambda_funcs" {
  for_each = var.lambda_functions
  source   = "./modules/lambda"

  function_name = each.key
  handler       = each.value.handler
  runtime       = each.value.runtime
  zip_path      = "${path.module}/lambda_src/${each.value.folder}/handler.zip"
  role_arn      = aws_iam_role.lambda_exec_role.arn
  timeout       = each.value.timeout
  description   = each.value.description
}
```

---

## 🧪 Test Locally with LocalStack

Run all of this **offline** via:

```bash
docker run --rm -it -p 4566:4566 -p 4571:4571 -v //var/run/docker.sock:/var/run/docker.sock localstack/localstack
```
once this shows Ready!

```bash
terraform init -upgrade
```
```bash
terraform plan -var-file="tfvars/terraform.tfvars"
```
```bash
terraform apply -target='null_resource.zip_lambdas' -var-file="tfvars/terraform.tfvars" -auto-approve
```
> terraform apply -target='null_resource.zip_lambdas' to be run only when no zip file is created [only first time]
```bash
terraform apply -var-file="tfvars/terraform.tfvars" -auto-approve
```

---

## 📘 Optional Enhancements ideas

- Add CI/CD using GitHub Actions
- Use `make` or shell scripts to wrap Terraform commands
- Auto-validate zip presence before `terraform apply`
- Add Lambda test invocation using AWS CLI
