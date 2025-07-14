This guide explains how IAM roles are dynamically provisioned using Terraform through GitHub Actions, with LocalStack used for local AWS simulation.

---

## 📦 Folder Structure

```bash
.github/
    └── workflows/
        └── create-iam-role.yml
terraform/
    ├── iam_src/
    │   ├── iam.tf
    │   ├── provider.tf
    │   └── variable.tf
    ├── iam_role_policy/
    │   └── batch_operation_policy.json
    └── tfvars/
        └── github_action.tfvars
```

## ⚙️ Dynamic Role Creation via GitHub Actions

IAM roles can be created using input-driven GitHub Actions:
- Accepts policy filename, role name, credentials as input.
- Generates `.tfvars` dynamically from GitHub input.
- Applies Terraform on LocalStack.

### Inputs Required
| Input Name          | Description                        |
|---------------------|------------------------------------|
| `aws_access_key`     | Dummy key for LocalStack          |
| `aws_secret_key`     | Dummy secret for LocalStack       |
| `region`             | Default region (e.g., `us-east-1`)|
| `assume_role_policy` | Path to JSON policy in repo       |
| `iam_role_name`      | Role name to be created           |

---

## 🧪 Test with LocalStack

Run LocalStack with if creating and testing it locally[not for github actions]:
```bash
docker run --rm -it -p 4566:4566 -p 4571:4571 -v //var/run/docker.sock:/var/run/docker.sock localstack/localstack
```
then create tfvars file like below
```bash
aws_access_key     = "test"
aws_secret_key     = "test"
region             = "us-east-1"
assume_role_policy = "iam_role_policy/batch_operation_policy.json"
iam_role_name      = "batch_op_role"
```
terraform init, validate, plan, apply should run under folder terraform/iam_src/