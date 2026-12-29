# Lab 3 — Modularity

This project demonstrates how to develop, test, release, and reuse an Ansible role. The role installs and configures Nginx and deploys a customizable webpage.

The project also includes an example AWS infrastructure setup that uses Terraform to provision an EC2 instance and Ansible to configure it using the released role.

## Architecture

```text
Role development
      |
      v
Yamllint + Ansible Lint
      |
      v
Molecule tests (Docker)
      |
      v
Checkov policy checks
      |
      v
GitHub Actions CI
      |
      v
Versioned GitHub release
      |
      v
Example infrastructure
      |
      +-- Terraform -> AWS EC2
      |
      +-- Ansible -> Install released role
                          |
                          v
                     Nginx webpage
```

## 1. Develop and test the role

The role is named `birchjuice.nginx`.

Its main tasks are to install Nginx, deploy an HTML template, and ensure the service is running.

The template uses variables so the webpage can be customized without changing the role itself.

The role is tested with Molecule in a temporary Docker container. The verification checks that Nginx is enabled and running and that the expected webpage is actually served over HTTP.

GitHub Actions runs the following checks automatically through `.github/workflows/ci.yml`:

- **Yamllint** checks YAML formatting.
- **Ansible Lint** checks Ansible practices.
- **Molecule** tests the role, including idempotence and HTTP verification.
- **Checkov** performs Terraform policy checks against the example infrastructure.

## 2. Release the role

Releases are created by pushing version tags. GitHub Actions first runs the complete test suite. Versioned releases are published only after the CI checks pass.

```bash
git tag v1.3.0
git push origin v1.3.0
```

The project releases are:

- `v1.0.0` — Initial role.
- `v1.1.0` — Configurable document root.
- `v1.2.0` — Cleaner release packaging, excluding development and testing files.
- `v1.3.0` — Improved verification, CI-gated releases, and updated example infrastructure.

## 3. Configure AWS access

Log in to the TalTech AWS account using AWS SSO:

```bash
export AWS_PROFILE=taltech
aws sso login --profile taltech
```

## 4. Deploy the example infrastructure

The `example/` directory demonstrates consuming a released version of the role in a separate Ansible project.

### Create the infrastructure

```bash
terraform -chdir=example/terraform init
terraform -chdir=example/terraform plan
terraform -chdir=example/terraform apply
```

Terraform generates the Ansible inventory automatically using the EC2 public IP address.

### Install and run the released role

Install the role specified in `requirements.yml`:

```bash
cd example/ansible/
ansible-galaxy role install -r requirements.yml
ansible-playbook playbook.yml
```

## 5. Test

Verify that the released role deployed Nginx correctly:

```bash
cd ../../
curl "http://$(terraform -chdir=example/terraform output -raw public_ip)"
```

The response should contain **Hello from Lab 3!**.

## 6. Clean up

When finished, destroy the infrastructure:

```bash
terraform -chdir=example/terraform destroy
```
